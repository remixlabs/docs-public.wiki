# Standard library - `util`

```
module util
  def withDefault : A -> A -> A
  def noDefault : A -> A
  def isDefined : A -> bool
  def isUndefined : A -> bool
  def ifThenElse : bool -> A -> A -> A
module end
```

## Defaults

`withDefault(d, x)` returns `x` when it is defined, and `d` otherwise. (Note that `withDefault` can also be used without importing `util`.) The preferred notation is `x |> withDefault(d)`.

`noDefault(x)` returns `x` when it is defined, and throws a runtime error otherwise. (Note that `noDefault` can also be used without importing `util`.) The preferred notation is `x |> noDefault`.

## Definedness

`isDefined(x)` returns whether `x` is not the `undefined` value. Same as `x !== undefined` or `x?`.

`isUndefined(x)` returns whether `x` is the `undefined` value. Same as `x === undefined` or `not x?`.

## ternary condition

`ifThenElse(c,x,y)` returns `x` when `c` is true, and `y` when `c` is false. It is an error when `c` is undefined. This is the same as `if (c) x else y` but note that the latter is subject to shortcut evaluation, i.e. `x` and `y` are only executed when needed.