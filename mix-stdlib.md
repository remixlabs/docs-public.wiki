# Standard library

Remember that `data` is any of null, boolean, integer, float, string, array of data, object mapping string to data (i.e. JSON). We do not provide separate types for these JSON cases.

## Operators

### `+`

Syntax: `expr + expr`

Typing: `data + data -> data`

Cases:
 - one null: the result is null
 - two numbers: the numbers are added. If the numbers are both integers, it is tried to return the result as integer, otherwise it is fallen back to a floating-point result
 - two strings: the strings are concatenated
 - a string with a number: the number is converted to string, and then the two strings are concatenated
 - two arrays: the arrays are concatenated
 - two objects: the fields from the second object are added to the fields of the first object, overriding any existing field of the same name

### `-`, `*`, `/`, `%`

Syntax: `expr - expr` (for the other operators in the same way)

Typing: `data - data -> data` (for the other operators in the same way)

Cases:
 - one null: the result is null
 - two numbers:
   * subtraction: the numbers are subtracted. If the numbers are both integers, it is tried to return the result as integer, otherwise it is fallen back to a floating-point result
   * multiplication: same way
   * division: this is always a floating-point division
   * modulus: this is always a floating-point division remainder

### `++`

Syntax: `expr ++ expr`

Typing: `T* ++ T* -> T*`

Returns a stream that first takes the elements from the first input, and then from the second input after no more element can be retrieved from the first.

Hint: because the type-checker converts `T` to `T*` automatically, any of the inputs can also be a non-stream. For example `1 ++ 2 ++ 3` constructs a stream of the three elements `1`, `2`, and `3`. Or, `all ++ "end"` returns the elements from `all` followed by the single string `"end"`.

### `&&` and `||`

Syntax: `expr && expr` or `expr || expr`

Typing: `data && data -> data`

Definition:
 - `e1 && e2` is the same as `if (e1) e2 else false`
 - `e1 || e2` is the same as `if (e1) true else e2`

Keep in mind that `e2` is only evaluated when needed.

### `==`, `!=`

Syntax: `expr == expr`  (for the other operators in the same way).

Typing: `data == data -> data`, actually the return value is a boolean (for the other operators in the same way)

Definition:
 - two nulls are considered equal
 - two scalar values (bool, int, float, string) of the same kind are considered equal when they have the same kind and value
 - additionally, an integer and a float are considered equal when the float is an integral number equal to the integer
 - two arrays are considered equal when they have the same number of elements, and every element from the first array equals the element from the second array at the same position
 - two objects are considered equal when they have the same definition set, and for every key of this set the corresponding values from both objects are equal
 - otherwise, the values are not equal

Note that - following this definition - 1 and "1" are not equal. However, 1 and 1.0 are equal.

## `<`, `<=`, `>`, `>=`

Syntax: `expr < expr`  (for the other operators in the same way).

Typing: `data < data -> data`, actually the return value is a boolean (for the other operators in the same way)

Definition:
 - `null` is only equal to itself. `null` is smaller than a value of any other kind. 
 - if both values are of the same scalar kind (bool, int, float, string):
   * `false < true`
   * integers and floats are compared by numeric value
   * strings are compared lexicographically on bytes (in their UTF-8 representation)
 - for an integer and a floating-point number, the comparison is done by numeric value
 - if both values are arrays, the arrays are compared lexicographically
 - if both values are objects, there is an implementation-defined way of comparing them
 - in any other case, the values are considered as non-comparable (e.g. you cannot compare a string and an int)

## Functions

### `not`

Typing: `data -> data`

Boolean negation.

### `|>`

Syntax: `expr |> expr`

Typing: `S >> (S -> T) -> T`

This is actually a different notation for the function call where the argument comes first. In other words, `x |> f` is the same as `f(x)`. This is very useful for combining functions like `map` or `reduce` with pipelines, e.g.

```
db.head() |> db.map(x -> x.field) |> stream.reduce((x,acc) -> x+acc, 0)
```

### `datacase`

Typing: `data -> data`

Figures the kind of data out and returns a descriptive string:
 - "null"
 - "bool"
 - "number"
 - "string"
 - "array"
 - "object"
 - "ref"

The `datacase` function doesn't play well with the type system, and it is strongly advised to use pattern matching instead (which is on steroids in Mix): [Matching data cases](syntax#matching-data-cases)

### `withDefault`

Typing: `T -> T -> T`

`withDefault(dfl,x)` checks whether `x` defined or not. In the first case, `x` is returned. In the second case, `dfl` is returned.

### `noDefault`

Typing: `T -> T`

`noDefault(x)` assures that `x` is defined. If not, a runtime error is generated.

### `debug`

Typing: `data -> null`

`debug(msg)` prints the string `msg` to the debug console.

In order to use it anywhere in an expression, use it together with a `let`, e.g.
```
// print something, then evaluate x+y:
cell myCell = let _ = debug("here is myCell"); x+y

// print result:
cell otherCell = let r = x+y; let _ = debug("otherCell=" + r); r
```
