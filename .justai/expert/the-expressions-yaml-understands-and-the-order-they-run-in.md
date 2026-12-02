---
doc: yaml-expressions-reference
kind: answers

tags:
  - yaml
  - flownet
  - reference
  - setter
  - getter
  - tags
  - merge
  - push
  - fragments

audience:
  - ai-agent
  - maintainer
  - flow-author

summary: |
  The reference for `@fnet/yaml` 0.1.52: every expression with an input and the output it was
  measured to produce. The node makes four passes over the whole document, in this order: keys with
  `s::` (write a value to a path) and `t::` (keep or drop by tag), then values with `g::`,
  `gtext::`, `gbinary::` (read from this document, a file, a URL or an npm package), then
  `merge::` (deep merge into a path), then `push::` (append to an array). Also: how a call looks,
  what it returns, how `#/fragment` selects part of a file, how relative paths are resolved, and
  what the order of the passes allows and forbids.

queries:
  - "@fnet/yaml expression reference"
  - "what do s:: g:: and t:: mean in a Flownet YAML file"
  - "what does s:: do in fnet.yml"
  - "what does t:: do in fnet.yml"
  - "what does g:: do in fnet.yml"
  - "how do I include another YAML file with g::file://"
  - "how do I take one key out of another YAML file"
  - "what does #/ mean after a file path in g::"
  - "g::file:// fragment with * or {a,b}"
  - "what is the difference between g:: gtext:: and gbinary::"
  - "how do I load a YAML file from an npm package with g::npm:"
  - "how do I load YAML from a URL with g::https://"
  - "how does merge:: work in @fnet/yaml"
  - "how does push:: work in @fnet/yaml"
  - "does merge:: concatenate arrays"
  - "in which order does @fnet/yaml process s:: t:: g:: merge:: push::"
  - "how do nested tags work, t::prod::t::local::"
  - "does a t:: key override a plain key with the same name"
  - "how do relative getters work, g::./ and g::../"
  - "is a g:: path relative to the current object or to the root"
  - "relative file:// path in an included YAML file, relative to what"
  - what does @fnet/yaml return
  - what arguments does @fnet/yaml take
  - is the same file fetched twice when two getters point at it
  - do tags apply to an included file
---

# The expressions yaml understands and the order they run in

Every output below was produced by `@fnet/yaml` 0.1.52 on 2026-12-02.

## The call

```js
import fnetYaml from '@fnet/yaml';

const { raw, content, parsed } = await fnetYaml({ file: 'fnet.yml', tags: ['dev'] });
```

| Argument | Meaning |
| --- | --- |
| `content` | The YAML as text. |
| `file` | A path to read instead. Relative paths are resolved against `cwd`. Wins over `content`. |
| `tags` | A list of strings. Default: empty. |
| `cwd` | Where relative paths start. Default: the working directory of the process. When `file` is given, the directory of that file is used for everything inside it. |

| Returned | Meaning |
| --- | --- |
| `raw` | The text as it was read. |
| `content` | The processed document as YAML text. |
| `parsed` | The processed document as an object. |

## Where an expression may stand

| Expression | Stands in | Does |
| --- | --- | --- |
| `s::<path>` | a key | writes the value to that path, below the object the key is in |
| `t::<tag>::<rest>` | a key | keeps `<rest>` as the key if the tag is active, drops the entry if not |
| `g::<source>` | a value | replaces the value with what the source holds |
| `gtext::<source>` | a value | replaces the value with the source's text, unparsed |
| `gbinary::<source>` | a value | replaces the value with the source's bytes, a `Buffer` |
| `merge::<path>` | a key | deep merges the value into that path |
| `push::<path>` | a key | appends the value to the array at that path |

A getter must be the whole value. `"see g::v"` and `" g::v"` are left as they are.

## The four passes

The node does not process a document top to bottom once. It makes four passes over the whole tree:

1. keys: `s::` and `t::`
2. values: `g::`, `gtext::`, `gbinary::`
3. keys: `merge::`
4. keys: `push::`

What follows from that order:

- A setter's value may be a getter. `s::a.b: g::c` with `c: 7` gives `a: { b: 7 }`.
- A tagged value may be a getter. `t::dev::flows: g::file://./flows.yaml` loads the file only into a
  run that has the tag `dev`, because the entry is gone before the getter pass otherwise.
- `merge::` and `push::` work with what getters brought in, so layers can come from other files.
- `merge::` runs before `push::`, wherever they stand in the file:

```yaml
push::a.list: [9]
merge::a:
  list: [1]
```

gives `a: { list: [1, 9] }`.

## `s::`, the setter

```yaml
s::person.name: Ada
s::person.langs[0]: en
```

gives

```yaml
person:
  name: Ada
  langs:
    - en
```

- The path uses dots for keys and `[n]` for array positions. Missing levels are created.
- An existing object on the way is kept and written into. `person: { age: 3 }` plus
  `s::person.name: Ada` gives `person: { age: 3, name: Ada }`.
- The path starts at the object the key stands in, so a setter inside `features:` writes below
  `features`.
- Keys inside the value are processed too. `s::a.b:` with the value `{ s::c.d: 1 }` gives
  `a: { b: { c: { d: 1 } } }`.

## `t::`, the tag

```yaml
cli: false
t::dev::cli: true
```

With no tags this is `cli: false`. With `tags: ['dev']` it is `cli: true`.

- An entry whose tag is not active is removed, value and all.
- An active tagged key replaces a plain key of the same name, whether it stands before or after it.
- When two active tags set the same key, the one written later in the file wins.
- Tags chain: `t::prod::t::local::s::a.b: 1` is kept only when both `prod` and `local` are active.
- What follows the tag may be a plain key, a setter, `merge::` or `push::`:
  `t::dev::s::repo.url: http://x` writes into an existing `repo` object when `dev` is active.
