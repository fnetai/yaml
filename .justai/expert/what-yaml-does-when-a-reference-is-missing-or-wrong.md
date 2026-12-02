---
doc: yaml-failures
kind: answers

tags:
  - yaml
  - flownet
  - troubleshooting
  - errors
  - getter
  - tags
  - known-issues

audience:
  - ai-agent
  - maintainer
  - flow-author

summary: |
  What `@fnet/yaml` 0.1.52 does when something is missing or wrong, measured case by case. A missing
  file, invalid YAML, an empty document, and a `gtext::` or `gbinary::` source that cannot be read
  all throw. A `g::` on a URL or an npm package that cannot be fetched does not throw: it writes one
  line to the error output and leaves the text `g::...` in the result. A `g::` on a path that does
  not exist in the document leaves its text too, with no message at all. A fragment that finds
  nothing gives `null`. Also the behaviours that surprise: getters that point forward, keys inside a
  tagged block, the same object fetched twice, a `Buffer` in the text output. Ends with how to find
  the quiet cases.

queries:
  - "my YAML output still contains g:: as text"
  - "why is g:: not resolved in fnet.yml"
  - "value is the string g::file instead of the file content"
  - "g::../city does not work"
  - "g::/city does not work, how do I read from the root"
  - "File does not exist error from @fnet/yaml"
  - "No content provided or file could not be read"
  - "Error fetching content from https://unpkg.com"
  - "HTTP error! status: 404 from @fnet/yaml"
  - "Cannot create property on string, s:: setter error"
  - "Cannot convert undefined or null to object from @fnet/yaml"
  - "does @fnet/yaml throw when a file is missing"
  - "does @fnet/yaml throw when a URL cannot be fetched"
  - "what does a fragment return when the path does not exist"
  - "s:: or t:: keys left in the output unprocessed"
  - "t::dev:: block, keys inside it are not processed"
  - "why does my rendered YAML contain &a1 and *a1 anchors"
  - "changing one value in parsed changes another one"
  - "gbinary:: shows type Buffer and a list of numbers in the output"
  - "a getter that refers to another getter returns g:: text"
  - how do I check that every getter in a file was resolved
  - known issues of @fnet/yaml
---

# What yaml does when a reference is missing or wrong

Every case below was run against `@fnet/yaml` 0.1.52 on 2026-12-02. There are three outcomes, and
which one you get depends on the kind of expression, not on how serious the problem is.

## It throws

| Situation | Message |
| --- | --- |
| Neither `content` nor `file` was given, or the content is empty | `No content provided or file could not be read.` |
| `file` names a file that does not exist | `File <path> does not exist.` |
| The document has nothing but comments, or is `null` | `TypeError: Cannot convert undefined or null to object` |
| The YAML does not parse | `YAMLParseError` from the `yaml` package, with line and column |
| `g::file://` names a file that does not exist | `File <absolute path> does not exist.` |
| `gtext::file://` or `gbinary::file://` names a file that does not exist | `ENOENT: no such file or directory, open '<absolute path>'` |
| `gtext::` or `gbinary::` on a URL or npm path that answers with an error | `HTTP error! status: 404` |
| `s::` has to go through a value that is not an object, as in `person: text` with `s::person.name: Ada` | `TypeError: Cannot create property 'name' on string 'text'` |

One failing include fails the whole call. Nothing partial is returned.

## It leaves the expression in the output as text

These do not throw. The call succeeds, and the value in the result is the string that was written
in the file.

| Situation | What you get | Anything logged |
| --- | --- | --- |
| `g::` on a URL that answers with an error or cannot be reached | the text `g::http://...` | one line on the error output: `Error fetching content from <url>: HTTP error! status: 404`, or `fetch failed` |
| `g::npm:` on a package or path that does not exist | the text `g::npm:...` | the same line, with the `unpkg.com` URL |
| `g::` on a path that is not in the document, such as `g::nope.nothing` | the text `g::nope.nothing` | nothing |
| `g::/city` | the text `g::/city` | nothing |

