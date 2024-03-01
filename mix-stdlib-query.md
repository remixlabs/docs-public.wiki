# Standard library - `query`

Module:
```
module query

// Types
type ast = data

def cmp : string -> string -> data -> ast
def cmpExpr : string -> ast -> data -> ast

def eq : string -> data -> ast
def neq : string -> data -> ast
def lt : string -> data -> ast
def gt : string -> data -> ast
def le : string -> data -> ast
def ge : string -> data -> ast
def contains : string -> data -> ast
def like : string -> data -> ast
def featuresOne : string -> data -> ast
def featuresAll : string -> data -> ast

def nullFilter : ast
def token : string -> ast

def exists : string -> ast
def after : string -> ast
def not_ : ast -> ast
def and : data -> ast    // array(ast) -> ast
def or : data -> ast    // array(ast) -> ast
def invoke : string -> data -> ast   // string -> array(ast) -> ast

def object : data -> ast    // array(ast) -> ast
def cloneMembers : ast
def cloneMembersWithExpansion : ast
def assignMember : string -> ast -> ast
def removeMember : string -> ast
def objectMember : ast -> string -> ast
def followRef : ast -> ast

def scalarFallback : data -> ast
def scalarIndexed : data -> ast
def listFallback : data -> ast
def listIndexed : data -> ast

def count : ast
def group : string -> ast

def filterOfMap : data -> ast
def filterOfMapFallback : data -> ast
def projectionOfMap : data -> ast // object -> ast

module end
```

## Types

```
  type ast = data
```

The type `ast` represents the abstract syntax tree defining our query and projection language. Currently these queries can be applied to the database but soon they will be applicable to plain data as well.

An example:

```
> db.head() |> db.processPipeline([q.eq("foo", "bar"), q.count])
| .:1:1 (to 1:63): $value : db.query
$value = { data: [ [ "comparison", "==", [ "token", "foo" ], "bar" ], [ "invoke", [ "token", "count" ] ] ], db: "main", includeDeleted: false, includeSuperseded: false, label: "", post: [  ], postFilter: [  ], type: "rmx", unrestricted: false }
```

ASTs are represented as JSON data in an implementation-defined way. There are a number of helper functions in this module that create ASTs in the right format.

## Primary documentation

See https://github.com/remixlabs/mix-rs/wiki/MixQuery-%E2%80%90-writing-queries

## AST nodes for filters:

 - `cmp(op, field, value)`: compares the `field` of the current record with `value`. Comparisons: `==`, `!=`, `like` (prefix), `contains`. The `value` can be a string, a boolean, or null. Helpers for specific operators also exist, eg, `eq` and `neq`.
 - `cmpExpr(op, fieldExpr, value)`: same, but arbitrary ast expression is accepted for the field
 - `exists(field)`: tests whether the current record has a field `field`
 - `after(watermark)`: tests whether the current record is after `watermark`
 - `featuresOne(field, list)`: whether `field` is a scalar and an element of `list`, or a list and has a non-empty intersection with `list`. `list` should be an AST element constructed via `listIndexed` or `listFallback`.
 - `featuresAll(field, list)`: whether `field` is a list and contains all elements of `list` (if `list` only has one element, a scalar field can match, too). `list` should be an AST element constructed via `listIndexed` or `listFallback`.
 - `not_(ast)`: negates the condition expressed by `ast`
 - `and([ast1, ast2, ...])`: all the conditions must be true
 - `or([ast1, ast2, ...])`: one of the conditions must be true
 - `nullFilter`: ast element that is ignored when it is part of an AND or OR expression; as a top-level filter it matches everything
 - `token(name)`: represents a string token, distinct from a string literal. They are equivalent in a filter expression but in projection expressions tokens represent field lookups but strings are literal strings.

For example, the condition `.field == "foo"` would be expressed by
```
query.cmp("==", "field", "foo")
```

Note that field names are simply represented as strings (nested fields like `"foo.bar.baz"` are allowed), and literal values are allowed as plain strings, bools, or null.

## AST nodes for projections:

 - any scalar (string, number, boolean, or null) just means itself as value
   + note that it might be dangerous to include values directly, because arrays and maps have meanings. It is recommended to call `scalarIndexed` or `scalarFallback` for additional safety.
 - `scalarIndexed(v)`: checks if `v` is an indexed scalar value, and if so, creates this value as AST node. Any other type is rejected with a runtime error.
 - `scalarFallback(v)`: any serializable scalar that we can test against in Mix
 - `listIndexed(a)`, `listFallback(a)`: same, but lists of scalars
 - `objectMember(obj_ast, fieldname)`: access the field `fieldname` from the object built by `obj_ast`. In order to access the current object, pass `null` as `obj_ast`. You can nest arbitrarily: `objectMember(objectMember("foo", "bar"), "baz")`, etc.
 - `followRef(value_ast)`: when `value_ast` evaluates to a db reference, the reference is followed and replaced by the corresponding record
 - `invoke(name, [arg1, arg2, ...])`: invoke the function `name` of the db engine
 - `object([mem1, mem2, ...])`: create a new object from the member expressions (e.g. `assignMember`). Inside `object` you can use:
    + `cloneMembers`: clone the members of the current object
    + `cloneMembersWithExpansion`: clone the members, and while doing so, expand any references, even recursively
    + `assignMember(fieldname, value_ast)`: set the member `fieldname` to `value_ast`. If `value_ast` is another `object` this also descends into the current object while evaluating `value_ast`
    + `removeMember(fieldname)`: remove the member `fieldname` from the object being built

For example, the projection `{ cde: { *, -bar }}` would be expressed by
```
object( [ assignMember("cde", astObject( [ cloneMembers, removeMember("bar") ] )) ])
```

Note that a full query pipeline corresponds to an **array** of AST nodes, e.g. the pipeline `part1 | part2 | part3` would be an array of three AST nodes.

You can use AST nodes in three ways:
 - Inside a `db.filter` you can use any of the AST nodes for filters. The AST node must be "evaluated" at the right place using `db.eval` (i.e. call `db.eval` with the AST node as parameter).
 - Inside a `db.map` you can use any of the AST nodes for projections. Again, `db.eval` must be called with the AST node.
 - Run them directly using `db.process`

See the [stdlib-db wiki](stdlib-db) page for more details.

## Map constructors

Helper functions are provided to easily construct filters and projections from plain maps.

`{"a": "A", "b": true, "c": {"d": "D"}} |> q.filterOfMap` is equivalent to `q.and([q.eq("a", "A"), q.eq("b", true), q.eq("c.d", "D")])`.

`{"a": "A", "b": 42} |> q.filterOfMapFallback` is equivalent to `q.and([q.eq("a", "A"), q.eq("b", q.scalarFallback(42))])`.

`{"a": "A", "b": true, "c": {"d": "D"}} |> q.projectionOfMap` is equivalent to the string projection expression `{a, b, c : {d}}` or the AST

```
q.object(
  [q.assignMember("a", q.objectMember(null, "a")), 
   q.assignMember("b", q.objectMember(null, "b")),
   q.assignMember("c", q.object(q.assignMember("d", q.objectMember("c", "d"))))
])
```

Note that for projections, the values in the map are ignored, we just want the keys.
