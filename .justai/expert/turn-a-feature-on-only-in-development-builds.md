---
tags:
  - yaml
  - flownet
  - tags
  - ftag
  - features
  - cli
  - app
  - development

summary: |
  Write `cli: false` and `t::dev::cli: true` under `features`, then build with
  `fnode build --ftag dev`. The development build gets a CLI entry to try the node with; the
  plain build, the one that is published, does not. The same works for `app`.

queries:
  # Questions
  - "How do I enable the CLI only in development?"
  - "How do I test a Flownet node without shipping a CLI?"
  - "What does t::dev::cli: true mean?"
  - "What does --ftag dev do?"
  - "How do I get an app entry for a component only while developing?"
  - "How do I try a React component built as a Flownet node?"

  # Noun/keyword phrases
  - "Development build versus published build of a Flownet node"
  - "fnode build --ftag dev"
  - "t::dev::cli: true"
  - "--ftag dev"
  - "Development build"
  - "Feature toggle"

  # Imperative/task forms
  - "Enable the CLI only in development"
  - "Test a node without shipping a CLI"
  - "Keep the published package a plain library"

  # Symptoms
  - "I want a test harness that is not part of the published package"
  - "fnode build -ftag dev builds without the tag"
---

# Turn a feature on only in development builds

A node that is published as a library should not carry a CLI or an app. While you develop it you
still want a way to run it. Tags give you both from one project file.

## The pattern

```yaml
# fnode.yml
name: greet

features:
  s::runtime.type: node
  app: false
  cli: false
  t::dev::cli: true
```

```bash
fnode build              # library only
fnode build --ftag dev   # library + CLI entry
```

`t::dev::cli: true` is kept only when the tag `dev` is active. When it is kept it replaces the
plain `cli: false`.

## What each build produces

| Command | `.workspace/dist/` contains |
| --- | --- |
| `fnode build` | `default` |
| `fnode build --ftag dev` | `default`, `cli` |

After the development build, run the node:

```bash
fnode cli --name Ada       # runs the built CLI
fnode cli:dev --name Ada   # runs from source, no rebuild after an edit to src/index.js
```

## The same for an app entry

For a node whose `src/index.js` exports a component, open an app entry in development:

```yaml
features:
  cli: false
  app: false
  t::dev::app: true
```

`fnode build --ftag dev` then also produces `dist/app`, a page that mounts the component.

## Put it in a command group

So that nobody has to remember the flag:

```yaml
commands:
  build-dev:
    description: Build the development variant
    usage: frun build-dev
    steps:
      - fnode build --ftag dev
```

## Notes

- The flag has two dashes. `fnode build -ftag dev` builds without the tag.
- `fnode deploy` without `--ftag` publishes the plain variant.

## Related

- The rules of tags: `how-tags-decide-what-a-build-sees.md`
- A real project that does this: `the-yaml-repo-as-an-example-node-project.md`
