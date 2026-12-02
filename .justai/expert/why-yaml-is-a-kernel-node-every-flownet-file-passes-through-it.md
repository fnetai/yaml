---
doc: yaml-kernel-node
kind: answers

tags:
  - yaml
  - flownet
  - fnet
  - fnode
  - cli
  - kernel-node
  - tags
  - flow-step

audience:
  - ai-agent
  - maintainer
  - flow-author

summary: |
  Why `@fnet/yaml` is a kernel node of Flownet. The CLI (`fnetai/cli`) reads every project file
  through it: `fnet.yml`, `fnode.yml`, the flows file, `fnet/targets.yaml`, the commands `frun` runs
  and the `.fnet` configuration files. The tags it passes are the `--ftag` values plus the platform
  and the CPU architecture. A flow can also call the node as a step with the key `yaml`; the builder
  compiles that into `call: npm:@fnet/yaml`. This document lists those places, shows how to render a
  file the way the CLI sees it (`fnet yml`), and says which prefixes this node acts on and which it
  leaves for the flow runtime (`e::`, `v::`). Measured with `@fnet/yaml` 0.1.52 and fnet CLI 1.26.1.

queries:
  - why is @fnet/yaml a kernel node of Flownet
  - which files does the fnet CLI read through @fnet/yaml
  - "can I use g:: and t:: in fnet.yml"
  - "can I use s:: in fnode.yml"
  - how does --ftag work in fnet
  - what does --ftag do to fnet.yml
  - which tags does the fnet CLI pass to yaml
  - are darwin and arm64 tags set automatically in fnet
  - how do I build two variants from one fnet.yml
  - how do I split fnet.yml into several files
  - how do I see what the CLI reads from my fnet.yml
  - what does fnet yml do
  - how do I render a YAML file with tags from the command line
  - how do I load a YAML file inside a flow
  - "what does a step with yaml: do in a flow"
  - "[npm-block] yaml --> @fnet/yaml"
  - yaml step in a flow says File does not exist
  - what does the yaml step return
  - "what is the difference between g:: and e:: in a flow file"
  - "which prefixes belong to @fnet/yaml and which to the flow runtime"
  - "are r:: and b:: implemented in @fnet/yaml"
  - "does a .fnet config file support gtext::"
  - how do I read a mounted secret file into a .fnet config
---

# Why yaml is a kernel node: every Flownet file passes through it

## The short answer

A Flownet project is described in YAML: what it is called, what it builds, which flows it has, where
it is published, which commands it offers. The CLI never reads those files with a plain YAML parser.
It hands each one to `@fnet/yaml` together with the tags of the current run and works with what
comes back. So the expressions of this node are available in every one of those files, and a change
in this node changes how every Flownet project is read.

The second reason is in the flow builder: `yaml` is one of the step keys it knows by name.

Everything here was measured on 2026-12-02 with `@fnet/yaml` 0.1.52 and fnet CLI 1.26.1.

## The files the CLI reads through it

| File | Read when | In `fnetai/cli` |
| --- | --- | --- |
| `fnet.yml`, the project file of a flow project | every `fnet` command | `src/fnet-cli/context.js` |
| `fnode.yml`, the project file of a node project | every `fnode` command | `src/fnode-cli/context.js` |
| the flows file: the path given on the command line, else `main:` from the project file, else `fnet/flows.yaml`, else `flow.main.yaml` | every `fnet` command, unless `flows:` is written inline in the project file | `src/fnet-cli/context.js` |
| `fnet/targets.yaml`, the publish targets | every `fnet` and `fnode` command, if the file exists | both `context.js` files |
| the project file again, for its `commands:` | `frun <group>` and `frun --list` | `src/utils/common-run.js` |
| `fnet/input.yaml` and `fnet/output.yaml`, the schemas | when the project readme is generated | `src/builder/api/create-project-readme/index.js` |
| a flow given as text instead of an object | when the flow is built | `src/builder/wf-builder.js` |
| a configuration file such as `.fnet/<name>.fnet` | whenever `@fnet/config` loads one | `@fnet/config`, which depends on `@fnet/yaml` |

## The tags the CLI passes

The tags of a run are the values of `--ftag`, plus two the CLI adds by itself: the platform
(`darwin`, `linux`, `win32`) and the CPU architecture (`arm64`, `x64`). A project file can therefore
branch on the machine without anyone passing a flag.

```yaml
name: demo
features:
  cli: false
  t::dev::cli: true
t::darwin::os: mac
t::linux::os: linux
```

