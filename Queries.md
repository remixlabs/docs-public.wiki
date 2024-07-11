Every Remix runtime has a set of one or more associated databases, which can be accessed from within Mix, and for server environments, over HTTP. This page discusses database queries generally, with more detail available in several related pages:

* [database concepts](database): general discussion of the Remix database model
* [query syntax](query-syntax): full documentation of the query string syntax and underlying AST
* [db stdlib module](mix-stdlib-db): using the `db` module to interact with databases in Mix
* [query stdlib module](mix-stdlib-query): using the `query` module to construct query AST
* [platform server API](platform-server-api#Queries): querying the platform server via HTTP

At a high level, a Remix database consists of a linear record store and an associated index. Records are untyped and can include any "serializable" Mix data (the Mix `data` type). This includes the usual JSON types, as well as database references and case types like dates and times from the `calendar` module. The indexing is dynamic and automatic: there is no user control over which fields are indexed. Every field that can be indexed is (more on this below). In addition to selecting specific records (a "filter"), a query can include functions that modify the record stream ("projections"). For example, a typical projection selects out a few fields and provides default values.

A parsed query passes through several layers of execution:

1. The indexed part of the query, if any, is computed, yielding a set of database rows. The actual records are read from the record store lazily as input to the next steps.
2. If there are non-indexed parts of the query, they are performed on the stream of materialized records from the first step. This includes any projections.
3. In Mix, a query can also include post-processing, which are arbitrary filters/projections that are executed in the Mix VM rather than the DB engine.

In Mix, the final result is a stream of (potentially modified) database records (type `map(data)`). Over HTTP, the result is an array of encoded records; by default the encoding is JSON, but MessagePack is also supported.

# Overview: Ways to query

Each Remix runtime includes a DB engine, which implements query operations in terms of a [query AST](query-syntax). Either in Mix or over HTTP, you can specify this AST directly as JSON. Mix and HTTP queries both also support a string syntax that can be parsed to AST. For simple queries this is often simplest, but it adds unnecessary overhead, and should never be used with user-provided input, to avoid quoting/injection issues. Finally, in Mix there is also a "query rewriting" feature, where the compiler attempts to turn normal Mix functions into query elements. With this approach you can write queries in Mix almost identically to how they would be expressed as filters/projections of plain data.

Here is a simple example, executed several different ways: querying for records with `entity` of `person`, extracting their `first_name` and `last_name` fields, and adding a `name` field that joins them. The corresponding query string is `"entity" == "person" | { first_name, last_name, name: first_name + " " + last_name}`.

In Mix, you can execute this query and get the results as an array like this:

```
> db.query(db.mainDB, "\"entity\" == \"person\" | { first_name, last_name, name: first_name + \" \" + last_name }") |> db.toArray
$value = [ { first_name: "Vijay", last_name: "Chakravarthy", name: "Vijay Chakravarthy" }, { first_name: "Didier", last_name: "Prophete", name: "Didier Prophete" } ]
```

The first argument to `db.query` is the database to query; see the [relevant section](https://github.com/remixlabs/docs-public/wiki/mix-stdlib-db#kinds-of-databases) of the `db` module documentation for more. `db.toArray` takes an unevaluated query, executes it, and materializes the full result array. `db.toStream` returns a lazily-evaluated stream that can be passed to a stream consumer.

You can also take the same query and execute it over HTTP:

```
$> curl -H "Authorization: Bearer $AMP_TOKEN" https://example.remixlabs.com/a/myapp/query --url-query 'query="entity" == "person" | { first_name, last_name, name: first_name + " " + last_name }'
[{"first_name":"Vijay","last_name":"Chakravarthy","name":"Vijay Chakravarthy"},{"first_name":"Didier","last_name":"Prophete","name":"Didier Prophete"}]
```

(Passing the raw output to `jq` is often helpful.)

The AST corresponding to this query is:

```
[
  ["comparison", "==", "entity", "person"],
  [
    "object",
    ["assignMember", "first_name", ["token", "first_name"]],
    ["assignMember", "last_name", ["token", "last_name"]],
    ["assignMember", "name", ["calculation", ["arithmetic", "+", ["calculation", ["arithmetic", "+", ["token", "first_name"], " "]], ["token", "last_name"]]]]
  ]
]
```

The literal value of the AST can be passed in Mix like:

```
db.head() |> db.processPipeline([["comparison", "==", "entity", "person"], ["object", ...]]) |> db.toArray
```

Or you can construct it with methods from the the `query` module:

```
db.head() |> db.processPipeline([query.eq("entity", "person"), query.object([query.assignMember("first_name", query.objectMember(null, "first_name")), query.assignMember("first_name", query.objectMember(null, "first_name")), ["calculation", ...]])) |> db.toArray
```

(Note that the `calculation` AST is not implemented in `query` yet.)

Finally, there is another way to express this query in Mix: via the "rewriting" feature. An unevaluated query object can have additional filters or projections applied to it via `db.filter` and `db.map`:

```
> db.query(db.mainDB, "") |> db.filter(r -> r.entity == "person") |> db.map(r -> {first_name: r.first_name, last_name: r.last_name, name: r.first_name + " " + r.last_name}) |> db.toArray
$value = [ { first_name: "Vijay", last_name: "Chakravarthy", name: "Vijay Chakravarthy" }, { first_name: "Didier", last_name: "Prophete", name: "Didier Prophete" } ]
```

This is described as "rewriting" because the Mix compiler takes Mix code and rewrites it as DB query AST -- the runtime code that is executed is the same as the first example.

A powerful extension of the rewriter is being able to include arbitrary Mix expressions that are not supported by the index or DB engine, but can be executed as Mix code. In this case, the DB engine does as much of the query as it can, then streams the results into the Mix VM, where further filtering/mapping can be done. To take advantage of this, use `db.filterWithFallback` and `db.mapWithFallback`; the non-fallback versions will give a compilation error if an expression is passed that cannot be handled by the DB engine.

## More on querying in Mix

The HTTP query API is fairly straightforward, but the Mix experience has more subtleties. Whereas an HTTP query is tied to a particular database by the URL, a Mix query can access multiple databases, as described in the [kinds of databases](https://github.com/remixlabs/docs-public/wiki/mix-stdlib-db#kinds-of-databases) section of the `db` wiki page. Mix execution takes place in the context of a particular "app", which corresponds to the database the executable was loaded from, and that saves and queries default to using. `db.query(null, query_string)` queries this database (also called the "main db", `db.mainDB` and `null` are both aliases for it). You can also access other apps' databases (with permission), local or global in-memory database, or remote databases over HTTP: see the `db` wiki page for details.

### Sources

When constructing a Mix query, the basic pattern is `source |> query_element |> query_element |> output_fn`. A "source" is a function that returns a `db.query` value, a query element maps a query to another query, and finally an output function causes the final query to be evaluated.

Sources are:

 - `db.head(dbConfig)`: an empty query returning all (current) records. `db.head()` is equivalent to `db.head(null)`, i.e., the main DB
 - `db.all(dbConfig)`: same as `db.head` but also includes old versions
 - `db.query(dbConfig, queryStr)`: start with an arbitrary string query; `""` is an empty query matching everything, so `db.query(null, "")` is equivalent to `db.head()`

There are many kinds of query elements, which can be divided by whether or not they can be processed by the database engine. Elements that can't be handled at the database layer are executed in Mix. Whether certain expressions can be processed by the database layer may not be known until runtime, in which case both versions can be provided.

The most direct way to express query elements is by passing an AST element to `db.process`:

```
db.head() |> db.process(query.eq("entity", "person")) |> db.first
```

Multiple elements can be added this way:

```
db.head() |> db.process(query.eq("entity", "person")) |> db.process(query.eq("first_name", "Vijay")) |> db.process(query.object([query.assignMember("first", query.objectMember(null, "first_name"))])) |> db.first
```

Arbitrary Mix post-processing can be added:

```
db.head() |> db.process(query.eq("entity", "person")) |> db.postprocess(stream.map(r -> {first_name: string.lowercase(r.first_name)})) |> db.first
```

Note that once a post-processing step has been added, only post-processing elements are allowed, so that ordering can be maintained.

### Processors

Typically, processors consist of filters and projections, but can also include any other code. Remember, that we can only accelerate certain processors by generating a fast db query. If a processing pipeline contains parts that cannot be accelerated, the acceleration stops at the first pipeline element that is unsupported (and the rest of the pipeline is executed by evaluating it for every record). There are also partially supported elements - in this case, only some aspects can be used for acceleration, but because some postprocessing is needed, no further pipeline elements can be sped up.

For example,
```
db.head() |> db.filter(.name == "John") |> db.sort(.age) |> db.map(.dateOfBirth)
````
can pass the `.name == "John"` filter to the database to quickly get all the records matching it. The rest of the pipeline cannot be executed by the AMP db, and instead the data is loaded into the Mix session, and the sorting and projection is done in Mix.

Another example:
```
db.head() |> db.filter(.name == "John" && .age > 18) |> db.filter(.group == "mixers")
```
Here, the `age` filter is unsupported but the filtering of `name` can actually be accelerated. Because the first filter contains partially unsupported conditions, the second filter is not accelerated, although this type of filtering is generally supported.

### Accelerated processors

What we can currently accelerate for AMP databases:
 - filters using `==` on strings, booleans, and `null`, using the form `.field == <literal>`
 - filters combined with AND (`&&`) and OR (`||`), and in some cases NOT (`not`)
 - filters using LIKE (`string.like` or `string.rlike`) when the pattern is a literal string not starting with a wildcard (e.g. `select(string.like(.field, "prefix%"))`). The filter is only partially accelerated when there is a second wildcard

The filters can only use the fields on the first level of nesting (when there are inner records).

There is no support for projections yet.

### Dynamic acceleration

The decision whether an expression can be accelerated is made at runtime. Although the compiler scans the source code for expressions that could be rewritten to fast db queries, it doesn't decide yet whether to actually do so. In other words, the compiler always generates code for both cases - a generator for the db query, and some fallback code if the query wouldn't be right. First at runtime, AMP figures out what to do.

This method has one big advantage: you can write functions that return queries. For example:

```
def queryNameIs = ((name, q) -> q |> db.filter(.name == name))
```

Now, you can include this function in your query processor, like

```
head |> queryNameIs("John")
```

and this is accelerated in the same way as if you put the `db.filter` expression there directly.

### Debugging acceleration

`amp` outputs some debug lines when started with flags 8 (i.e. `bin/amp --flags=8`).

## The query language of the AMP database

The syntax has some similarity to Mix, but is not a subset. It is a `|`-delimited pipeline (i.e. we use `|` instead of `|>`), and without source, e.g.
```
query(null, "name == John | hobbies contains \"Cooking\" | { name, age }")
```

Filters and projections (in `{...}`) can come in any order, but it is recommended to filter first and project later. As for Mix queries, there is a record-by-record style of execution, and the db engine falls back to it when there is no fast path.

See https://github.com/remixlabs/docs-internal/wiki/Queries for an overview.

### Filters

 - Comparisons of the form `field == literal`, which run at full speed for strings, booleans, and `null`. Note that the syntax parses quoted strings on the left-hand side as field names like unquoted strings (i.e. `"name" == John` is like `name == John`), and unquoted strings on the right-hand side are recognized as strings.
 - Comparisons with `!=` also work, as well as the usual inequalities (`<`, `<=`, `>`, `>=`). Other than `==` and `!=`, comparisons are not indexed -- queries with *only* these comparisons will be quite slow.
 - logic with `&&` (or `and`), `||` (or `or`), `!` (or `not`) is also supported
 - Prefix search: `field like "prefix"`
 - List member search: `field contains literal`
 - Search member list: `field in [match1, match2, ...]`
 - Field is present with any value (including `null`): `field exists`
 - Restrict the history: `after "<hash>"`

Note that there are a couple of keywords (including `true`, `false`, `null`, and the operators above), and quotes need to be used when the field name or string literal conflicts with one of the keywords.

### Projections

 - Simple projections like `{ name }`, but you can also precede the field name with a dot: `{ .name }`. Quoted names are allowed, too, but quoted strings must use the `."a name"` dot syntax.
 - Projections can rename fields: `{ newName : name }`
 - Deep projections: like `{ gname: .group.name }` (the group field value can either be a map or a ref)
 - Copy all fields: `{ * }`
 - All fields, recursively expanding all refs: `{ ** }`
 - Remove a field from the copy with `-`: `{ *, -age }`
 - Create a sub record: `{ name, group: { name: gname }}`
 - Follow a reference explicitly with `+`: `{name, gname: (+group).name}` (works like a regular deep projection, in the case where the group field is a plain string ID, not a ref. A ref looks like `"{ref}123"`; if you had `{"group": "123"}` you could use the plus form.)
 - Recursively expand a specific field: `{ ++nodes }` (Expands the `nodes` field if it is a ref or list of refs, then recursively does the same on the child records. All other fields are treated like `{*}`.)

Parentheses are allowed in both filters and projections.

### Special functions

A few special functions are defined:

- `group("<field>")` groups and orders query results by the field given.
- `count()` reduces the results to a single record holding a count. If it follows a grouping action, each group is counted separately, and the result records include the field(s) grouped on. Eg:

```
> out cell q = db.query(null, "entity == person | group(\"role\") | group(\"title\") | count()")
q = [{"role": "peon", "title": "Underling", count: 25}, {"role": "supervisor", "title": "CEO", "count": 1}, {"role": "supervisor", "title": "Manager", "count": 5}]
```

## Connection objects

The first parameter of the `query` function is the connection object. This should be `null` for selecting the default database `main`. Other values include:
 - `{"type": "rmx", "db": "dbname"}`: queries the db `dbname`

Example:
```
query({"type":"rmx", "db":"my-inmem-db"}, "name == \"John\"")
```