Note the difference inside one family: the same unreachable URL throws with `gtext::` and
`gbinary::` and is passed over with `g::`.

Whatever reads the result next receives a string where it expected an object, a list or a number.
If a later stage complains about the type of a value that was supposed to come from elsewhere, look
for an unresolved getter first.

## It gives `null`

A fragment that finds nothing: `g::file://./base.yaml#/db/nope` is `null`. So is a fragment with
`*` or `{a,b}` anywhere but the last segment, such as `#/people/*/name`. In a `{a,b,c}` list each
name that is missing gives one `null` in its place.

A getter that points at a value that is itself `null` also gives `null`. That one is correct.

## Behaviours that surprise

### A relative getter counts objects, not indentation

```yaml
s::city: Istanbul
user:
  profile:
    city: g::../city      # stays "g::../city"
    c2: g::../../city     # Istanbul
rootCity: g::/city        # stays "g::/city"
```

`./` is the object the getter's key is in, here `profile`. One `../` reaches `user`, which has no
`city`. Two reach the root. To read from the root at any depth, write the plain path: `g::city`.
There is no `/` form.

### A getter cannot see a getter written below it

```yaml
a: g::b      # becomes the text "g::c"
b: g::c      # 1
c: 1
```

The getter pass walks the document once, from the top. When `a` is resolved, `b` still holds its
own expression, and that text is what `a` receives. Written in the other order, `c`, then `b`, then
`a`, all three are `1`.

### Keys inside a tagged block are not processed

```yaml
t::dev::block:
  t::prod::a: 1
  s::x.y: 2
  plain: 3
```

With the tag `dev` this gives a `block` whose keys are literally `t::prod::a`, `s::x.y` and `plain`.
The tag is removed from the outer key, and the object under it is not visited again in the key
pass. Getters inside it are resolved, because they run in a later pass over the whole document.

Writing the tagged key as a setter avoids it:

```yaml
t::dev::s::block:
  t::prod::a: 1
  s::x.y: 2
  plain: 3
```

gives `block: { plain: 3, x: { y: 2 } }`. An untagged `block:` is processed normally as well.

### The same object fetched twice is one object

```yaml
o:
  k: 1
a: g::o
b: g::o
```

In `parsed`, `o`, `a` and `b` are the same object. Setting `parsed.a.k = 2` afterwards changes all
three. In `content`, the YAML text, the object is written once with an anchor and referred to by
alias:

```yaml
o: &a1
  k: 1
a: *a1
b: *a1
```

That is valid YAML and reads back to the same values. A tool that does not expand aliases will not
see `a` and `b` as objects. This is also what `fnet yml` prints for such a file.

### A `Buffer` has no YAML form

`gbinary::` puts a `Buffer` into `parsed`. In `content` it appears as a map with `type: Buffer` and
`data:` holding one number per byte. Use `parsed` for binary values.

### A tag with nothing after it is not a tag

The key `"t::dev"` on its own is left as it is, whether `dev` is active or not. A tag needs a key
after it: `t::dev::name`.

### A document that is not a map

A document whose top level is a list is processed item by item. A document that is a single scalar
comes back as that scalar.

## Finding the quiet cases

Nothing in the node reports an unresolved getter or an unprocessed key. Two checks do:

- Render the file and search the output: `fnet yml --input fnet.yml --tag dev`. A value that starts
  with `g::` is a getter that was not resolved. A key that starts with `s::` or `t::` sits inside a
  tagged block. Prefixes of the flow runtime, such as `e::` and `v::`, are meant to remain.
- In code, walk `parsed` after the call and fail on any string that starts with `g::`, `gtext::` or
  `gbinary::`.

For remote sources, also watch the error output for `Error fetching content from`. It is the only
trace a failed `g::` on a URL or an npm path leaves.
