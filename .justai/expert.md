---
tags:
  - yaml
  - flownet
  - index
  - project-file
  - tags
  - expressions

summary: |
  The index for `@fnet/yaml` (repo `fnetai/yaml`): the Flownet node that reads YAML with tags,
  setters and getters. The CLI reads every project file through it, so this is where to look
  for anything about the syntax of `fnode.yml`, `fnet.yml` and the files they include. Each
  line below names one document and the question it answers.

queries:
  # Questions
  - "What is the fnetai/yaml repo?"
  - "Where is the documentation of @fnet/yaml?"
  - "Which documents explain the syntax of a Flownet project file?"
  - "What should I read before writing fnode.yml?"
  - "Which version of @fnet/yaml do these documents describe?"

  # Noun/keyword phrases
  - "Index of @fnet/yaml documents"
  - "@fnet/yaml"
  - "fnetai/yaml documents"
  - "Project file syntax documents"

  # Imperative/task forms
  - "Find the document for a project file expression"
  - "Start learning the project file syntax"
---

# `@fnet/yaml`

The Flownet node that reads YAML. It takes a file and a list of tags, carries out the
expressions in keys and values (`s::`, `t::`, `g::`, `gtext::`, `gbinary::`, `merge::`,
`push::`) and returns plain YAML. Every Flownet project file is read through it.

Every example in these documents was run with `@fnet/yaml` 0.1.52 through the Flownet CLI
1.26.1 (`fnode yml`, `fnode build`, `frun`).

## Start here

| Document | Answers |
| --- | --- |
| `what-fnet-yaml-is-and-where-a-flownet-project-uses-it.md` | what it is, which files pass through it, the list of expressions |
| `see-the-processed-file-with-fnode-yml.md` | how to print a file the way the CLI sees it |

## Writing a project file

| Document | Answers |
| --- | --- |
| `turn-a-feature-on-only-in-development-builds.md` | `t::dev::cli: true` and `--ftag dev` |
| `how-tags-decide-what-a-build-sees.md` | the rules of `t::`, platform tags, variants of one project |
| `set-a-nested-value-with-s.md` | `s::runtime.type: bun` |
| `split-a-project-file-with-g-file.md` | `commands: g::file://./fnet/commands.yml`, `gtext::` |
| `take-part-of-a-file-with-a-fragment.md` | `#/path`, `*`, `{a,b}` |
| `reuse-yaml-from-an-npm-package-or-a-url.md` | `g::npm:` and `g::https://` |
| `read-a-value-from-the-same-file.md` | `g::name`, `g::./x`, `g::../x` |
| `combine-files-and-lists-with-merge-and-push.md` | `merge::commands`, `merge::/`, `push::` |

## When something is off

| Document | Answers |
| --- | --- |
| `when-an-expression-is-left-unresolved.md` | each symptom with its cause and fix |

## Beyond project files

| Document | Answers |
| --- | --- |
| `call-fnet-yaml-from-code-or-from-a-flow-step.md` | the function, its arguments, the `yaml:` flow step |
| `the-yaml-repo-as-an-example-node-project.md` | this repo as a template for a library node |
