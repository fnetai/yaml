---
tags:
  - yaml
  - flownet
  - getter
  - fragment
  - include

summary: |
  Add `#/path/to/key` to a getter to take one part of the source instead of all of it:
  `g::file://./fnet/targets.yaml#/npm-default/version`. The last segment may be `*`, a
  `{a,b}` list or a pattern such as `lint_*`, and then the result is a list.

queries:
  # Questions
  - "How do I take one key out of another YAML file?"
  - "What does #/ mean after a file path in g::?"
  - "How do I read the version from fnet/targets.yaml into another file?"
  - "How do I include only one section of a YAML file?"
  - "How do I pick several keys of a file as a list?"
  - "What does a fragment return when the key is missing?"

  # Noun/keyword phrases
  - "g::file:// fragment with * or {a,b}"
  - "URL fragment path extraction in @fnet/yaml"
  - "Fragment"
  - "#/path"
  - "#/* and #/{a,b}"
  - "g::file://./file.yaml#/key"

  # Imperative/task forms
  - "Take one key out of another file"
  - "Read the version from fnet/targets.yaml"
  - "Pick several keys of a file"

  # Symptoms
  - "My fragment returned null"
---

# Take part of a file with a fragment

A getter normally brings the whole source. `#/` followed by a path selects one part of it.

## Example

```yaml
# anywhere in the project
version: g::file://./fnet/targets.yaml#/npm-default/version
package: g::file://./fnet/targets.yaml#/npm-default/params/name
```

With the `fnet/targets.yaml` that `fnode create --name greet` writes, this gives
`version: 0.1.0` and `package: "@fnet/greet"`.

## The forms

The examples read this file, `shared.yml`:

```yaml
name: base
port: 80
t::dev::port: 3000
db: { host: localhost, pool: 5 }
people: [{ name: Ada }, { name: Linus }]
lint_js: eslint .
lint_css: stylelint .
```

| Getter | Result |
| --- | --- |
| `g::file://./shared.yml#/db/host` | `localhost` |
| `g::file://./shared.yml#/people/1/name` | `Linus` |
| `g::file://./shared.yml#/people[0]/name` | `Ada` |
| `g::file://./shared.yml#/db/*` | `[localhost, 5]` |
| `g::file://./shared.yml#/{name,port,nope}` | `[base, 80, null]` |
| `g::file://./shared.yml#/lint_*` | `[eslint ., stylelint .]` |
| `g::file://./shared.yml#/port` | `80`, and `3000` with the tag `dev` |
| `g::file://./shared.yml#/db/nope` | `null` |

## Rules

- Segments are separated by `/`. A number is a position in a list; `key[n]` works too.
- `*`, `{a,b}` and a pattern with `*` are allowed in the last segment only. They return a list.
- The fragment is taken after the source was processed, so it sees that file's tags and setters.
- A path that does not exist gives `null`, without an error.
- Fragments work with `file://`, `https://` and `npm:` sources. They apply to `g::` only;
  `gtext::` and `gbinary::` always return the whole source.

## Related

- Whole files: `split-a-project-file-with-g-file.md`
- Lists built from fragments: `combine-files-and-lists-with-merge-and-push.md`
