## Query inputs: AST vs String vs Mix Rewriting

### Intro

The query layer of Mix is designed as a `filter` to `projection` pipeline: 
a series of `filter` and `projection` statements. The string form of the query
uses the pipeline operator `|` to separate statements, while the AST form is built
as an array of query operations.

Some examples:

| String                                                 | AST                                                 | Mix |
|--------------------------------------------------------|-----------------------------------------------------|-----|
| `<filter> \| <projection>`                             | `[<filter>, <projection> ]`                         | `db.filter(<filter>) \|> db.map(<projection>)` |
| `<filter1> \| ... \| <filtern> \| <projection>`        | `[<filter>, ..., <filter>, <projection> ]`          | `db.filter(<filter>) \|> ... \|> db.filter(<filter>) \|> db.map(<projection>)` |
| `<filter> \| <projection> \| <filter> \| <projection>` | `[<filter>, <projection>, <filter>, <projection> ]` | `db.filter(<filter>) \|> db.map(<projection>) \|> db.filterWithFallback(<filter>) \|> db.mapWithFallback(<projection>)` |
| `<filter> \| <projection> \| <aggregation>`            | `[<filter>, <projection>, <aggregation> ]`          | `db.filter(<filter>) \|> db.map(<projection>) \|> db.length` |

Actually executing queries, including rewriting queries based on `db.filter` expressions, is discussed on the top-level [query page](https://github.com/remixlabs/docs-public/wiki/queries). In Mix, query AST can be generated implicitly via rewriting of `db.filter` and `db.map` expressions, explicitly created as plain data like `["comparison", "==", "name", "chris"]`, or created with the helper functions like `query.eq("name", "chris")`.

### Filter

Filter statements are boolean expressions that apply tests to the records in the
database.

| Operation | Opcode      | String             | AST                                      | Mix ( `db.filter(r -> ___ )`)|
|-----------|-------------|--------------------|------------------------------------------|-----|
| ==        | `==`        | `key == val`       | `[ "comparison", "==", key, val ]`       | `r.key == val` |
| !=        | `!=`        | `key != val`       | `[ "comparison", "!=", key, val ]`       | `r.key != val` |
| >         | `>`         | `key > val`        | `[ "comparison", ">", key, val ]`        | `r.key > val`  |
| >=        | `>=`        | `key >= val`       | `[ "comparison", ">=", key, val ]`       | `r.key >= val` |
| <         | `<`         | `key < val`        | `[ "comparison", "<", key, val ]`        | `r.key < val`  |
| <=        | `<=`        | `key <= val`       | `[ "comparison, "<=", key, val ]`        | `r.key <= val` |
| Contains  | `contains`  | `key contains val` | `[ "comparison", "contains", key, val ]` | `string.contains(val, r.key)` or `array.contains(val, r.key)` or `array.contains(.key, val)` if `val` is an array |
| Like      | `like`      | `key like val`     | `[ "comparison", "like", key, val ]`     | `string.hasPrefix(val, .key)` |
| Exists    | `exists`    | `exists key`       | `[ "exists", key ]`                      | `r.key?` |
| After     | `after`     | `after val`        | `[ "after", val ]`                       | not supported |


For example
```
[
  "and",
  [ "comparison", "==", "entity", "relationship" ],
  [ "comparison", "featuresOne", "to", [ "list", {ref1}, {ref2} ]  ]
]
```

In the string form, keys and string values do not _need_ to be quoted in all cases, but the rules are not consistent across implementations and not guaranteed not to change, so it is best to keep everything quoted to avoid problems.

Additionally, there are array filtering operations defined that can identify 
membership of a key (note that either form of the opcode is allowed in the AST):

| Operation                                                        | Opcode                         | String                 | AST | Mix |
|------------------------------------------------------------------|--------------------------------|------------------------|-----|-----|
| `in` - any value in the key is a member of the array              | `in`, `featuresOne`            | `key in [...]`         | `["comparison", "in", key, [...] ]`       | `array.featuresOne(r.key, [...])` |
| `all in` - the values of the key include all members of the array | `all_in`, `featuresAll`        | `key all in [...]`     | `["comparison", "all_in", key, [...] ]`   | `array.featuresAll(r.key, [...])` |
| `not in` - the value of the key is not a member of the array      | `not_in`, `notFeaturesOne`     | `key not in [...]`     | `["comparison", "not_in", key, [...] ]`   | `not array.featuresOne(r.key, [...])` |
| `not all in` - no values of the key are members of the array      | `not_all_in`, `notFeaturesAll` | `key not all in [...]` | `["comparison", "not_all_in", key, [...]` | `not array.featuresAll(r.key, [...])` |                     

And, of course, the standard `and`, `or`, and `not` operators (also spelled `&&`, `||`, and `!`, but only `&&`/`||`/`not` are allowed in Mix) -

| Operation | String                       | AST                              | Mix |
|-----------|------------------------------|----------------------------------|-----|
| and       | `comp1 and comp2 and comp3`  | `[ "and", comp1, comp2, comp3 ]` | `db.filter(r -> expr1 && expr2)` |
| or        | `comp1 or comp2 or comp3`    | `[ "or", comp1, comp2, comp3 ]`  | `db.filter(r -> expr1 \|\| expr2)` |
| not       | `not comp`                   | `[ "not", comp ]`                | `db.filter(r -> not expr1)` |
| no-op.    | (empty string)               | `[ "nullFilter" ]`               | `db.filter(r -> true)` |


### Key Lookups, Fields and Values

For the `key` in the comparison, and later to apply values into projections, the following field values are acceptable:

| Key Type                     | String        | AST                                                                        |
|------------------------------|---------------|----------------------------------------------------------------------------|
| Bare String                  | `"field"`     | `"field"`                                                                  |
| Bare Token                   | `field`       | `[ "token", "field" ]`                                                     |
| Member of object             | `.field`      | `[ "objectMember", null, ["token", field"] ]`                              |
| Member of object (as string) | `."field"`    | `[ "objectMember", null, "field" ]`                                        |
| Member of inner object       | `inner.field` | `[ "objectMember", [ "objectMember", null, "inner"], ["token", "field"] ]` | 
| Parameter                    | `$field`      | `[ "param", "field" ]`                                                     |

[Parameters](#Query-parameters) are maps passed into the query execution runtime; if the field requested does not exist in the parameter map, an error is thrown.

Values can be tokens or any literal:

| Literal Type             | String                   | AST                                | Mix                  |
|--------------------------|--------------------------|------------------------------------|----------------------|
| null                     | `null`                   | `null`                             | `null`               |
| undefined                | `undefined`              | `[ "undefined" ]`                  | `undefined`          |
| bool                     | `true` or `false`        | `true` or `false`                  | `true` or `false`    |
| string                   | `"string"`               | `"string"`                         | `"string"`           |
| int                      | `123`                    | `123`                              | `123`                |
| number                   | `123.0`                  | `123.0`                            | `123.0`              |
| list                     | `[ l1, l2, ... ]`        | `[ "list", l1, l2, ... ]`          | `[ l1, l2, ... ]`.   |
| object (see projections) | `{ proj1, proj2, ... }`  | `[ "object", proj1, proj2, ... ]`  | `{ "foo": "bar" }`   |
| ref                      | `@abcd`                  | `[ "ref", "abcd" ]`                | `db.makeRef("abcd")` |
| token                    | `bare_word`              | `[ "token", "bare_word" ]`         | not available        |

A literal `token` to the query parser distinguishes bare words from quoted string literals.

The `["ref", "abcd"]` AST form only works in `mixquery`. Note that only the underlying ID string is indexed, so the query string `"friend" == "abcd"` is equivalent to `"friend" == @abcd` and works in all cases, while Mix ref values can be used as AST literals: `let comp = ["comparison", "==", "friend", db.makeRef("abcd")]`.

### Subqueries or Sub "filters"

A subquery is a nested filter for objects that are linked within another object. Whereas an object-member
filter looks at one inner member, a subquery can perform more complicated filters. Subqueries are limited
to filtering operations, and cannot contain projections.

| Query Example                                               | String                                          | AST | Mix |
|-------------------------------------------------------------|-------------------------------------------------|-----|-----|
| string equality for `member` of linked `inner`              | `inner.member == "test"`                        | `[ "comparison", "==", [ "objectMember", [ "objectMember", null, "inner"], ["token", "field"] ], "test" ]`                | `r.inner.member == "test"` |
| `inner` where `member` is `"test"` and `another` is `"foo"` | `inner.(member == "test" and another == "foo")` | `[ "subquery", "inner", [ "and", [ "comparison", "==", "member", "test" ], [ "comparison", "==", "another", "foo" ] ] ]` | not available (can write as `(r.inner.member == "test" && r.inner.another == "foo")`, though) |

### Query parameters

The right-hand side of a comparison can be a query parameter. Query parameters
are replaced by value literals during parsing using a parameter object that maps
parameter names to values. Missing parameters result in a parser failure.

The AST syntax of a query parameter is:

```
["param", "<parameter name>"]
```

Parameterized queries are available in the cloud agent server's [registered query](Cloud-agent-server#post-querywsapp), but not the Go DB engine in the platform server.

### Projections

Projections are the production of a new object from the input. By default, a blank
projection is just a duplication of the input. By using a projection, the input
can be narrowed down, or have inner references expanded. Projections are objects (see above)
with the list of projection members placed within, processed in order, as in:

`{ member1, member2, ... }` or `["object", member1, member2, ... ]`

| Projection Member                               | String                    | AST                                           | Mix (`db.map(r -> ___ )`) |
|-------------------------------------------------|---------------------------|-----------------------------------------------|-----|
| Simple key:value                                | `key:value`               | `[ "assignMember", "key", value ]`.           | `{key: value}` |
| A key:value can have a default                  | `key: value ?? "default"` | `[ "assignMember", "key", value, "default" ]` | `{key: withDefault("default", value)}` |
| Bare key, copies field as-is                    | `field` or `"field"`      | `[ "assignMember", "field", "field" ]`        | `{field: r.field}` |
| A bare key with a default                       | `field ?? "default"` or `"field" ?? "default"` | `[ "assignMember", "field", "field", "default" ]` | `{field: withDefault("default", r.field}` |
| Copy all of the input's fields                  | `*`                       | `[ "cloneMembers" ]`                          | `r`
| Copy all of the input's fields and recursively expand refs | `**`           | `[ "cloneMembersWithExpansion" ]`             | not available |
| Remove a key from the output                    | `-key`                    | `[ "removeMember", "key" ]`                   | `map.remove("key", r)` |
| Follow a single ref (with no further expansion) | `+key`                    | `[ "followRef", key ]`                        | `{key: db.deref(r.key)}` |
| Follow the ref defined by this key and all refs within inner objects with this key, recursively | `++key` | not supported   | not supported |

As an example, `{_rmx_id, from: {option_id:{*}, price}, name}` corresponds to

```
[ "object",
  ["assignMember", "_rmx_id", [ "token", "_rmx_id"]],
  [ "assignMember", "from", 
    [ "object",
      [ "assignMember", "option_id", ["object", ["cloneMembers"]]],
      [ "assignMember", "price", ["token", "price"]]
    ],
  ["assignMember", "name", [ "token", "name"]]
]
```

Map values in projection expressions can be either literals, input fields, or more complicated expressions involving both. In a value expression string, `field`, `.field`, and `."field"` all refer to the value of the key `"field"` in the input, but `"field"` is the literal string `"field"`.

Some example projections applied to `{"first_name": "Vijay", "last_name": "Chakravarthy"}`:

| Projection (as string) | Output |
|------------------------|--------|
| `{ first_name }`       | `{ "first_name": "Vijay" }` |
| `{ "first_name" }`     | `{ "first_name": "Vijay" }` |
| `{ .first_name }`      | `{ "first_name": "Vijay" }` |
| `{ ."first_name" }`    | `{ "first_name": "Vijay" }` |
| `{ first: first_name }`      | `{ "first": "Vijay" }` |
| `{ first: .first_name }`     | `{ "first": "Vijay" }` |
| `{ first: ."first_name" }`   | `{ "first": "Vijay" }` |
| `{ first: "first_name" }`    | `{ "first": "first_name" }` |
| `{ * }` | `{ "first_name": "Vijay", "last_name": "Chakravarthy" }` |
| `{ *, -first_name }` | `{ "last_name": "Chakravarthy" }` |


### Aggregations

Aggregations accumulate values from the list of input records into keyed lists. These
can then be further aggregated, projected, or filtered.

| Aggregation | String       | AST                                     | Mix |
|-------------|--------------|-----------------------------------------|-----|
| count       | `count()`    | `[ "invoke", ["token", "count"] ]`      | `db.length` |
| group       | `group(key)` | `[ "invoke", ["token", "group"], key ]` | not available |

### Calculations

Projected values can also be calculations, which are expressions that are computed
at time of projection. Calculations in the AST are wrapped in a list:

`[ "calculation", calc ]`

* note 1: any operation with `null` always results in `null`
* note 2: any operation with `undefined` always results in `undefined`

| Arithmetic Operation    | String    | AST                           | Result |
|-------------------------|-----------|-------------------------------|--------|
| numeric addition        | `1 + 1`   | `[ "arithmetic", "+", 1, 1 ]` | 2      |
| numeric subtration      | `1 - 1`   | `[ "arithmetic", "-", 1, 1 ]` | 0      |
| numeric multiplication  | `1 * 1`   | `[ "arithmetic", "*", 1, 1 ]` | 1      |
| numeric division        | `1 / 1`   | `[ "arithmetic", "/", 1, 1 ]` | 1      |
| numeric remainder       | `1 % 1`   | `[ "arithmetic", "%", 1, 1 ]` | 0      |

* note 3: operations with 2 integers result in an integer
* note 4: operations with 2 floats result in a float
* note 5: operations with 1 integer and 1 float result in a float
* note 6: concatenation is defined for strings, lists, and maps with the `+` operator. 
* note 7: all other combinations of types and operators result in `undefined`
