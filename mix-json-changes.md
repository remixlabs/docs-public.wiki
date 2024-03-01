# Changes in the JSON representation

(September 2021, amp PR 1710)

## Mix values and their JSON representation

The Mix type system is richer than what can be directly represented in JSON. This means that there are more types than just null/number/bool/string/array/map, as can be expressed in JSON. For example, there are case types: The Mix expression
```
> ok("hello")
```
does not have a counterpart in JSON. Other such examples are:

 - database references
 - calendar dates (as defined by the Mix `calendar` module)
 - color values (as defined by the Mix `color` module)

However, these types can be mapped into the JSON space, and on this page we show how.

Note that there are also types that cannot be mapped to JSON at all, e.g.
 - streams
 - closures
 - tokens

These types are essentially non-serializable.

## The idea of escape tags

Continuing the example of `ok("hello")`, we picked this JSON representation for it:
```
{ "_rmx_type": "{tag}case:ok",
  "_rmx_value": "hello"
}
```
The idea is that a special `_rmx_type` field is taken as indicator that a value follows that is normally not part of JSON. In particular, the `{tag}` is the marker for escaping from the JSON system. Following `{tag}` the string includes a tag type ("case") and a tag annotation ("ok"). Note that a couple of types do no need the annotation, and omit it.

In Mix, you can get the JSON representation this way:
```
> string.formatEscJSON(ok("hello"))
"{ \"_rmx_type\": \"{tag}case:ok\", \"_rmx_value\": \"hello\" }"
```
Note that there is also a function `string.formatJSON` (without `Esc`), but this function fails when it finds a value that would need an escape tag.

Now, what happens when you enter in Mix an object that includes an escape tag? Let's try:
```
> def x = { "_rmx_type": "{tag}case:ok", "_rmx_value": "hello" }
> x._rmx_type
"{tag}case:ok"
> x._rmx_value
"hello"
```
Well, what you get is an object, and **not** the value `ok("hello")`. This might be confusing on the first glance, but it only means that `ok("hello")` creates a value in memory that is not an object, and that there is a difference between that in-memory value and its JSON representation.

Now, just to test this further out: what happens when you request the JSON representation of `x`?
```
> string.formatEscJSON(x)
"{ \"_rmx_type\": \"{str}{tag}case:ok\", \"_rmx_value\": \"hello\" }"
```
As you can see, there is now another tag `{str}` before `{tag}`, and the meaning of `{str}` is that it cancels the meaning of `{tag}`. This is like "double backslash" in string literals. Note that `{str}` is **only** used in `_rmx_type` fields.

### Change: (almost) no tags in strings

In the old version of the JSON representation, we also used tags in normal strings, e.g. `"{bin}ABCD"` or `"{ref}123"`. **This is no longer done, with the sole exception of `_rmx_type` strings.**

### Change: database refs look different

The consequence is that refs are no longer written like e.g. `"{ref}123"`, but that they use the object form from above, i.e.
```
{"_rmx_type": "{tag}ref", "_rmx_value": "123"}
```

### Reference doc of the JSON representation

Have a look here: https://github.com/remixlabs/protoquery/wiki/escjson


## How to create database refs

Because strings like `"{ref}123"` are now "just strings" and no longer references the question arises how to create refs programmatically. There are several ways:

1. Extract the database ref from the result of a query
1. Create a ref from a string with the function `db.makeRef`
1. For constants, use the new `_escJSON_` notation in Mix (see below)

For example, `db.makeRef("{ref}123")` turns the normal string `"{ref}123"` into a db reference.

Note that:
 - there is also `db.isRef(x)` for testing whether `x` is a db ref
 - in Mix, a db reference can be used wherever a string is accepted, e.g. you can call `string.length`
 - the `mix_client` utility displays db references differently (-> try it)

## Parsing and printing JSON from Mix

We have now in the `string` module:
```
formatJSON : data -> string
formatEscJSON : data -> string
parseJSON : string -> data
parseJSONResult : string -> result(string,data)
parseEscJSON : string -> data
parseEscJSONResult : string -> result(string,data)
```

The functions with `Esc` in the name understand the special meaning of `{tag}` in the `_rmx_type` field, whereas the other functions don't.

**Change:** In the old version, the JSON functions always interpreted escaping. Now you can choose.

Think twice before enabling the escape tags! Often, JSON comes from external data sources or is sent to other systems. These don't have any clue of the escape tags. Also, permitting escape tags in input means that data could be interpreted in surprising ways - e.g. data sources could send JSON that is taken as db refs, and this can change how the db reacts on queries where such data is involved.

## Create constants from JSON in Mix

In particular for use in the builder there is now a special notation for creating constant values from JSON, e.g.
```
def const = _escJSON_ {_rmx_id: {"_rmx_type": "{tag}ref", "_rmx_value": "123"}, name: "foo" }
```

Note that
 - the value after `_escJSON_` must be a constant
 - the `{tag}` in `_rmx_type` fields is interpreted
 - there is currently no check whether the value is correctly formed

## JSON in the Track protocol

We used to interpret escape tags everywhere in the Track protocol. **This is now changing.**

**Requests:** In requests, the interpretation of escape tags is off by default. You can enable it on a case by case basis, though:

For example, `msg_view_invoke` takes a couple of parameters:
```
{ _rmx_type: "msg_view_invoke",
  name: "...",
  env: "...",
  arg: ...
}
```
Now, for `arg` it is now possible to enable the escape tags:
```
{ _rmx_type: "msg_view_invoke",
  name: "...",
  env: "...",
  arg: ...,
  argEscEnabled: true
}
```

This mechanism is only implemented for the few parameters where this might be useful:
 - msg_view_load: for the `args` parameter there is `argsEscEnabled`
 - msg_view_push: for the `args` parameter there is `argsEscEnabled`
 - msg_view_input: for the `value` parameter there is `valueEscEnabled`
 - msg_view_invoke: for the `arg` parameter there is `argEscEnabled`. Note that the escape tags are always enabled for `nextActions`.

**Responses:** The Track responses are still formatted with escape tags - simply because there is the chance that any type appears in the output, and there must a way to represent the output.


