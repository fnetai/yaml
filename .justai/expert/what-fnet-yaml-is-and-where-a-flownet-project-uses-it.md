---
tags:
  - yaml
  - flownet
  - project-file
  - fnode
  - fnet
  - tags
  - expressions

summary: |
  `@fnet/yaml` is the Flownet node that reads YAML. It takes a YAML file and a list of tags,
  carries out the expressions written in keys and values, and returns plain YAML. The Flownet CLI
  reads every project file through it, so its expressions are the language of `fnode.yml` and
  `fnet.yml`.

queries:
  # Questions
  - "What is @fnet/yaml?"
  - "What does the yaml node do in Flownet?"
  - "Which files of a Flownet project are read through @fnet/yaml?"
  - "Why can I write s:: and g:: in fnode.yml?"
  - "What do s::, t:: and g:: mean in a Flownet project file?"
  - "Which expressions can I use in fnode.yml or fnet.yml?"
  - "Where do the tags of a Flownet build come from?"
  - "I see g::file:// in a new Flownet project, what is it?"

  # Noun/keyword phrases
  - "Flownet project file syntax"
  - "@fnet/yaml"
  - "fnetai/yaml"
  - "YAML with tags, setters and getters"
  - "s::, t::, g::, gtext::, gbinary::, merge::, push::"
  - "Project file language"

  # Imperative/task forms
  - "Understand what @fnet/yaml is for"
  - "Learn the expressions of a project file"
  - "Read YAML with includes, tags and references"
---

# What `@fnet/yaml` is and where a Flownet project uses it

`@fnet/yaml` reads a YAML file together with a list of tags. It carries out the expressions it
finds in keys and values and returns plain YAML. The Flownet CLI (`fnode`, `fnet`, `frun`) reads
every project file through it. That is why a project file can set nested values, switch parts on
and off by tag, and pull content from other files.

## You meet it in every new project

`fnode create` and `fnet create` write project files that already use it:

```yaml
# fnode.yml, written by `fnode create --name greet`
name: greet
features:
  s::runtime.type: node
```

```yaml
# fnet.yml, written by `fnet create --name flow1`
name: flow1
flows: g::file://./fnet/flows.yaml
features:
  s::runtime.type: node
```

## The files the CLI reads through it

| File | What it holds |
| --- | --- |
| `fnode.yml` or `fnet.yml` | the project: name, `features`, `input`, `commands`, `flows` |
| `fnet/targets.yaml` | where the project is published |
| `fnet/input.yaml`, `fnet/output.yaml` | the schemas that go into the generated readme |
| any file a getter points to | for example `fnet/flows.yaml` or `fnet/commands.yml` |

## The tags of a run

Every CLI command passes the same tag list to all of these files:

- the values of `--ftag`, for example `fnode build --ftag dev`
- the platform: `darwin`, `linux` or `win32`
- the architecture: `arm64` or `x64`

## The expressions

| Expression | Stands in | Does |
| --- | --- | --- |
| `s::<path>` | a key | sets a nested value: `s::runtime.type: bun` |
| `t::<tag>::<key>` | a key | keeps the key only when the tag is active |
| `g::<source>` | a value | replaces the value with content from this file, another file, a URL or an npm package |
| `gtext::<source>` | a value | the same, but as raw text |
| `gbinary::<source>` | a value | the same, but as bytes |
| `merge::<path>` | a key | deep merges objects into the path |
| `push::<path>` | a key | appends items to the list at the path |

They run in this order over the whole file: `s::` and `t::`, then the getters, then `merge::`,
then `push::`.

## Related

- Tags: `how-tags-decide-what-a-build-sees.md`
- Other files: `split-a-project-file-with-g-file.md`
- See the result: `see-the-processed-file-with-fnode-yml.md`
- Outside project files: `call-fnet-yaml-from-code-or-from-a-flow-step.md`
