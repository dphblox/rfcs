# Mid-path aliases

## Summary

Allow an alias to appear as any component of a require path, not only the first. An alias after the first component is resolved by the configuration that applies inside the module or directory reached so far. This lets a library define short, stable paths into itself, such as `@batteries/@deque`, using the `aliases` field that `.config.luau` already has.[^config-luau]

## Motivation

Library authors want their public paths to differ from how their files are laid out. Node.js supports this directly, so a package can publish `pkg/deque` while storing the file at `./collections/deque.js`.[^node-exports] A Luau library might likewise keep its double-ended queue at `collections/deque.luau`, but want users to write `deque` rather than `collections/deque`.

Today, an alias can only occur at the beginning of a path.[^alias-limits] The alias at the start of a path is looked up in the configuration that applies to the requiring module.[^alias-lookup] So a library's own configuration can't affect the paths that other code uses to reach into it. To change a public path, the library has to move the file, which breaks every require of the old path, or add a re-export module, which has limits described in Alternatives.

This RFC lets the library's own configuration take part in resolution once navigation has entered the library. The library declares `deque` as an alias in its own `.config.luau`, and any path that reaches the library can follow it with `/@deque`. The feature is the existing alias mechanism, applied at a new position in the path, so it needs no new configuration fields.

## Design

### Syntax

A path component that begins with `@` is an alias, wherever it appears in the path. The rules for alias names are unchanged: names are case insensitive and use the characters `[A-Za-z0-9.\-_]`.[^alias-charset]

```luau
require("@batteries/@deque")
require("./vendor/batteries/@deque")
require("@batteries/@deque/internal/node")
```

### Resolution

An alias as the first component resolves exactly as it does today, using the configuration that applies to the requiring module. That search starts at the requiring module's parent and proceeds up the hierarchy, stopping at the first configuration file that defines the alias.[^config-scope]

An alias at any later position resolves using the configuration that applies to a module inside the current position. In other words, `x/@a` finds the same alias that `require("@a")` would find from a module inside `x`. The search for a configuration file starts at `x` itself, then continues up through its ancestors.

Each alias goes through the same steps that a first-component alias goes through today:[^alias-steps]

1. The embedder's alias override, if there is one.
2. The `aliases` of the nearest configuration file, following chains of aliases.
3. The embedder's alias fallback, if there is one.

Once the alias resolves, navigation continues from the alias target. `..` and further aliases behave as they do after any other component.

`@self` refers to the requiring module, so it's only valid as the first component.[^self] A path such as `./foo/@self` is an error.

### Example

Consider this library:

```
batteries
├── .config.luau
├── cli.luau
├── collections
│   ├── deque.luau
│   └── ring.luau
├── glob.luau
└── math
    └── init.luau
```

The library's `.config.luau` defines one alias:

```luau
return {
    luau = {
        aliases = {
            deque = "./collections/deque",
        },
    },
}
```

The alias's relative value resolves relative to the configuration file, as all relative alias values already do.[^alias-relative]

A project vendors the library, and binds an alias to it:

```
project
├── .config.luau        -- aliases = { batteries = "./vendor/batteries" }
├── main.luau
└── vendor
    └── batteries
```

Some requires from `project/main.luau`, and where they lead under this RFC:

| Require | Result |
|---|---|
| `require("@batteries/@deque")` | `batteries/collections/deque.luau` |
| `require("./vendor/batteries/@deque")` | `batteries/collections/deque.luau`, the same module |
| `require("@batteries/collections/deque")` | `batteries/collections/deque.luau`, the same module |
| `require("@batteries/@deque/../ring")` | `batteries/collections/ring.luau` |
| `require("@deque")` | error, unless the project defines its own `deque` alias |
| `require("./vendor/@deque")` | error, because no configuration at or above `vendor` defines `deque` |

The first two rows show that the alias doesn't depend on how the path reached the library. A rename belongs to the library, and works from any path into it.

### Cycles

Today, cycle detection tracks alias names within one configuration file's chain of aliases, and starts afresh when a chain continues into a parent configuration file.[^cycles-today]

Under this RFC, cycle detection covers every alias that one require resolves, including mid-path ones. A cycle is the same alias name resolved from the same configuration file twice during one require. Using the configuration file as well as the name allows the same name to appear twice in a path when each instance resolves through a different configuration, such as `@a/@a` where the outer and inner `a` are defined by different libraries.

