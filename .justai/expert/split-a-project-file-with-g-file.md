---
tags:
  - yaml
  - flownet
  - getter
  - include
  - project-file
  - commands
  - input-schema

summary: |
  A value written as `g::file://./path.yml` is replaced by the content of that file. Use it to
  keep `commands`, `input` and `flows` in their own files under `fnet/`. The included file is
  processed with the same tags and may include further files.

queries:
  # Questions
  - "How do I split fnode.yml into several files?"
  - "How do I keep the commands of a Flownet project in a separate file?"
  - "How do I include another YAML file in fnet.yml?"
  - "What does g::file://./fnet/flows.yaml mean?"
  - "How do I point the input of a node at fnet/input.yaml?"
  - "A relative g::file:// path is relative to what?"
  - "Do tags apply to an included file?"
  - "How do I load a text file into a YAML value?"
  - "What is the difference between g::, gtext:: and gbinary::?"

  # Noun/keyword phrases
  - "g::file://"
  - "gtext::"
  - "gbinary::"
  - "commands: g::file://./fnet/commands.yml"
  - "Include"

  # Imperative/task forms
  - "Split a project file into several files"
  - "Keep commands in a separate file"
  - "Load a text file into a YAML value"

  # Symptoms
  - "File ./fnet/commands.yml does not exist."
  - "My g::file:// inside a sentence is left as text"
---

# Split a project file with `g::file://`

`g::file://<path>` is written as a value. The CLI reads that file and puts its content in place
of the value.

## The usual layout

```yaml
# fnode.yml
name: greet
input: g::file://./fnet/input.yaml
commands: g::file://./fnet/commands.yml

features:
  s::runtime.type: node
```

```yaml
# fnet/commands.yml
build:
  - fnode build --ftag dev
test:
  - fnode cli --name Ada
```

`frun build` and `frun --list` see the groups as if they were written in `fnode.yml`. A flow
project does the same with `flows: g::file://./fnet/flows.yaml`.

Keeping the schema in `fnet/input.yaml` has a second use: that file is also printed in the
generated readme and shipped in the npm package.

## Rules

- The getter must be the whole value. `"see g::file://./a.yml"` is left as text.
- A relative path starts at the folder of the file that contains the getter, not at the working
  directory. An included file can include its own neighbours with `./`.
- The included file is processed first, with the same tags. Its `t::`, `s::` and `g::` work.
- A file that does not exist stops the command: `File <path> does not exist.`
- The same file used by several getters is read once per run.

## Text and bytes

| Getter | Gives |
| --- | --- |
| `g::file://./a.yml` | the parsed and processed YAML |
| `gtext::file://./prompt.md` | the file as one string, untouched |
| `gbinary::file://./logo.png` | the bytes |

```yaml
description: gtext::file://./fnet/description.txt
```

## Related

- Only part of a file: `take-part-of-a-file-with-a-fragment.md`
- Several files into one section: `combine-files-and-lists-with-merge-and-push.md`
- From npm or a URL: `reuse-yaml-from-an-npm-package-or-a-url.md`
