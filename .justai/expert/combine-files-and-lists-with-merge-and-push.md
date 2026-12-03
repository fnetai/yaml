---
tags:
  - yaml
  - flownet
  - merge
  - push
  - composition
  - commands

summary: |
  `merge::<path>` deep merges one or more objects into a path, and `push::<path>` appends items
  to a list. Both run after getters, so the layers can come from other files. Use them to build
  `commands` from several files or to add to a section for one tag.

queries:
  # Questions
  - "How do I merge several YAML files into one section?"
  - "How do I build the commands of a project from two files?"
  - "How does merge:: work in @fnet/yaml?"
  - "How does push:: work in @fnet/yaml?"
  - "What does merge::/: mean?"
  - "Does merge:: concatenate arrays?"
  - "How do I add a step to a list only for one tag?"
  - "How do I override one key of an included file?"
  - "In which order do merge:: and push:: run?"

  # Noun/keyword phrases
  - "merge::"
  - "push::"
  - "merge::commands"
  - "merge::/"

  # Imperative/task forms
  - "Merge two YAML files into one section"
  - "Append items to a list from another file"
  - "Override one key of an included file"
---

# Combine files and lists with `merge::` and `push::`

A getter replaces a value. To combine several sources, or to add to what is already there, use
`merge::` for objects and `push::` for lists.

## Commands from several files

```yaml
# fnode.yml
merge::commands:
  - g::file://./fnet/commands.yml
  - g::file://./fnet/test-commands.yml
```

The layers are merged in order into `commands`. `frun --list` shows the groups of both files.

## Into the place where the key stands

`merge::/` merges into the object the key is in. A commands file can pull in a second file:

```yaml
# fnet/commands.yml
build:
  - fnode build --ftag dev

merge::/:
  - g::file://./test.yml
```

## Override part of an included object

```yaml
merge::db:
  - g::file://./shared.yml#/db     # { host: localhost, pool: 5 }
  - pool: 99
```

gives `db: { host: localhost, pool: 99 }`.

## Append to a list

```yaml
steps: [lint]
push::steps: [build, test]        # steps: [lint, build, test]
```

- One value is appended as one item. A list is appended item by item.
- A list inside the list is flattened one level, so a fragment that returns a list can be mixed
  with single items: `push::steps: [g::file://./shared.yml#/lint_*, echo done]`.
- A path that holds no list yet becomes a new list.

## With a tag

```yaml
t::dev::merge::features:
  app: true
t::dev::push::steps: [echo dev]
```

A tagged layer is added to the plain one when the tag is active.

## Rules

- Objects merge key by key at every depth. Anything else replaces: a list replaces a list.
- Order of the passes: setters and tags, getters, all `merge::`, then all `push::`. Their
  position in the file does not change that.

## Related

- Getters: `split-a-project-file-with-g-file.md`
- Fragments: `take-part-of-a-file-with-a-fragment.md`