### Identity

Mid-path aliases don't change how module identity works. The embedder provides the chunkname and cache key for the module at the navigation context's current position.[^identity] A path through `@batteries/@deque` and a path through `@batteries/collections/deque` end at the same position, so a filesystem embedder reports the same module, with one cache entry.

### Embedders

The navigator would resolve mid-path aliases by calling the same navigation context functions it already calls for first-component aliases.[^alias-steps] So embedders that implement the abstract require API get this behaviour without changes.

An embedder's alias overrides apply mid-path as well. For example, Lute provides `@std` through its alias override,[^lute-std] so `./foo/@std` would reach Lute's standard library.

### Type checking and tooling

Resolution only depends on configuration files and the module hierarchy, so mid-path aliases can be resolved statically. `luau-analyze` resolves requires with the same navigator that the runtime uses,[^analyze] so it would pick up the change directly. Tools that implement their own require resolution would need to implement the new rule.

After a `/`, autocomplete can offer the aliases visible at the current position alongside its children. An alias name is always prefixed with `@`, so a suggestion can't be confused with a child of the same name.

## Drawbacks

### Renaming doesn't hide paths

A library that renames a path can't hide the original. `@batteries/collections/deque` keeps working alongside `@batteries/@deque`, and so does every other path into the library.

Some module systems let a library do both. In Node.js, for example, listing subpaths in `exports` makes every other subpath unavailable to importers.[^node-exports]

Hiding paths needs a notion of where a library begins, so that a require from outside the library can be told apart from one inside it. Luau's require API has no such notion, because it only models modules and directories, and leaves the shape of the hierarchy to the embedder.[^abstract-api] So this RFC leaves hiding paths to embedders, and a library can't rely on its internal paths being hidden in every embedder.

### Components that begin with `@`

Today, only the first component of a path is treated as an alias. Every later component other than `.` and `..` is passed to the embedder as a child name, so `./foo/@bar` asks for a child of `foo` named `@bar`.[^components-today] Under this RFC, it resolves the alias `bar` instead, so a project that requires a file or directory whose name begins with `@` would break.

The path syntax has no escape for a literal `@` in a component.[^components-today] We don't know how common such names are. Before accepting this RFC, we can search public Luau code for require paths containing `/@` to find out.

### Aliases become visible to anything that can reach them

Every alias in a library's configuration becomes reachable from outside the library, including aliases meant only for the library's own use. If `batteries` defines `json = "../json"` for internal use, any requirer can write `@batteries/@json`.

This only extends what a requirer can reach when an embedder limits relative navigation more than it limits aliases. If relative paths can already reach every location an alias can, the requirer gains nothing new. If an embedder restricts which parts of the hierarchy code can reach, it needs its access checks to apply to mid-path aliases too, for example by checking access whenever navigation enters a library, whichever route it takes.

### Unprefixed paths

