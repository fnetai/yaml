---
tags:
  - yaml
  - flownet
  - setter
  - project-file
  - features

summary: |
  `s::<path>` in a key writes its value to a nested path, creating the levels that are missing.
  `s::runtime.type: bun` under `features` is the same as `runtime: { type: bun }`. It keeps a
  project file flat and lets a tag change one deep value.

queries:
  # Questions
  - "What does s:: mean in fnode.yml?"
  - "What does s::runtime.type: node mean?"
  - "How do I set the runtime of a Flownet node?"
  - "How do I set a deep value in a Flownet project file without nesting?"
  - "How do I change one nested feature value for a tag?"
  - "Where does the path of an s:: key start?"

  # Noun/keyword phrases
  - "s:: setter path syntax with array index"
  - "s::"
  - "s::runtime.type"
  - "Setter"
  - "Dot path"

  # Imperative/task forms
  - "Set a nested value without nesting"
  - "Set the runtime of a node"
---

# Set a nested value with `s::`

`s::<path>` is written in a key. The value goes to that path below the object the key stands in.

## In a project file

```yaml
features:
  s::runtime.type: bun
```

is read as

```yaml
features:
  runtime:
    type: bun
```

## The path

| Path | Writes to |
| --- | --- |
| `s::runtime.type` | `runtime.type` |
| `s::cli.mcp.enabled` | `cli.mcp.enabled` |
| `s::servers[0].port` | the first item of the list `servers` |

- Dots separate keys. `[n]` is a position in a list.
- Missing levels are created. An object that is already there is kept and written into.
- The path starts at the object the key stands in. Inside `features:` it starts at `features`.
- A value that is not an object on the way is replaced: with `cli: false`, the key
  `s::cli.mcp.enabled: true` turns `cli` into `{ mcp: { enabled: true } }`.

## With a tag

A setter is the way to change one deep value for one tag:

```yaml
features:
  cli: false

t::dev::s::features.cli.mcp.enabled: true
```

With `--ftag dev` this gives `features.cli.mcp.enabled: true`. Without the tag it gives
`features.cli: false`.

## With a getter

The value of a setter may be a getter:

```yaml
s::repo.url: g::file://./fnet/meta.yml#/url
```

## Related

- Tags: `how-tags-decide-what-a-build-sees.md`
- Getters: `split-a-project-file-with-g-file.md`
