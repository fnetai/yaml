---
tags:
  - yaml
  - flownet
  - getter
  - reference
  - project-file

summary: |
  `g::<path>` with a plain path copies a value from the same file, counted from the root:
  `g::app.name`. `g::./key` reads a sibling and each `../` goes one object up. Write the
  source above the place that reads it.

queries:
  # Questions
  - "How do I reuse a value from the same YAML file?"
  - "How do I reference another key in fnode.yml?"
  - "Is a g:: path relative to the current object or to the root?"
  - "How do relative getters work, g::./ and g::../?"
  - "Why does g::../city not resolve?"
  - "Does g::/city work?"
  - "Why does my g:: reference return the text of another getter?"

  # Noun/keyword phrases
  - "g:: local getter"
  - "g::name"
  - "g::./ and g::../"
  - "Local reference"

  # Imperative/task forms
  - "Avoid repeating a value in a Flownet project file"
  - "Reuse a value from the same file"
  - "Reference another key in the project file"

  # Symptoms
  - "My g:: reference stays in the output as text"
  - "g::/city is left as text"
---

# Read a value from the same file

A getter can point into the file it stands in. Use it to write a value once.

## Example

```yaml
name: greet
description: Says hello

meta:
  title: g::name              # greet
  label: "node g::name"       # stays as written: a getter must be the whole value
```

## The three forms

```yaml
city: Paris
people:
  - name: Ada
address:
  city: Rome
  a: g::city              # Paris  (plain path: from the root)
  b: g::address.city      # Rome   (plain path: from the root)
  c: g::people[0].name    # Ada
  d: g::./city            # Rome   (sibling)
  e: g::../city           # Paris  (one object up)
  deep:
    f: g::../city         # Rome   (one object up from "deep")
    g: g::../../city      # Paris
```

| Form | Starts at |
| --- | --- |
| `g::a.b` | the root of the file, wherever the getter stands |
| `g::./a` | the object the getter's key is in |
| `g::../a` | one object above that; repeat `../` to go further |

There is no leading-slash form. `g::/city` is left as text; a plain path already starts at the
root.

## Rules

- The getter must be the whole value.
- Getters are resolved top to bottom, once. A getter that points at a value written above it
  gets the final value. A getter that points at another getter written below it gets that
  getter's text. Put the source first.
- A path that does not exist leaves the getter in the result as text, without an error.
- Setters and tags run before getters, so `g::` sees values written with `s::` and `t::`.

## Related

- Values from other files: `split-a-project-file-with-g-file.md`
- When it stays unresolved: `when-an-expression-is-left-unresolved.md`
