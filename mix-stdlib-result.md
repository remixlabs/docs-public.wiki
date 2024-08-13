# Standard library - `result`

The stdlib functions on `result` are modeled on the Elm [`Result` package](https://package.elm-lang.org/packages/elm/core/latest/Result).

```
module result
  def withDefault : T -> result(Err, T) -> T
  def get : result(Err, T) -> T               // since PR#769
  def safeGet : result(Err, T) -> T           // since PR#769
  def exists : result(Err, T) -> bool         // since PR#769
  def map : (T -> U) -> result(Err, T) -> result(Err, U)
  def map2 : (T -> U -> V) -> result(Err, T) -> result(Err, U) -> result(Err, V)
  def andThen : (T -> result(Err, U)) -> result(Err, T) -> result(Err, U)
  def orElse : (Err -> result(U, T)) -> result(Err, T) -> result(U, T)     // since PR 1497
  def toOption : result(Err, T) -> option(T)
  def mapError : (Err -> U) -> result(Err, T) -> result(U, T)
  def toArray : result(Err, data) -> data // result(Err, T) -> array(T)
  def toStream : result(Err, T) -> T*
module end
```

## `dataResult`

There is also the module `dataResult` which is identical to `result` except that it is limited to `result(Err, data)`.

## Basics

The `result(Err, T)` type is defined in global scope, and has the following two cases:
 - `error(msg)` when `msg` is a member of `Err`
 - `ok(x)` when `x` is a member of `T`

Example:
 - `error("oh no")` has type `result(string, T)`
 - `ok(42)` has type `result(Err, number)`

You can use `error` and `ok` directly without having to import `result`.

Because `error` and `ok` are defined in global scope, you can also use the notations `global.error` and `global.ok`, resp., to reference them (since PR#800).

## Getting the value of a result

You can use this switch:
```
  res |>
    ( error(msg) -> ...
    | ok(val) -> ...
    )
```

There are also inverse functions of `error` and `ok`, `error^` and `ok^`. They expect the appropriate case, so you better combine it with a type assertion:
```
  x |> type(ok) |> ok^
```

## Functions

 - `result.withDefault(d,res)`: return the inner value of `res` if it is an `ok`, and otherwise `d`
 - `get(res)`: return the inner value of `res` if it is `ok`, and otherwise fail with the error
 - `safeGet(res)`: return the inner value of `res` if it is `ok`, and otherwise return `undefined`
 - `exists(res)`: whether `res == ok`
 - `result.map(f,res)`: map the inner value of `res` using `f` if `ok`, leaving an `error` alone
 - `result.map2(f,res1,res2)`: if both results `res1` and `res2` have an `ok` value, the function `f` maps these. Otherwise the result is the first error.
 - `result.andThen(f,res)`: if `res` has an `ok` value, it is mapped with `f`. Otherwise leave the error. Note that the difference between `map` and `andThen` is the signature of `f`: this version takes a function that returns a `result`.
 - `result.orElse(f,res)`: if `res` has an `ok` value, it is returned. Otherwise, the `error` value is mapped with `f`.
 - `result.toOption(res)`: converts `ok(x)` to `some(x)` and `error(msg)` to `null`
 - `result.mapError(f, res)`: `map` but for the error value
 - `result.toArray(res)`: returns an array with one element if `res` has an `ok` value, and the empty array otherwise
 - `result.toStream(res)`: similar but for a stream