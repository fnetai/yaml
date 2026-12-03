---
tags:
  - yaml
  - flownet
  - tags
  - ftag
  - platform
  - conditional-configuration

summary: |
  A key written as `t::<tag>::<key>` is kept only when the tag is active, and then it replaces a
  plain key of the same name. Tags come from `--ftag` plus the platform and architecture, which
  the CLI adds by itself. One project file can therefore describe several variants of a project.

queries:
  # Questions
  - "How do tags work in a Flownet project file?"
  - "What does t:: do in fnode.yml?"
  - "How do I make part of fnode.yml depend on the platform?"
  - "Are darwin and linux tags added automatically?"
  - "How do I pass more than one tag to fnode build?"
  - "How do I describe two variants of one project in one fnet.yml?"
  - "Does a t:: key override a plain key with the same name?"
  - "How do nested tags work, t::prod::t::local::?"
  - "Why are the s:: keys inside my t::dev:: block not processed?"

  # Noun/keyword phrases
  - "Conditional configuration with --ftag"
  - "t::"
  - "--ftag"
  - "Tags"
  - "Platform tags"
  - "t::dev::"

  # Imperative/task forms
  - "Make part of a project file depend on a tag"
  - "Describe two variants of one project in one file"
  - "Pass several tags to a build"

  # Symptoms
  - "A command group behind t::darwin:: is missing from frun --list"
  - "My tagged key replaced the whole features object"
---

# How tags decide what a build sees

A tag is a word that is active for one run of the CLI. A key can be bound to a tag. If the tag is
active the key stays; if not, the key and its value are removed before anything else happens.

## Writing a tagged key

```yaml
port: 80
t::dev::port: 3000
```

| Run | Result |
| --- | --- |
| no tag | `port: 80` |
| `--ftag dev` | `port: 3000` |

An active tagged key replaces the plain key of the same name, wherever it stands in the file.

## Which tags are active

- every value of `--ftag`: `fnode build --ftag dev --ftag mcp`
- the platform, always: `darwin`, `linux` or `win32`
- the architecture, always: `arm64` or `x64`

So this needs no flag at all:

```yaml
commands:
  t::darwin::open-dist:
    - open .workspace/dist
  t::linux::open-dist:
    - xdg-open .workspace/dist
```

`frun open-dist` runs the group of the current platform. `frun --list` shows a tagged group only
for tags given with `--ftag`, so a platform-only group runs but is not listed.

## What may follow the tag

| Form | Meaning |
| --- | --- |
| `t::dev::cli: true` | a plain key |
| `t::dev::s::features.cli.mcp.enabled: true` | a setter |
| `t::prod::t::eu::region: fra` | another tag: both must be active |
| `t::dev::merge::features: { app: true }` | a merge layer |
| `t::dev::push::steps: [echo dev]` | items to append |

## One project, several variants

Bind whole sections to a tag and build each variant with its own flag:

```yaml
t::server::flows: g::file://./fnet/flow-server.yml
t::worker::flows: g::file://./fnet/flow-worker.yml
```

```bash
fnet build --ftag server
fnet build --ftag worker
```

## The one trap

When a tagged plain key holds an object, the keys inside that object are not processed:

```yaml
t::dev::features:
  s::cli.mcp.enabled: true    # stays as the literal key "s::cli.mcp.enabled"
```

This also replaces the whole `features` object. Write the path in the tagged key instead:

```yaml
t::dev::s::features.cli.mcp.enabled: true
```

## Related

- The common case: `turn-a-feature-on-only-in-development-builds.md`
- Check the result: `see-the-processed-file-with-fnode-yml.md`
