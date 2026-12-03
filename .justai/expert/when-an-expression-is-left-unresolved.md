---
tags:
  - yaml
  - flownet
  - troubleshooting
  - getter
  - tags
  - errors

summary: |
  `@fnet/yaml` stops with an error in two cases only: a `file://` source that does not exist,
  and a file with no content. Everything else is quiet: an unresolved getter stays in the
  result as text, a missing fragment gives `null`, an inactive tag removes the key. This page
  lists each symptom with its cause and fix.

queries:
  # Questions
  - "Why is g:: still in my output as text?"
  - "Why did my getter return null?"
  - "Why is a key missing from my processed fnode.yml?"
  - "Why is the literal key s::... in my features?"
  - "Why does my command group not exist when I run frun?"
  - "Does @fnet/yaml throw when a reference is missing?"
  - "How do I find a getter that did not resolve?"

  # Noun/keyword phrases
  - "Unresolved getter"
  - "Troubleshooting a project file"
  - "null from a fragment"

  # Imperative/task forms
  - "Debug a project file"
  - "Find a getter that did not resolve"
  - "Check why a key is missing"

  # Symptoms
  - "File does not exist error from fnode build"
  - "No content provided or file could not be read"
  - "Error fetching content from unpkg.com"
  - "A value still reads g:: in the processed file"
  - "A value is null where content was expected"
  - "A key is missing from the processed file"
  - "A key still reads s:: or t::"
  - "My whole features section was replaced"
  - "Command group not found although it is in the project file"
---

# When an expression is left unresolved

Most mistakes in a project file do not stop the CLI. They leave a trace in the processed file.
Print it with `fnode yml -i fnode.yml -t <tag>` and compare with this list.

## The command stops

| Message | Cause |
| --- | --- |
| `File <path> does not exist.` | a `g::file://` (or the input file itself) points to nothing. Relative paths start at the folder of the file that holds the getter. |
| `No content provided or file could not be read.` | the file is empty |

## A value still reads `g::...`

| Cause | Fix |
| --- | --- |
| the path does not exist in this file | check the path; a plain path starts at the root |
| the getter is not the whole value (`"x g::name"`) | give it a key of its own |
| it points at a getter written further down | move the source above it |
| `g::/key` | drop the slash |
| a URL or npm source could not be fetched | read the `Error fetching content from ...` line in the output |

## A value is `null`

The source was found but the fragment after `#/` does not exist in it. With `{a,b}` each
missing name gives one `null` in the list.

## A key is missing

Its tag is not active. Tags are the `--ftag` values plus platform and architecture. Check the
flag: it is `--ftag dev` with two dashes, and `frun <group> --ftag dev` for command groups.

`Command group '<name>' not found` from `frun` has the same cause when the group is tagged.

## A key still reads `s::...` or `t::...`

It stands inside an object that belongs to a tagged plain key:

```yaml
t::dev::features:
  s::cli.mcp.enabled: true     # not processed
```

Keys inside such an object are taken as they are. Put the path in the tagged key:

```yaml
t::dev::s::features.cli.mcp.enabled: true
```

## A whole section was replaced

An active `t::dev::features: {...}` replaces the plain `features`. To add to it instead, use
`t::dev::merge::features: {...}` or a setter.

## Related

- `see-the-processed-file-with-fnode-yml.md`
- `how-tags-decide-what-a-build-sees.md`
- `read-a-value-from-the-same-file.md`