On a Mac, with no flag, this is read as `features.cli: false` and `os: mac`. With the tag `dev` it is
read as `features.cli: true` and `os: mac`.

This repo's own `fnode.yaml` uses exactly that: `t::dev::cli: true` gives the development build a
command line harness that the published package does not have.

## What this makes possible in a project file

- **One file, several builds.** Keys under `t::<tag>::` exist only when the tag is passed. A project
  can describe a command line tool and a server in one `fnet.yml`, each with its own name, flows
  file and features, and build one of them with `--ftag <tag>`.
- **A project file made of several files.** `commands: g::file://./fnet/commands.yml` keeps the
  commands in their own file. `g::file://./fnet/flow.yml#/main` takes one flow out of a file that
  holds several.
- **One place for a value.** A schema written once in a flow file can be pulled into the project
  file with a fragment, so the two cannot drift apart.
- **Secrets that are not in the file.** In a `.fnet` configuration file,
  `apiKey: gtext::file:///mnt/secrets/API_KEY` reads the mounted file when the configuration is
  loaded. The file in the repo carries a path and no secret.

## Seeing a file the way the CLI sees it

`fnet yml` and `fnode yml` run a file through the node and print the result.

```
fnet yml --input demo.yaml              # prints the rendered YAML
fnet yml --input demo.yaml --tag dev    # the same with the tag dev
fnet yml -i demo.yaml -o out.yaml       # writes it to a file
```

The option here is `--tag` (`-t`), repeatable, not `--ftag`. The platform and architecture tags are
added as in every other command. This is the quickest way to answer "what does my project file turn
into with this tag".

## The `yaml` step in a flow

A flow can call the node itself. The builder keeps a list of fifteen step keys that it compiles
into a call to an npm package: `config`, `yaml`, `prompt`, `shell`, `fetch`, `filemap`, `invoke`,
`ai`, `http-server`, `list-files`, `up-list-files`, `auto-conda-env`, `ollama-chat`, `html-link`
and `html-script`. `yaml` maps to `@fnet/yaml`.

```yaml
flows:
  main:
    steps:
      - load:
          yaml: ./data.yaml
          assign:
            - doc: e::result.parsed
      - done:
          return: v::doc
```

During the build the log shows `[npm-block] yaml --> @fnet/yaml`. The step becomes
`call: npm:@fnet/yaml` and the package is added to the built project's dependencies.

Two forms:

- **Short.** `yaml: <path>`. The value becomes the argument `file`.
- **Full.** `yaml:` with an object. The object is the argument list of the node: `file` or `content`,
  `tags`, `cwd`.

```yaml
- load:
    yaml:
      file: /abs/path/data.yaml
      tags: [dev]
```

The result of the step is what the node returns: `raw` (the text as read), `content` (the processed
document as YAML text) and `parsed` (the processed document as an object). Most flows want
`e::result.parsed`.

Two things to know, both measured:

- **A relative `file` is resolved against the working directory of the running process**, not
  against the flow file. `fnet cli` runs the build from `.workspace/`, so `yaml: ./data.yaml`, with
  `data.yaml` beside `fnet.yml`, ends with `File ./data.yaml does not exist.` The same build started
  from the project directory finds the file. An absolute path works from anywhere.
- **The step does not inherit the tags of the build.** `--ftag` shapes the project file and the flow
  when they are read. The document a step loads at run time is processed with the `tags` the step
  passes, and with none if it passes none.

## Whose prefix is whose

A flow file contains two families of `prefix::` expressions, and they are carried out at different
times by different code.

| Prefix | Carried out by | When |
| --- | --- | --- |
| `s::`, `t::`, `g::`, `gtext::`, `gbinary::`, `merge::`, `push::` | `@fnet/yaml` | when the file is read, before the builder sees it |
| `e::`, `v::`, `for::`, `m::`, `f::` | the flow builder and runtime (`@fnet/expression`) | when the flow is built and when it runs |

This node leaves every prefix it does not know untouched. `a: e::v.x + 1` and `b: v::name` come out
exactly as written, as do keys such as `"e::k"`. That is why both families can live in one file:
`s::args.name: app` inside a step is a setter and is gone by the time the builder reads the
step, while `assign: [{ config: e::result.data }]` reaches the runtime intact.

The builder's source also reserves `r::` ("yaml replacer") and `b::` ("yaml builder/blocks") for
this node. Neither is implemented in 0.1.52: a key or value that starts with `r::` or `b::` passes
through unchanged.
