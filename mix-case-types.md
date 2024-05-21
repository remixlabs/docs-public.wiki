# Case types (unions, variants)

(Since PR#333, modified syntax in PR#483)

## Single cases

A new case `x` is defined with
```
case x
```
and when it has a parameter with
```
case y(number)
```

Examples:
 - `case age(number)`
 - TODO: `case rgb [number, number, number]`
 - TODO: `case myrecord { name : string, address : string }`

With `case` several things are defined at once:
 - a new constructor, `x`, or `y(40)`
    * without parameter, the constructor is a simple constant value that is distinct from any other value
    * with parameter, the constructor is a function that takes the param and wraps it into a case value. Calling it twice for the same input yields the same value (e.g. `y(10)` and `y(8+2)` are equal)
 - if there is a parameter, a new deconstructor `y^` (e.g. `y^(y(40))` returns 40)
   * The notation reminds of `f^-1` for the inverse function in mathematics
 - a new pattern matcher, `x`, or `y(arg)`
 - a new type, `x`, or `y(number)`

When a case has a parameter, it is enforced that the parameter has the specified type. After defining `y(number)` it is e.g. never possible to put anything else into the case than a number.

## Private cases

If a case is declared as `private`, the constructor cannot be called from outside the module. That way the module has full control over possible representations. E.g.

```
module color
  private case rgb(data)
  type t = rgb(data)                   // "type t = rgb" is permitted as notational abbreviation

  private def clamp =
    (x -> if (x < 0) 0 else if (x > 255) 255 else x)

  def create : number -> number -> number -> t
  def create =
    ((r,g,b) -> rgb([clamp(r), clamp(g), clamp(b)]))

  def red : t -> number
  def red(col) = col |> rgb^ |> (triple -> triple[0])

  def green : t -> number
  def green(col) = col |> rgb^ |> (triple -> triple[1])

  def blue : t -> number
  def blue(col) = col |> rgb^ |> (triple -> triple[2])

  def add : t -> t -> t
  def add =
    ((col1, col2) ->
      create(red(col1)+red(col2), green(col1)+green(col2), blue(col1)+blue(col2))
    )
module end
```

It is still allowed to access the inner value of private cases. In particular, the deconstructor `color.rgb^` is callable, and you can also pattern-match from outside the module.

## Compatibility with `data`

Any parameterless case, and any case with a parameter that is a subtype of `data` is also considered as a subtype of `data`:
 - e.g. `color.rgb` would be `data`
 - e.g. `case fun(S -> T)` would not be `data` because the parameter is a function

This means that you can treat such cases as `data`:

```
cell mycol : data = color.create(12,45,198)
```

You can get the original type back with a type assertion:
```
cell realcol : color.t = mycol |> type(color.t)
```

## Unions

You can unite cases to union types:
```
case black
case white
type bw = black | white
```

It is also possible to unite types that are already unions. However, it is required that any case occurs only once:
```
type bw_or_color = bw | color.t
```

A special case is `null`. You can also unite a union with `null`:
```
type maybe_bw_or_color = bw | color.t | null
```

It is allowed that a case is used in several unions.

**You cannot form unions from any other type (number, string, functions, ...)!**

The typing rules are made so that a case can be upcasted to a union containing it, e.g.
```
def x1 : bw_or_color = black
def x2 : bw_or_color = color.create(0,0,0)
```

You can use pattern matching to figure out what is inside:
```
x |>
  ( self.black -> "it's black"
  | self.white -> "it's white"
  | color.rgb(a) -> "it's colorful"
  )
```
Note that this is just a generalized lambda function with multiple alternatives, separated by `|`. For referencing a case `x` that is defined in the current module, it is advised to reference it as `self.x` in patterns. This makes it clear that you do not want to bind a new variable `x` but match against a case `x`.

There is also a `switch` statement (in statement context only, of course):
```
def stringify(col) {
  switch (col) {
    case self.black: return "it's black"
    case self.white: return "it's white"
    case color.rgb(a): return "it's colorful"
  }
}
```

You can also use type assertions like
```
x2 |> type(color.t) |> color.rgb^
```

## Predefined cases and unions

There is already in the stdlib:
```
case some(T)
type option(T) = some(T) | null

case ok(S)
case error(T)
type result(S, T) = ok(S) | error(T)

case unset
```

There is a helper module `option` for dealing with options, and a module `result` for dealing with results.

The value `unset` is an alternative to `null` when a variable or cell needs to be initialized with a value that is distinct from any operating value.

## Caveats

 - The name of a case is both a value and a type
   * The name must be lowercase (because type names are always lowercase)
   * There must not yet be a type with the same name in the same module
 - There is `private case`, `private def` but not `private type`
   * a type is always public, only the construction of values can be protected
 - At present, types cannot be recursive, so you cannot define things like linked lists or trees so far.
   * Will be possible some day.
 - There is no check yet whether a `switch` or pattern matching covers all cases of a union