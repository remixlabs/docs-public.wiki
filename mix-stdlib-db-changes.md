# Changes in the db module

**https://github.com/remixlabs/protoquery/pull/327**

Reference docs: https://github.com/remixlabs/protoquery/wiki/stdlib-db-new

## Moving many functions into the db module

Functions like `db_save` are no longer outside `db`:

 - `db_save` becomes `db.save`
 - `db_save_one` becomes `db.saveOne`
 - etc.

## Queries are no longer streams

Before, any query could also be used as a stream. In fact, `type query = data*`. That way, you could mix functions from `db` and `stream`, e.g.

```
db.head() | db.filter(...) | stream.map(...) | stream.first        // OLD
```

Also, queries were actually mutable data structures like streams - once you pull data from it, the inner state is mutated. Effectively, you could only pull the result once from the query.

This is now very different. Now the type `query` is no longer a stream. Rather, a query is just a description, and you need to execute it in order to get the result. You can now execute a query several times, e.g. to get once the number of elements, and then a range of elements. In order to execute a query, use:
 - `db.toStream`: returns the result as stream
 - `db.toArray`: returns the result as array
 - `db.first`: returns the first element of the result
 - `db.last`: returns the last element of the result
 - `db.length`: returns the number of result elements

Remember that you now have to put `db.toStream` into the pipeline before you can call stream functions:

```
db.head() | db.filter(...) | db.toStream | stream.map(...) | stream.first
```

## For rewritten queries, there is by default no fallback Mix code

The db engine can only execute certain filters. For example, the comparison `==` is supported, but `>=` is not (yet). In the old db module, the executor automatically fell back to Mix code if one of the unsupported filter elements was spotted. E.g. this worked:

```
db.head() | db.filter(.field >= "abc") | db.first               // OLD
```

If you compile this with the new compiler, this filter condition is now rejected (you get a compile-time error).

There are two workarounds. The first means absolute control:
```
db.head() | db.toStream | stream.filter(.field >= "abc") | stream.first
```
You convert to a stream just before the filter that is unsupported. The point is that **you** determine when the query is converted to a stream.

The second workaround is a little bit more automatic, but actually leads to the same way of execution:
```
db.head() | db.filterWithFallback(.field >= "abc") | db.first
```
The `filterWithFallback` function includes a check whether the db engine can execute the filter, and if not, a stream filter is used instead of the engine.

Notes:
 - the fallback function is first executed when the query is executed
 - [UPDATE: in PR#542 this problem has been fixed - ] one case is not caught: the engine doesn't support comparisons with numbers, e.g. `.year == 2018`. The compiler, however, only looks for structural mismatches, but not for missing type support. Because of this, `db.filter` accepts such a filter, but the db engine will finally reject it. (The recommended workaround is to use `db.filterWithFallback` but formulate the condition so that there is also a structural mismatch, e.g. as `.year + 0 >= 2018`.)

## Support for projections

The function `db.map` now tries to exploit the db engine for executing the projection. In particular, it is using the engine for extracting fields from the result records. This has advantages:
 - only the values of these fields need to be loaded from db land into Mix land
 - we can transparently follow dbrefs while descending into fields

This feature is fairly automatic. The projection function can - other than the field accesses - include any other Mix code (which is not handed down to the db engine). For example:

```
db.head() | db.filter(.entity == "x45") | db.map( { length: .length, intLength: floor(.length + 0.5) } )
```

Here, it is only the access `.length` that is executed by the db engine. The result is then injected into the Mix expression, which can use features not supported by the db engine, like the arithmetic expressions.

Another example is that we can descend into subfields:
```
db.head() | db.filter(.entity == "team") | db.map( { .name, country: .country.name, flag: .country.flag })
```
Here, `country` can be a dbref pointing to the country record.

**Note that such deep field accesses are only possible in projections, but not yet in filters!**

It is not allowed that a `db.map` follows a `db.filterWithFallback`, because projections need the db engine, but the latter filter function cannot ensure that the data to map is produced by the db engine. As a workaround, there is also `db.mapWithFallback`. If needed, this function emulates the deep field accesses in Mix land (slower, but at least you get results).

## Structural constraints

The functions `db.filter` and `db.map` assume that they can add stuff to the db query that is currently being built. Once the data is processed otherwise (e.g. by a fallback function, or by another postprocessor like `db.sort`), the query is fixed and cannot be extended anymore. If you try to run another `db.filter` or `db.map` you'll get a runtime error.

So basically, the structure is:
 - start with: `db.head`, `db.all`, or `db.query`
 - filter with the db engine: `db.filter`
   + can be done several times
 - project with the db engine: `db.map`
   + can only be done once
 - now everything else can follow, `db.filterWithFallback`, `db.mapWithFallback`, `db.sort`, etc. There are no further constraints on the order

## There is no auto-expansion of db refs

Before, any data coming from `db.head` was recursively expanded. This turned out as very expensive, and is now entirely off.

The functionality for auto-expansion is still there, but intentionally well hidden. You need to create an AST node for that:
```
db.head() | db.filter(...) | db.map(_ -> db.eval(db.astObject([db.astCloneMembersWithExpansion]))) | db.toStream
```
(corresponding to a projection `{ ** }` in a string query).

You cannot access the refs expanded by that in a `db.filter` because `db.map` cannot precede `db.filter`. The suggested workaround is to put the filter into a `db.filterWithFallback` after this `db.map`.

Note that auto-expansion is still expensive, so the better solution might be to just dereference the fields you want to use in the filter.

There is also a `db.deref` function that can be used to dereference a single ID (it is not recursive).

## ASTs

The ASTs you can build are essentially the ASTs that are also created by the query string parser. Because of this, there is a strict correspondence between query string syntax and ASTs.

The ASTs are created with the `db.ast<something>` functions. For example, the query string `{ foo: bar }` would correspond to the AST
```
def myAST = astObject([astAssignMember("foo",astObjectMember(null,"bar"))])
```

For maximum flexibility, it is allowed to insert ASTs into boolean subexpressions of `db.filter` and anywhere into `db.map`. The only caveat is that you have to mark where the AST is inserted. The pseudo function `db.eval` is the marker ( - semantically, we are evaluating the AST, even if this is not done immediately but first by the db engine), e.g.
```
... | db.map(r -> [r.f1, r.bar, db.eval(myAST) ]) | ...
```

This means you can start with the db rewriter and then switch to the AST representation whereever it is more useful (e.g. because it provides some features not otherwise accessible). You can also call the lower-level function `db.process` directly as part of the pipeline, if you don't like the db rewriter at all.

You can also get the AST by parsing the query string, e.g.
```
def expandAST = db.parse("{ ** }")
```
Note that `db.parse` is (for better usability) limited to just one query clause, i.e. you cannot connect several clauses with `|` to a pipeline.

## Live queries

The syntax for live queries has been simplified. It is now sufficient when the query is run as part of a `live cell`:
```
live cell q = db.head() | db.filter(.entity == "news") | db.toArray
```
It is crucial that either `db.head`, `db.all`, or `db.query` occurs directly on the right-hand side of `live cell`. This function call cannot be done indirectly, e.g. by having a `def` in between.