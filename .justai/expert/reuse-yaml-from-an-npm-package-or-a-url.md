---
tags:
  - yaml
  - flownet
  - getter
  - npm
  - http
  - reuse
  - input-schema

summary: |
  A getter can read from a published npm package (`g::npm:<package>@<version>/<file>`) or from
  a URL (`g::https://...`). Every published Flownet node ships its `fnet/input.yaml`, so one
  project can reuse the input schema of another node by name and version.

queries:
  # Questions
  - "How do I reuse the input schema of another Flownet node?"
  - "How do I load a YAML file from an npm package with g::npm:?"
  - "How do I load YAML from a URL in fnode.yml?"
  - "How do I share configuration between Flownet projects?"
  - "Where does g::npm: fetch from?"
  - "What happens when a g::npm: or g::https:// source cannot be fetched?"
  - "Can I read package.json of an npm package from YAML?"

  # Noun/keyword phrases
  - "g::npm:@fnet/config@0.2.33/fnet/input.yaml"
  - "g::npm:"
  - "g::https://"
  - "unpkg"
  - "Shared configuration"

  # Imperative/task forms
  - "Reuse the input schema of another node"
  - "Load YAML from an npm package"
  - "Share configuration between projects"

  # Symptoms
  - "My g::npm: value stays in the output as text"
---

# Reuse YAML from an npm package or a URL

Getters are not limited to local files. Two more sources let projects share content.

## From an npm package

```yaml
input: g::npm:@fnet/config@0.2.33/fnet/input.yaml
```

The form is `g::npm:<package>@<version>/<path inside the package>`. The file is fetched from
`https://unpkg.com/<package>@<version>/<path>`.

A Flownet node published to npm contains `dist/`, `fnet/input.yaml` and `fnet/output.yaml`. So
the input schema of any published node can be read by name. Fragments work:

```yaml
name_help: g::npm:@fnet/config@0.2.33/fnet/input.yaml#/properties/name/description
yaml_version: g::npm:@fnet/yaml@0.1.52/package.json#/version
```

JSON is valid YAML, which is why `package.json` can be read this way.

## From a URL

```yaml
base: g::https://example.com/shared/base.yaml
```

## Rules

- The source is processed with the tags of the current run before it is used.
- `gtext::` and `gbinary::` accept the same sources and return text or bytes.
- Each source is fetched once per run, however many getters point to it.
- A build that uses these getters needs network access. Pin the version in an `npm:` getter so
  that a build stays repeatable.

## When the fetch fails

`g::` does not stop the command. It prints one line and leaves the getter in the result as text:

```text
Error fetching content from https://unpkg.com/@fnet/nope@1.0.0/x.yaml: HTTP error! status: 404
```

```yaml
value: g::npm:@fnet/nope@1.0.0/x.yaml
```

Look for that line in the build output when a section is missing.

## Related

- Local files: `split-a-project-file-with-g-file.md`
- Part of a source: `take-part-of-a-file-with-a-fragment.md`
- All quiet failures: `when-an-expression-is-left-unresolved.md`
