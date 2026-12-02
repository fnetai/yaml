---
doc: yaml-expert
kind: answers-index

tags:
  - answers
  - index
  - yaml
  - flownet
  - fnet
  - kernel-node

audience:
  - ai-agent
  - maintainer
  - flow-author

summary: >
  The index for yaml, published as `@fnet/yaml`: the Flownet node that takes a YAML document and a
  list of tags and carries out the expressions written in its keys and values (`s::`, `t::`, `g::`,
  `gtext::`, `gbinary::`, `merge::`, `push::`). It is a kernel node of Flownet: the CLI reads every
  project file through it, and a flow can call it as a step with the single key `yaml`. This
  document says what the node is and routes the rest to three deep documents.

queries:
  - what is @fnet/yaml
  - what is the fnetai/yaml repo
  - what does the yaml node do in Flownet
  - which expressions does @fnet/yaml support
  - what is a kernel node in Flownet
  - which Flownet nodes are built into the flow builder
  - where is the source of @fnet/yaml
  - how do I run the tests of @fnet/yaml
  - "frun test-setters fails with No content provided or file could not be read"
  - why did the CLI rename fnode.yaml to fnode.yml
---

# yaml (`@fnet/yaml`)

**What is it?** A Flownet node: one async function. It takes YAML, as text or as a file path, and a
list of tags. It returns the same document with its expressions carried out: values written to
paths, branches kept or dropped by tag, other files and URLs pulled in, objects merged and arrays
appended.

**Why is it a kernel node?** Two reasons, and both are in the CLI's code (`fnetai/cli`).

1. The CLI reads every project file through it: `fnet.yml`, `fnode.yml`, the flows file,
   `fnet/targets.yaml`, the `commands:` that `frun` runs, and the `.fnet` configuration files. What
   this node understands is therefore what every Flownet file may contain.
2. The flow builder knows it by name. A step with the key `yaml` is compiled into a call to this
   package, the same way `shell` is compiled into a call to `@fnet/shell-flow`.

**Where is it?** On npm as `@fnet/yaml`, version 0.1.52 when this was written. The whole node is one
file, `src/index.js`. The repo is itself an fnode project, described by `fnode.yaml`.

## The deep documents

- [Why yaml is a kernel node: every Flownet file passes through it](expert/why-yaml-is-a-kernel-node-every-flownet-file-passes-through-it.md):
  which files the CLI reads through it, which tags it passes, the `yaml` step of a flow, and which
  prefixes belong to this node and which to the flow runtime.
- [The expressions yaml understands and the order they run in](expert/the-expressions-yaml-understands-and-the-order-they-run-in.md):
  the reference. Each expression with input and measured output, the four passes, fragments, and
  what the order of the passes allows.
- [What yaml does when a reference is missing or wrong](expert/what-yaml-does-when-a-reference-is-missing-or-wrong.md):
  what throws, what quietly stays in the output as text, what becomes `null`, and how to catch the
  quiet cases.

## Working on the node itself

Everything below was measured on 2026-12-02 with the fnet CLI 1.26.1.

- `frun build-dev` builds the node with the `dev` tag. That tag turns on `features.cli`, which is
  the harness in `cli/index.js`.
- `tests/` holds pairs: `<name>.fnet` is the configuration of one run and names the YAML file to
  process, `<name>.yaml` is that file. `fnode.yaml` groups them into commands such as
  `frun test-setters`, and each step is `fnode cli:dev --config <name>`. A run prints the result. It
  asserts nothing, so a person or an agent has to read the output.
- These commands do not work at present. Every run ends with `No content provided or file could not
  be read.` The harness asks `@fnet/config` for the configuration named `<name>` in `tests/`.
  `@fnet/config` 0.2.33 tries the extensions `.yml` and `.yaml` before `.fnet`, so it finds
  `<name>.yaml`, the data file, and returns that as the configuration. It has no `file` key, and the
  node is called with nothing to process.
- Before `frun build-dev` has been run, the same commands print nothing at all.
- The CLI renames `fnode.yaml` to `fnode.yml` in the working tree the first time a command runs.
  The repo tracks `fnode.yaml`, so the rename shows up as a deleted and an untracked file.

To check a behaviour today, call the node directly, or render a file with `fnet yml`, as the first
deep document shows.
