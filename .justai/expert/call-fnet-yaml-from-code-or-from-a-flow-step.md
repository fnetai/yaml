---
tags:
  - yaml
  - flownet
  - library
  - api
  - flow-step
  - npm

summary: |
  Outside project files, `@fnet/yaml` is one async function: give it `file` or `content` plus
  `tags`, get back `{ raw, content, parsed }`. In a flow it is a built-in step: `yaml: <file>`
  calls it without an import, and the builder adds the dependency.

queries:
  # Questions
  - "How do I call @fnet/yaml from JavaScript?"
  - "What arguments does @fnet/yaml take?"
  - "What does @fnet/yaml return?"
  - "How do I read a YAML file with tags in my own node?"
  - "How do I load a YAML file in a Flownet flow step?"
  - "What does the yaml step do in a flow?"
  - "How do I give my own tool a config file with tags and includes?"
  - "Relative path of a yaml step in a flow, relative to what?"

  # Noun/keyword phrases
  - "fnetYaml({ file, tags })"
  - "@fnet/yaml API"
  - "yaml step"
  - "yaml: flow step"
  - "content, file, tags, cwd"
  - "raw, content, parsed"
  - "Node that reads YAML with includes and tags"

  # Imperative/task forms
  - "Parse YAML with tags in my own code"
  - "Load a YAML file inside a flow"
  - "Give a tool a config file that supports tags and includes"

  # Symptoms
  - "My flow step cannot find the YAML file next to fnet.yml"
  - "File settings.yaml does not exist."
---

# Call `@fnet/yaml` from code or from a flow step

The node that reads project files is also an ordinary package. Use it when your own node or
flow has a YAML file that should support tags, setters and getters.

## From code

```js
import fnetYaml from '@fnet/yaml';

const { parsed } = await fnetYaml({ file: './settings.yaml', tags: ['dev'] });
```

In a node project the import is enough. The builder finds it in `src/index.js` and adds
`@fnet/yaml` to the dependencies.

| Argument | Meaning |
| --- | --- |
| `file` | path of the YAML file; relative paths start at `cwd` |
| `content` | YAML text, used when no `file` is given |
| `tags` | list of active tags, default `[]` |
| `cwd` | start of relative paths, default the working directory of the process |

| Returned | Meaning |
| --- | --- |
| `parsed` | the processed document as an object |
| `content` | the processed document as YAML text |
| `raw` | the text as it was read |

The function adds no tags by itself. Platform and architecture tags are added by the Flownet
CLI; pass what your code needs.

## As a flow step

```yaml
# fnet/flows.yaml
main:
  steps:
    - read-settings:
        yaml:
          file: ../settings.yaml
          tags: [dev]
        assign:
          - settings: e::result.parsed
    - done:
        return:
          port: e::v.settings.port
```

- `yaml:` with an object passes the same arguments as the function.
- `yaml: ./settings.yaml` is the short form for `{ file: ./settings.yaml }`.
- The step's result is the returned object, so the data is `result.parsed`.
- `fnet build` adds `@fnet/yaml` to the generated `package.json`.
- A relative `file` starts at the working directory of the running process. `fnet cli` runs
  inside `.workspace/`, which is why the example says `../settings.yaml`.

## Errors

The function throws `File <file> does not exist.` and
`No content provided or file could not be read.` Other problems are quiet; see
`when-an-expression-is-left-unresolved.md`.
