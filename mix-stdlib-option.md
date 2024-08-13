# Standard library - `option`

```
module option
  def create : S -> option(S)            // since PR#769
  def withDefault : S -> option(S) -> S
  def get : option(S) -> S               // since PR#769
  def safeGet : option(S) -> S           // since PR#769
  def exists : option(S) -> bool         // since PR#769
  def map : (S -> T) -> option(S) -> option(T)
  def map2 : (S -> T -> U) -> option(S) -> option(T) -> option(U)
  def andThen : (S -> option(T)) -> option(S) -> option(T)
  def toArray : option(S) -> array(S)
  def toStream : option(S) -> stream(S)
  def toMap : string -> option(S) -> map(S)    // since PR1228
module end
```

## `dataOption`

There is also the module `dataOption` which is identical to `option` except that it is limited to `option(data)`.

## Basics

The `option(T)` type is defined in global scope, and has the following two values:
 - `null`
 - `some(x)` when `x` is a member of `T`

Example:
 - `some("hello")` has type `option(string)`
 - `some(42)` has type `option(number)`

Note that `null` is a value that is element of many types (`null`, any `option(...)`, `data`).

You can use `some` and `null` directly without having to import `option`.

Because `some` is defined in global scope, you can also use the notation `global.some` to reference it (since PR#800).

## Getting the value of an option

In expressions, you can use
```
  x |>
    ( null -> ...
    | some(y) -> ...
    )
```

In statements you can use this switch:
```
  switch(x) (
    case null: ...
    case some(y): ...
  )
```

There is also the inverse function of `some`, `some^`. It expects that the input is not null, so you better combine it with a type assertion:
```
  x | type(some) | some^
```

## Functions

 - `create(x)`: returns `null` when `x` is undefined, and `some(x)` otherwise
 - `withDefault(d,opt)`: return the inner value of `opt` if it is not null, and otherwise `d`
 - `get(opt)`: return the inner value of `opt` if it is not null, and otherwise fail
 - `safeGet(opt)`: return the inner value of `opt` if it is not null, and otherwise return `undefined`
 - `exists(opt)`: whether `opt != null`
 - `map(f,opt)`: map the inner value of `opt` using `f`. The null is mapped to null
 - `map2(f,opt1,opt2)`: if both options `opt1` and `opt2` have an inner value, the function `f` maps these. Otherwise the result is null
 - `andThen(f,opt)`: if `opt` has an inner value, it is mapped with `f`. Otherwise, the result is null
 - `toArray(opt)`: returns an array with one element if `opt` has an inner value, and the empty array otherwise
 - `toStream(opt)`
 - `toMap(fieldname, opt)`: returns a map `{ (fieldname): value }` when `opt` has an inner value, and the empty map otherwise