- Tags work at any depth, including inside the items of a list.
- A kept key moves to the end of its object: `a: 1`, `t::dev::b: 2`, `c: 3` comes out in the order
  `a`, `c`, `b`.
- When a tagged plain key holds an object, the keys inside that object are not processed. The other
  document, on what goes wrong, shows this case and the way around it.

## `g::`, reading from the same document

```yaml
city: Paris
address:
  city: Rome
  a: g::city            # Paris
  b: g::./city          # Rome
  c: g::../city         # Paris
  e: g::address.city    # Rome
```

- A plain path, `g::city` or `g::people[0].name`, always starts at the root of the document, no
  matter how deep the getter stands.
- `./` starts at the object the getter's key is in: `g::./city` is a sibling.
- Each `../` goes one object up from there. From inside `address`, which is one level deep,
  `g::../city` is the root's `city`. From two levels deep it takes `../../`.
- There is no `/` form. `g::/city` does not resolve.
- Getters work inside lists: `list: [g::v, plain]` gives `[1, "plain"]` when `v` is 1.
- The pass goes through the document once, top to bottom. A getter that points at a value written
  earlier gets the resolved value. A getter that points at another getter written later gets that
  getter's text. Put the source above the reference.

## `g::`, reading from outside

| Source | Example |
| --- | --- |
| a file | `g::file://./fnet/commands.yml`, `g::file:///abs/path/file.yaml` |
| a URL | `g::https://example.com/base.yaml` |
| an npm package, fetched from `unpkg.com` | `g::npm:@fnet/yaml@0.1.52/package.json` |

- The source is parsed as YAML (JSON is YAML, so `package.json` works) and **processed by this same
  node, with the same tags**, before its content is used. An included file may use every expression
  itself, and its `t::` keys follow the tags of the outer run.
- A relative `file://` path is resolved against the directory of the file that contains the getter.
  An included file can include its own neighbours with `./`.
- A document that came from a URL or from npm has no directory. A relative `file://` path inside it
  is resolved against the caller's directory.
- Within one call each source is read once. Three getters on the same URL, with or without
  fragments, produced one request.

## Fragments: part of a source

`#/` after the source selects a path inside it. The examples read this file, `base.yaml`:

```yaml
name: base
port: 80
t::dev::port: 3000
db: { host: localhost, pool: 5 }
people: [{ name: Ada }, { name: Linus }]
comment_a: first
comment_b: second
```

| Getter | Result |
| --- | --- |
| `g::file://./base.yaml#/db/host` | `localhost` |
| `g::file://./base.yaml#/people/1/name` | `Linus` |
| `g::file://./base.yaml#/people[0]/name` | `Ada` |
| `g::file://./base.yaml#/db/*` | `[localhost, 5]`, the values of the object |
| `g::file://./base.yaml#/people/*` | the list itself |
| `g::file://./base.yaml#/{name,port,nope}` | `[base, 80, null]`, one entry per name |
| `g::file://./base.yaml#/comment_*` | `[first, second]`, the values of the matching keys |
| `g::file://./base.yaml#/port` with the tag `dev` | `3000` |
| `g::file://./base.yaml#/db/nope` | `null` |

- Segments are separated by `/`. A number is a list position, and `key[n]` is accepted too.
- `*`, a `{a,b}` list and a pattern such as `comment_*` are allowed in the last segment only, and
  they return a list. Anywhere else the result is `null`.
- The fragment is taken from the source after the source was processed, so it sees the result of
  that file's own tags, setters and getters.
- Fragments apply to `g::`. `gtext::` and `gbinary::` return the whole source.

## `gtext::` and `gbinary::`

`gtext::file://./note.txt` gives the file's text as a string, for example `"hello\nworld\n"`.
Nothing in it is parsed or processed. Use it for prompts, templates and secret files.

`gbinary::file://./logo.png` gives a `Buffer` in `parsed`. Both accept `file://`, `http(s)://` and
`npm:`.

## `merge::`, deep merge into a path

```yaml
db:
  host: a
  pool: 1
merge::db:
  pool: 9
  ssl: true
```

gives `db: { host: a, pool: 9, ssl: true }`.

- The value may be a list of layers. They are merged in order and the result is merged into the
  path:

```yaml
merge::cfg:
  - g::file://./base.yaml#/db
  - pool: 99
```

gives `cfg: { host: localhost, pool: 99 }`.

- Objects are merged key by key, at every depth. Anything else replaces: a list replaces a list
  (`list: [1, 2]` merged with `list: [3]` is `[3]`), and a layer that is not an object replaces
  what came before it.
- `merge::/` and `merge::` with an empty path merge into the object the key stands in.
- A tagged layer joins the plain one: `merge::cfg: { a: 1 }` and `t::dev::merge::cfg: { b: 2 }` give
  `cfg: { a: 1, b: 2 }` with the tag `dev`.

## `push::`, append to a list

```yaml
list: [1]
push::list: [2, 3]
```

gives `list: [1, 2, 3]`.

- A single value is appended as one item. `push::list: 5` on a missing path gives `[5]`.
- A list is appended item by item, and a list of lists is flattened one level:
  `push::list: [[1, 2], 3]` gives `[1, 2, 3]`.
- If the path holds something that is not a list, it is replaced by a new list.
- A tagged push joins the plain one: `push::list: [1]` and `t::dev::push::list: [2]` give `[1, 2]`
  with the tag `dev`.

## What the node leaves alone

Any `prefix::` it does not know. `e::`, `v::` and the other prefixes of the flow runtime pass
through as written, in keys and in values.