The [amended require resolution RFC](https://rfcs.luau.org/amended-require-resolution) makes unprefixed paths, such as `foo/bar`, an error. It keeps them reserved so that they could later mean `./foo/bar`, its option (1a), or `@foo/bar`, its option (1b).[^unprefixed]

This RFC doesn't decide that question, but it makes one answer more consistent than the other. Under this RFC, `@a` at the start of a path is resolved where the requirer is, and `x/@a` is resolved where `x` is. Following the same pattern, `foo/bar` would most naturally mean the child `foo` of the requirer's directory, which is option (1a). Choosing option (1b) later would give the start of a path different rules from every other position.

## Alternatives

### Re-export modules

A library can already rename a path by adding a module that requires the real one:

```luau
-- batteries/deque.luau
return require("./collections/deque")
```

This works today and needs no language change. However, it adds a file per renamed path, and each file is a module of its own, with its own cache key.[^identity]

It also can't rename a directory. On a filesystem, `deque.luau` can't have children, because a file next to a directory of the same name is an error.[^ambiguity] So `@batteries/deque/internal/node` can't work through a re-export module, while a mid-path alias can point at a directory and paths continue through it.

### Aliases that shadow children

`@batteries/deque` could check the library's aliases before its children, so renamed paths would need no `@`. This is an implicit resolution order. The amended require resolution RFC didn't consider implicit orderings for first-component aliases, approaches (3a) and (3b), because "implicit resolution ordering can be confusing, and people may disagree on which ordering is best".[^implicit-order] It would also let a library change the meaning of an existing path by adding an alias, silently shadowing a real child.

### Renaming owned by embedders

Each embedder could provide its own way to rename a library's paths. A library would then need to declare its renames once per embedder, and tools would need to understand every embedder's mechanism for one concept.

### A separate `exports` table

Libraries could declare public names in a new configuration field, separate from `aliases`, and only those names would resolve mid-path. This avoids exposing internal aliases, as described in Drawbacks. It also adds a second namespace with its own inheritance and override rules. We prefer to keep a single alias mechanism and leave access control to embedders.

## Prior art

Node.js packages declare [subpath exports](https://nodejs.org/api/packages.html#subpath-exports) in `package.json`, which map public subpaths to files. The same field also hides every path it doesn't list.[^node-exports] So Node combines renaming and access control in one mechanism. This RFC keeps the two separate, because Luau's require API has no concept of a library boundary to enforce access control at.[^abstract-api]

[Import maps](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script/type/importmap) on the web have `scopes`, which choose a mapping based on the path of the importing code.[^import-maps] This is similar to how Luau aliases depend on the configuration that applies to the requirer.[^config-scope]

Rust's `pub use` re-exports a name, redirecting a public path to a definition elsewhere.[^rust-pub-use] This is the same idea as the re-export modules alternative, done in code rather than configuration.

[^config-luau]: [Support Luau-syntax configuration files](https://rfcs.luau.org/config-luauconfig), "Syntax", which shows `aliases` inside the `luau` table of `.config.luau`.

[^node-exports]: [Node.js packages documentation](https://nodejs.org/api/packages.html#subpath-exports): "When the `"exports"` field is defined, all subpaths of the package are encapsulated and no longer available to importers." The "Subpath exports" section shows subpaths mapped to files at other locations.

[^alias-limits]: [Require by String with Aliases](https://rfcs.luau.org/require-by-string-aliases), "Current limitations of aliases": "Aliases can only occur at the beginning of a path."

[^alias-lookup]: [`RequireNavigator.cpp` lines 75-120](https://github.com/luau-lang/luau/blob/f46d879e28302a430029304f7f6a162aed66f103/Require/src/RequireNavigator.cpp#L75-L120): an aliased path first calls `resetToRequirer`, then searches for configuration from there.

[^abstract-api]: [`Require.h` lines 9-36](https://github.com/luau-lang/luau/blob/f46d879e28302a430029304f7f6a162aed66f103/Require/include/Luau/Require.h#L9-L36): "Each component in a require path either represents a module or a directory", and the embedder's `luarequire_Configuration` "defines the navigation behavior of the context in which Luau is embedded."

[^alias-charset]: [Require by String with Aliases](https://rfcs.luau.org/require-by-string-aliases), "Aliases": "Alias names are also restricted to the charset `[A-Za-z0-9.\-_]`", and aliases are bound to "a convenient, case-insensitive name". The navigator lowercases the alias in [`RequireNavigator.cpp` lines 64-73](https://github.com/luau-lang/luau/blob/f46d879e28302a430029304f7f6a162aed66f103/Require/src/RequireNavigator.cpp#L64-L73).

[^config-scope]: [`Require.h` lines 38-46](https://github.com/luau-lang/luau/blob/f46d879e28302a430029304f7f6a162aed66f103/Require/include/Luau/Require.h#L38-L46): "when searching for a relevant configuration file for a given module, the search begins at the module's parent context and proceeds up the hierarchy from there". [`RequireNavigator.cpp` lines 240-299](https://github.com/luau-lang/luau/blob/f46d879e28302a430029304f7f6a162aed66f103/Require/src/RequireNavigator.cpp#L240-L299) calls `toParent` before checking each configuration.

[^alias-steps]: [`RequireNavigator.cpp` lines 89-120](https://github.com/luau-lang/luau/blob/f46d879e28302a430029304f7f6a162aed66f103/Require/src/RequireNavigator.cpp#L89-L120) calls `toAliasOverride`, then `navigateToAndPopulateConfig` and `navigateToAlias`, then `toAliasFallback`. [`Require.h` lines 89-97](https://github.com/luau-lang/luau/blob/f46d879e28302a430029304f7f6a162aed66f103/Require/include/Luau/Require.h#L89-L97) describes `to_alias_override` as running "prior to searching for configuration files" and `to_alias_fallback` as "a final opportunity to resolve an alias if it cannot be found in configuration files."

[^self]: [Abstract module paths and `init.luau`](https://rfcs.luau.org/abstract-module-paths-and-init-dot-luau): "a special import alias `@self` that resolves to the path to the current module." [`RequireNavigator.cpp` lines 78-87](https://github.com/luau-lang/luau/blob/f46d879e28302a430029304f7f6a162aed66f103/Require/src/RequireNavigator.cpp#L78-L87) navigates from the requirer's context for `@self`.

[^alias-relative]: [Require by String with Aliases](https://rfcs.luau.org/require-by-string-aliases), "Configuring alias maps": "If an alias is bound to a relative path, the path will be evaluated relative to the `.luaurc` file in which the alias was defined."

[^cycles-today]: [`AliasCycleTracker.cpp` lines 14-22](https://github.com/luau-lang/luau/blob/f46d879e28302a430029304f7f6a162aed66f103/Require/src/AliasCycleTracker.cpp#L14-L22) reports a cycle when an alias name is seen twice. [`RequireNavigator.cpp` line 107](https://github.com/luau-lang/luau/blob/f46d879e28302a430029304f7f6a162aed66f103/Require/src/RequireNavigator.cpp#L107) and [line 218](https://github.com/luau-lang/luau/blob/f46d879e28302a430029304f7f6a162aed66f103/Require/src/RequireNavigator.cpp#L218) pass a new, empty tracker.

[^identity]: [`Require.h` lines 106-117](https://github.com/luau-lang/luau/blob/f46d879e28302a430029304f7f6a162aed66f103/Require/include/Luau/Require.h#L106-L117): `get_chunkname` "Provides a chunkname for the current module" and `get_cache_key` "Provides a cache key representing the current module."

[^lute-std]: [Lute's `requirevfs.cpp` lines 101-112](https://github.com/luau-lang/lute/blob/44dbb5f8bccebd645e24c5dcd679af263d795313/lute/require/src/requirevfs.cpp#L101-L112), `RequireVfs::toAliasOverride`.

[^analyze]: [`Analyze.cpp` line 250](https://github.com/luau-lang/luau/blob/f46d879e28302a430029304f7f6a162aed66f103/CLI/src/Analyze.cpp#L250) constructs a `Luau::Require::Navigator`.

[^components-today]: [`RequireNavigator.cpp` lines 140-173](https://github.com/luau-lang/luau/blob/f46d879e28302a430029304f7f6a162aed66f103/Require/src/RequireNavigator.cpp#L140-L173): `navigateThroughPath` skips only a leading alias, treats `.`, `..` and empty components specially, and passes every other component to `navigateToChild` unchanged.

[^unprefixed]: [Amended Require Syntax and Resolution Semantics](https://rfcs.luau.org/amended-require-resolution), "(1c) All explicit prefixes necessary": "any unprefixed path will _always_ result in an error", and the approach "is forwards-compatible with both (1a) and (1b)".

[^ambiguity]: [Amended Require Syntax and Resolution Semantics](https://rfcs.luau.org/amended-require-resolution), "Throw an error if multiple files matched": "If the name of a file matches the name of a sibling directory, we will now also throw an error to avoid ambiguity."

[^implicit-order]: [Amended Require Syntax and Resolution Semantics](https://rfcs.luau.org/amended-require-resolution), "(3) Use implicit resolution ordering to avoid `@` prefix".

[^import-maps]: [MDN, `<script type="importmap">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script/type/importmap#scopes): "Scopes define path-specific module specifier maps, allowing the choice of map to depend on the path of the code importing the module."

[^rust-pub-use]: [The Rust Reference, "`use` Visibility"](https://doc.rust-lang.org/reference/items/use-declarations.html#use-visibility): "A public `use` declaration can therefore _redirect_ some public name to a different target definition: even a definition with a private canonical path, inside a different module."
