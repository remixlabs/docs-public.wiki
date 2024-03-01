# Pattern matching and destructuring

(Since PR#483 and PR#518.)

## Destructuring after `let`

The `let` construction has been extended so that a single-arm pattern is support on the left-hand side (i.e. before `=`). For example, destructuring a tuple would look like

```
let [a,b,c] = <expr>
```

It is now assumed that the expression evaluates to a 3-tuple, and then the variables `a`, `b` and `c` are bound to the elements. If the expression is not a triple, this will result in a runtime error.

There are also record patterns:

```
let {key1:v1, key2:v2} = <expr>
```

It is now expected that the expression is a record with keys "key1" and "key2". The values for these keys are then bound to `v1` and `v2`, resp. There can be more keys in the record than just these two.

There is also a version where a key is optional:
```
let {key1:v1, key2?:v2} = <expr>
```

The question mark after `key2` indicates that the field can be missing in the record. In that case, `v2` is set to undefined.

Destructuring can also be used with cases. Let's assume we have
```
case color(data)
```
where the parameter is actually a triple `[red,green,blue]` of the color components (i.e. actually we have `case color([number,number,number])` but at present this is not yet supported - comes in #492). Now you can do

```
let self.color([r,g,b]) = <expr>
```
when the expression returns a color. We have to use the `self` prefix when the case is defined in the current module (or the name of the imported module when it is defined elsewhere), as this disambiguates the notation from a function definition (remember, you can use `let f(arg) = expr` to define a local function).

Destructurings can be combined, e.g.
```
let [ { _rmx_type:t1, props:props1, children:children1 },
      { _rmx_type:t2, props:props2, children:children2 } ] = <expr>
```

## Patterns in lambda functions

You can use the above patterns also before `->` in lambda functions, e.g.
```
def f = ([a,b,c] -> ...)
```

Additionally, we also support multi-armed patterns at this place. For example:
```
def f =
  ( { _rmx_type:"dom_group", props:props, children:children } -> ...
  | { _rmx_type:"dom_text", props:props, children:children } -> ...
  | other -> ...
  )
```
This pattern has three alternatives. These are checked one after the other until the first destructuring is successful, and the expression after the arrow is evaluated. In this example, we also have an alternative `other` that is a plain variable and thus does always match, because it doesn't expect any structure.

When there are several alternatives, it also makes sense to use literals for selecting the right arm. We support:
 - string literals like "dom_group"
 - numbers
 - booleans
 - `undefined`

Note that `undefined` only matches `undefined` (or a plain variable).

It is common to immediately call lambda functions when they are used for matching, e.g.
```
def colorOfName(col) =
  string.lowercase(col)
  |> ( "red" -> color([1,0,0])
     | "green" -> color([0,1,0])
     | "blue" -> color([0,0,1])
     | x -> fail("unknown color name: " + x)
     )
```

## Patterns after `switch`

In imperative code, you can also use patterns with the `switch` statement, e.g.

```
def f(dom) {
  switch (dom) {
    case { _rmx_type:"dom_group", props:props, children:children }: ...
    case { _rmx_type:"dom_text", props:props, children:children }: ...
    case other: ...
  }
}
```
Remember, this uses `case` instead of `|`, and there is a colon instead of an arrow (which is more mainstream syntax).

## Not working yet

 - You cannot use patterns after `var`. Only `let` is supported at the moment.
 - In the notation `def f(arg) = ...` the argument `arg` cannot be a pattern at the moment.
 - The translation to bytecode is primitive and just checks the alternatives in turn until one matches. In particular, we don't have support for jump tables
