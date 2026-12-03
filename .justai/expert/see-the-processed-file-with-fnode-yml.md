---
tags:
  - yaml
  - flownet
  - fnode
  - fnet
  - debugging
  - cli

summary: |
  `fnode yml -i <file> -t <tag>` prints a YAML file the way the CLI sees it: tags applied,
  setters expanded, getters resolved. Run it whenever a project file does not behave as
  expected. `fnet yml` is the same command.

queries:
  # Questions
  - "How do I see what fnode.yml looks like after processing?"
  - "How do I debug tags in a Flownet project file?"
  - "How do I check what a g:: getter resolved to?"
  - "How do I render a YAML file with @fnet/yaml from the command line?"
  - "What does fnode yml do?"
  - "My t::dev:: key is not applied, how do I check?"
  - "How do I write the processed project file to another file?"

  # Noun/keyword phrases
  - "fnet yml --input --tag --output"
  - "fnode yml"
  - "fnet yml"
  - "fnode yml -i fnode.yml -t dev"
  - "Processed project file"

  # Imperative/task forms
  - "Print the project file the way the CLI reads it"
  - "Debug tags in a project file"
  - "Check what a getter resolved to"
---

# See the processed file with `fnode yml`

The CLI never works on the text of a project file. It works on the result of `@fnet/yaml`.
`fnode yml` shows that result.

## The command

```bash
fnode yml -i fnode.yml            # no --ftag: platform and architecture tags only
fnode yml -i fnode.yml -t dev     # as `fnode build --ftag dev` sees it
fnode yml -i fnode.yml -t dev -o resolved.yml
```

| Option | Meaning |
| --- | --- |
| `-i`, `--input` | the file to read, relative to the working directory |
| `-t`, `--tag` | a tag; repeat it for several |
| `-o`, `--output` | write to a file instead of the terminal |

Platform and architecture tags are added as in every other command. `fnet yml` takes the same
options. Any YAML file works, not only project files.

## Example

```yaml
# fnode.yml
name: greet
features:
  s::runtime.type: node
  cli: false
  t::dev::cli: true
commands: g::file://./fnet/commands.yml
```

`fnode yml -i fnode.yml -t dev` prints:

```yaml
name: greet
features:
  cli: true
  runtime:
    type: node
commands:
  build:
    - fnode build --ftag dev
```

## What to look for

- a key that still starts with `t::` or `s::`: it stands inside a tagged object
- a value that still starts with `g::`: the source was not found
- a `null` where content was expected: the fragment path does not exist
- a section that is missing: its tag is not active

Each case is explained in `when-an-expression-is-left-unresolved.md`.
