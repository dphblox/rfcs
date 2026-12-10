# Mid-path aliases

## Summary

Allow an alias to appear as any component of a require path, not only the first. An alias after the first component is resolved by the configuration that applies inside the module or directory reached so far. This lets a library define short, stable paths into itself, such as `@batteries/@deck`, using the `aliases` field that `.config.luau` already has.

## Motivation

Library authors often want their public paths to differ from how their files are laid out. A library might keep its double-ended queue at `collections/deck.luau`, but want users to write `deck` rather than `collections/deck`. Today the only way to change a public path is to move the file, which breaks every existing require of the old path.

Aliases already solve this problem for the requirer. A project can bind `batteries` to wherever the library lives, and code writes `@batteries` without knowing the location. The library has no equivalent, because an alias can only start a path, and the aliases at the start of a path come from the requirer's configuration, not the library's.

This RFC lets the library's own configuration take part in resolution once navigation has entered the library. The library declares `deck` as an alias in its own `.config.luau`, and any path that reaches the library can follow it with `/@deck`. The feature is the existing alias mechanism, applied at a new position in the path, so it needs no new configuration fields.

Embedders that isolate libraries from each other motivate this in particular. Lute is adding [mounts](https://github.com/luau-lang/lute/pull/1467), which place libraries into the module hierarchy from a `.mounts.json` file, and is designing scoped exports for them. Scoped exports split into two features: access control, which limits what code outside a library can reach, and renaming, which sets the paths it uses. Access control belongs to the embedder, because only the embedder knows where a mounted library begins. Renaming doesn't depend on mounts, so this RFC proposes it at the language level, where it also works for libraries that aren't mounted.

## Design

### Syntax

A path component that begins with `@` is an alias, wherever it appears in the path. The rules for alias names are unchanged: names are case insensitive and use the characters `[A-Za-z0-9.\-_]`.

```luau
require("@batteries/@deck")
require("./vendor/batteries/@deck")
require("@batteries/@deck/internal/node")
```

### Resolution

An alias as the first component resolves exactly as it does today, using the configuration that applies to the requiring module.

An alias at any later position resolves using the configuration that applies to a module inside the current position. In other words, `x/@a` finds the same alias that `require("@a")` would find from a module inside `x`. The search for a configuration file starts at the current position, then continues up through its ancestors, as the search for a first-component alias does today.

Each alias goes through the same steps as a first-component alias:

1. The embedder's alias override, if there is one.
2. The `aliases` of the nearest configuration file, following chains of aliases.
3. The embedder's alias fallback, if there is one.

Once the alias resolves, navigation continues from the alias target. `..` and further aliases behave as they do after any other component.

`@self` is only valid as the first component, because it refers to the requiring module. A path such as `./foo/@self` is an error.

### Example

Consider this library:

```
batteries
├── .config.luau
├── cli.luau
├── collections
│   ├── deck.luau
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
            deck = "./collections/deck",
        },
    },
}
```

The alias's relative value resolves relative to the configuration file, as all relative alias values already do.

A project vendors the library, and binds an alias to it:

```
project
├── .config.luau        -- aliases = { batteries = "./vendor/batteries" }
├── main.luau
└── vendor
    └── batteries
```

Some requires from `project/main.luau`, and where they lead:

| Require | Result |
|---|---|
| `require("@batteries/@deck")` | `batteries/collections/deck.luau` |
| `require("./vendor/batteries/@deck")` | `batteries/collections/deck.luau`, the same module |
| `require("@batteries/collections/deck")` | `batteries/collections/deck.luau`, the same module |
| `require("@batteries/@deck/../ring")` | `batteries/collections/ring.luau` |
| `require("@deck")` | error, unless the project defines its own `deck` alias |
| `require("./vendor/@deck")` | error, because `vendor` has no configuration that defines `deck` |

The first two rows show that the alias doesn't depend on how the path reached the library. A rename belongs to the library, and works from any path into it.

### Cycles

Alias cycle detection covers every alias that one require resolves, including mid-path ones. A cycle is the same alias name resolved from the same configuration file twice during one require. Using the configuration file as well as the name allows the same name to appear twice in a path when each instance resolves through a different configuration, such as `@a/@a` where the outer and inner `a` are defined by different libraries.

### Identity

Mid-path aliases don't change module identity. The chunkname and cache key of a module come from the embedder's navigation context, which only sees the sequence of moves the navigator makes. A module reached through `@batteries/@deck` and through `@batteries/collections/deck` is the same module, with one cache entry.

### Embedders

Embedders that implement the abstract require API get this behaviour without changes, because the navigator resolves mid-path aliases with the functions it already calls for first-component aliases. An embedder that defines alias overrides, such as a runtime that provides `@std`, will see those overrides apply mid-path as well, so `./foo/@std` reaches the standard library.

### Type checking and tooling

Resolution only depends on configuration files and the module hierarchy, so the type checker and language servers can resolve mid-path aliases statically, using the same navigator.

After a `/`, autocomplete can offer the aliases visible at the current position alongside its children. An alias name is always prefixed with `@`, so a suggestion can't be confused with a child of the same name.

## Drawbacks

### Components that begin with `@`

Today, `./foo/@bar` navigates to a child of `foo` named `@bar`. Under this RFC, it resolves the alias `bar` instead, so a project with a file or directory whose name begins with `@` would break.

There's no escape syntax for a literal `@` in a component. We don't know how common such names are. Before accepting this RFC, we can search public Luau code for require paths containing `/@` to find out.

### Aliases become visible to anything that can reach them

Every alias in a library's configuration becomes reachable from outside the library, including aliases meant only for the library's own use. If `batteries` defines `json = "../json"` for internal use, any requirer can write `@batteries/@json`.

On a plain filesystem this doesn't extend what a requirer can reach, because the requirer could already navigate to the alias target with relative paths. It does matter when an embedder isolates parts of the hierarchy, as mounts do, because a mount's aliases can point at places outside code can't reach directly. In that case, the embedder's access control needs to apply to mid-path aliases too. Lute's planned access control for mounts does this, by checking access when navigation enters a mount, whichever route it takes.

### Unprefixed paths

The [amended require resolution RFC](https://rfcs.luau.org/amended-require-resolution) reserves unprefixed paths, such as `foo/bar`, and leaves open whether they should one day mean `./foo/bar` or `@foo/bar`.

This RFC doesn't decide that question, but it makes one answer more consistent than the other. Under this RFC, `@a` at the start of a path is resolved where the requirer is, and `x/@a` is resolved where `x` is. Following the same pattern, `foo/bar` would most naturally mean the child `foo` of the requirer's directory, which is option (1a) in that RFC. Choosing option (1b) later, where unprefixed paths are aliases, would give the start of a path different rules from every other position.

## Alternatives

### Re-export modules

A library can already rename a path by adding a module that requires the real one:

```luau
-- batteries/deck.luau
return require("./collections/deck")
```

This works today and needs no language change. However, it adds a file per renamed path, each with its own entry in the require cache. It also can't rename a directory: `@batteries/deck/internal/node` fails, because `deck.luau` is a module with no children. A mid-path alias can point at a directory, and paths continue through it.

### Aliases that shadow children

`@batteries/deck` could check the library's aliases before its children, so renamed paths would need no `@`. This is an implicit resolution order, which the amended require resolution RFC rejected for first-component aliases, as approaches (3a) and (3b). It would also let a library change the meaning of an existing path by adding an alias, silently shadowing a real child.

### A rename field in `.mounts.json`

Mounts could have their own field for renaming paths. That would only work for libraries reached through a mount, not for a library that a project vendors on disk. It would also give tools two mechanisms to understand, for one concept.

### A separate `exports` table

Libraries could declare public names in a new configuration field, separate from `aliases`, and only those names would resolve mid-path. This avoids exposing internal aliases, as described in Drawbacks. It also adds a second namespace with its own inheritance and override rules. We prefer to keep a single alias mechanism and leave access control to embedders, which need it anyway.

## Prior art

Node.js packages declare [subpath exports](https://nodejs.org/api/packages.html#subpath-exports) in `package.json`, so `import "batteries/deck"` can resolve to `./collections/deck.js`. The same field also hides every path it doesn't list, combining renaming and access control in one mechanism. This RFC keeps the two separate, because Luau's require API has no concept of a package boundary to enforce access control at.

[Import maps](https://html.spec.whatwg.org/multipage/webappapis.html#import-maps) on the web have `scopes`, which give different mappings to modules depending on where the importing module lives. This is similar to how Luau aliases depend on the configuration that applies to the requirer.

Rust's `pub use` re-exports an item at a new path, which is the same idea as the re-export modules alternative, done in code rather than configuration.
