---
tags:
  - yaml
  - flownet
  - node-project
  - example
  - fnode
  - project-structure
  - testing
  - publishing

summary: |
  The `fnetai/yaml` repo is a complete, small Flownet node project: one function in
  `src/index.js`, a project file, a development-only CLI used as test runner, test cases as
  data files, and an npm target. Read it as a template for a node that is published as a
  library.

queries:
  # Questions
  - "What files does a Flownet node project have?"
  - "How is the @fnet/yaml repo organized?"
  - "How do I structure a Flownet node that is published as a library?"
  - "How do I test a Flownet node with data files?"
  - "What is cli/index.js in a Flownet node project?"
  - "How do I build and test the yaml repo?"
  - "How is @fnet/yaml published to npm?"
  - "Where does the readme of a published Flownet node come from?"

  # Noun/keyword phrases
  - "fnetai/yaml"
  - "Library node"
  - "cli/index.js"
  - "Node test runner"
  - "Case files"

  # Imperative/task forms
  - "Show me a real Flownet node project"
  - "Structure a node that is published as a library"
  - "Test a node with data files"
  - "Build and test the yaml repo"

  # Symptoms
  - "frun test-setters prints No content provided or file could not be read"
---

# The yaml repo as an example node project

A Flownet node project holds only what its author decides: the function, its description and
where it goes. The CLI generates everything else under `.workspace/`. This repo shows the whole
of it in a few files.

## What is in the repo

| Path | Role |
| --- | --- |
| `src/index.js` | the node: one default export, `async ({ content, file, tags, cwd }) => ({ raw, content, parsed })` |
| `fnode.yaml` | the project file: name, features, commands. The CLI prefers the name `fnode.yml` and renames the file the first time a command runs here. |
| `fnet/input.yaml` | the input schema of the function |
| `fnet/how-to.md` | the developer guide |
| `readme.md` | the introduction |
| `fnet/targets.yaml` | the npm target and its version |
| `cli/index.js` | a development-only CLI, used as the test runner |
| `tests/` | test cases and their input documents |

Not in the repo: `package.json`, a bundler config, type files, `dist/`. The build writes them
to `.workspace/`, which is ignored by git. Dependencies are read from the imports in
`src/index.js` and `cli/index.js`.

## The project file

```yaml
name: fnet-yaml

features:
  app: false
  cli: false
  t::dev::cli: true
```

A library: no app, no CLI. The tag `dev` opens a CLI for development only, so the published
package stays a plain library.

## The development loop

```bash
frun build-dev      # fnode build --ftag dev
frun test-tags      # runs each case of one category
frun test-all       # runs every category
frun --list         # every group with its description
```

A test step is `fnode cli:dev --config <case>`. `cli:dev` runs from source, so an edit to
`src/index.js` needs no rebuild.

## The test runner

Because `cli/index.js` exists, the generated CLI wraps it instead of calling the node directly:

```js
import fnetConfig from '@fnet/config';
import Node from "../src/index.js";

export default async ({ config = "setter-basic" } = {}) => {
  const args = (await fnetConfig({ rel:"../tests", name: config })).data;
  const result = await Node(args);

  if (result) {
    console.log('\n=== Captured Output ===');
    console.log(JSON.stringify(result, null, 2));
  }

  return result;
};
```

A case is a file with the arguments of the node, `tests/<case>.fnet`:

```yaml
file: ../tests/tag-basic.yaml
tags:
  - dev
```

Adding a test means adding a case file and one line to a command group. No test framework.

## Name the case files apart

`@fnet/config` 0.2.33 looks for `<name>.yml`, then `<name>.yaml`, then `<name>.fnet`. In this
repo a case and its input share a name (`tag-basic.fnet`, `tag-basic.yaml`), so a fresh install
loads the input document as the case and prints
`No content provided or file could not be read.` When you copy the pattern, keep the names or
the folders apart, for example `tests/cases/<case>.fnet` and `tests/data/<case>.yaml`.

## Publishing

```yaml
# fnet/targets.yaml
npm-publish:
  type: npm
  enabled: true
  version: 0.1.52
  params:
    name: "@fnet/yaml"
```

`frun deploy` runs `fnode deploy`: a plain build (no `dev` tag, so no CLI), then every enabled
target. The npm target raises the patch version, publishes and writes the new version back to
this file. The published readme is `readme.md`, then `fnet/how-to.md`, then the input schema
from `fnet/input.yaml`.

## Related

- The tag pattern: `turn-a-feature-on-only-in-development-builds.md`
- Command groups: the `@fnet/shell-flow` documents
