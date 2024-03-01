# Undefined

Certain expressions can now return `undefined` (which is distinct from `null`). This page explains when this happens and why.

Before starting, let's try to avoid a misunderstanding. `undefined` is not meant to be actively used by the casual Mix developer, and also not by the builder for modelling data. If another outstanding value is needed that is distinct from the other ones, there is still `null`, which is simple to use and doesn't have any special semantics. In the builder, the value `undefined` corresponds to a non-existing binding and the value `null` to the programmatic situation of a missing value (e.g. the user hasn't yet entered anything).

The only point of discussing `undefined` is that we want to handle some edge cases.

## A soft error

Some expressions return `undefined` when something unusual happened that could be an error in some situations and is harmless in others. The most common reason why you get `undefined` is a missing field in an object, e.g.
```
{ field1: "hello" }.field2
```
is undefined.

In older versions of Mix we used to return `null` instead of `undefined`. However, this turned out to be problematic, because `null` is a real value that could also be stored inside the object, and it was not directly possible to distinguish between the cases. Also, we could not ensure that `null` behaves as needed inside queries. For example, look at the query condition:
```
record.name != "John" && record.city == "New York"
```
If the fields `name` or `city` are missing in the record, this information is not only needed by the directly following operation (i.e. `!=` or `==`) but in some situations also by operations that are farther away, i.e. here `&&` or the driver code running the query. The special value `undefined` bubbles up: if the field access returns undefined, the comparisons are also undefined, and - depending on the second argument - also the result of the conjunction `&&`.

## When the soft error turns into a hard error

While `undefined` bubbles up there needs to be a limit where the soft error is no longer soft, but a real runtime error is indicated that stops the running app. As we don't want that `undefined` persists, the simple rule is: it is not allowed to store `undefined` into any data structure, and when it is nevertheless tried, the app throws the runtime error. As data structures count:
 - arrays
 - objects
 - cells
 - local mutable variables (`var`)
 - anything in the database

Note that you can programmatically catch `undefined` earlier. If `x` is a value, the expression `x?` is true when `x` is defined. Hence
```
if (not x?)
  fail("got undefined")
else
  ()
```
is a check for undefinedness. There is also a shorter version of this:
```
noDefault(x)
```
The function `noDefault` just returns `x` with the single exception that `undefined` is turned into a runtime error. (This function is called `noDefault` because there is also `withDefault`, see below.)

## How undefinedness bubbles up

Many operations now return `undefined` when the input (or one of the inputs) is undefined. In particular:
 - arithmetic (`+`, `-`, `*`, `/`, `%`, `floor`, `ceil`)
 - comparisons (`==`, `!=`, `<`, `<=`, `>=`, `>`)
 - negation (`not` - but not and/or, see below)
 - object field access
 - some functions for data structures like `array.length` or `map.keys`

For example, `x == y` is undefined when either of the values `x` or `y` is undefined.

**Trap:** This means that you cannot test for undefinedness with `==`. Use `x?` instead of a comparison with undefined, or `x === undefined`.

For example, if either `width` or `height` are missing, the expression
```
r.width * r.height * 4.5 + 9.8
```
is automatically also undefined. This allows it to move checks for definedness to positions where it is most convenient to test for this.

Another consequence of the bubbling is that deep field accesses are simpler to handle. For example:
```
person.team.company.name
```
If now any of the `team`, `company` or `name` fields are missing in this chain, the whole expression is undefined.

Both parameters and return values of user-defined functions can be undefined. Because of this, `undefined` can also bubble into and out of such functions. For example:
```
def maximum =
  ((x,y) -> if (x > y) x else y)
```
Now, let's look at the call `maximum(r.width, r.height)`. If any of the fields does not exist, the parameter of `maximum` becomes undefined, and the result of the `if` condition is also undefined. In this case, the Mix interpreter indicates a runtime error.

Note that this version of `maximum` could be considered as somewhat strange. The point here is that `undefined` enters functions, and the above definition of `maximum` is apparently not a really good one that handles this case well (it errors needlessly). A better one would be:
```
def maximum =
  ((x,y) -> if (x? && y?) (if (x > y) x else y) else undefined)
```

## Undefined in logic

The definition of `&&` and `||` does not simply bubble undefined up. The main reason is that we want that
```
false && p
```
is always false no matter what `p` is, and symmetrically
```
true || p
```
is always true independently of `p`. For programming this is important because this allows us to do "shortcut evaluation": when `p1 && p2` is computed and `p1` is already false, we do not evaluate `p2` at all (e.g. important for `k < array.length(x) && x[k] == 5`). A simple bubble rule as for the other operations would not give us this property.

The resulting truth tables are exactly the Kleene/Priest logic:
```
x && y:                                          x || y:
         y: false     true      undefined                 y: false     true      undefined
x:                                               x:
false       false     false     false            false       false     true      undefined
true        false     true      undefined        true        true      true      true
undefined   false     undefined undefined        undefined   undefined true      undefined
```
(E.g. `undefined && true` results in `undefined`, but `undefined && false` yields `false`.)

## Undefined in filters

When filtering, we are only interested in rows where the condition absolutely holds. When the filter condition is undefined, the row is not included in the result set. So, for example
```
array.filter(row -> row.city != "New York")
```
would not include rows without `city` field - although you could argue that the inequality holds.

 - Note that you can still set `city` to `null` when you need a value that is distinct from all other values, and for `null` the usual rules apply, i.e. `null != "New York"` is true. For data modeling, `null` is much simpler to use and is not burdened with the special semantics we are talking about here.
 - Another view on the topic is that such comparisons should only be considered meaningful if the field really exists. This is not so apparent for `==` and `!=` (where you can always say something), but more obvious for the other comparisons like `<`. For example: `row.year < 1980`. Do we want to select the row when `year` is missing from it?
    * let's try to avoid `undefined` as a bubbling third logical value and say that in this case of a missing field the value is the smallest. Hence, `row.year < 1980` is true because non-existence is smaller than 1980. Of course, that's arbitrary, but maybe ok for defining a rare edge case? Could be, but it is completely impractical in the db engine, where we would have to add rows to the result set only because they do not have a field and some edge semantics requires it.
    * let's try to be cleverer and say that any comparison with a missing field is false. Now, `row.year < 1980` would not select the rows where the year is missing (and `row.year > 1980` would also behave well in this respect). However, without a third logical value the negation `not(row.year < 1980)` would not be equivalent to `row.year >= 1980`. This would be very surprising.
    * All in all, the alternatives are either computationally bad or weird, and hence the 3-valued logic is the best choice we have.

How does the "definedness" stack? For a composite filter like
```
array.filter(row -> row.city != "New York" && row.age > 50)
```
what does it mean when `city` and/or `age` are not present? Because both halves of the condition must be true in order to be part of the result, both fields must be present.

What about OR, like:
```
array.filter(row -> row.city != "New York" || row.age > 50)
```
Here, it is sufficient that one of the parts is true in order to select the row. So `city` can be present with a value other than `"New York"`, or `age` can be present with a value greater than 50 (or both).

## Utilities

We have:
 - `x?` is true when `x` is defined
 - `x === y` is true when `x` and `y` are equal values without considering `undefined` as a special thing. There's also the negation `x !== y`.
 - `withDefault(dfl,x)` tests whether `x` is undefined, and returns `dfl` instead - otherwise `x` is returned
 - `noDefault(x)` tests whether `x` is undefined, and fails with a runtime error - otherwise `x` is returned

In particular, `withDefault` is very useful when storing a potentially undefined value. For example:
```
db.map(row -> { name: row.name |> withDefault(""), age: row.age |> withDefault(0) })
```
(where `|>` is the pipe operator - function application to the right).

## Other aspects

 - The db also implements three-valued logic, and the results of filtering are identical to the result we get in Mix context.
 - If an expression in a db projection evaluates to `undefined` the field is omitted from the projection.
 - The JSON serialization of `undefined` is the special string `"{undefined}"`.
 - `undefined` vs. `null`: `undefined` is a valid value of any type, but `null` is not. `null` is a `subtype` of `data`, so when you have a `data`-typed value, it could be either. But `null` cannot occur where, e.g., `string` is expected, while `undefined` can. Note, too, that `null` can be placed in arrays and maps, while `undefined` cannot. The idea is that `undefined` can only represent holes in data, and functions on holey data, while `null` is a "real value" for use in data modeling.

