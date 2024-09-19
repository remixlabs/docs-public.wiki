# Syntax Overview

Contents:
 - [Directives](#directives)
 - [Meta data](#meta-data)
 - [Modules](#modules)
 - [Spreadsheet](#spreadsheet)
 - [Definitions](#definitions)
 - [Statements](#statements)

    - [If Then Else](#if-then-else)

 - [Actions](#actions)
 - [Expressions](#expressions)
 - [Patterns](#patterns)
 - [Types](#types)
 - [Cases](#cases)
 - [Other Idioms](#other-idioms)

## Directives

There are a couple of compiler directives like `#line` or `_pragma_` that affect the way the compilation is done. A full list is [here](directives).

### Standard and strict typing mode

Mix is a typed language, but with a various degree of strictness. By default it is non-strict:
 - the compiler inserts runtime type assertions to fix up typing problems
 - the compiler tends to make types larger than specified if this allows it to continue (e.g. `if (flag) 1 else [1]` is permitted)
 - the compiler often falls back to the quite broad type `data` when no other type would be possible
 - compound literals like arrays or maps are assumed to be of type `data` unless overridden
 - however, this doesn't mean that everything is allowed - there are also non-data types (e.g. functions, streams) and it is not allowed to mix them with data

In strict mode (since PR#892):
 - the compiler never inserts runtime type assertions automatically
 - the compiler never inserts conversions automatically
 - types are kept as small as possible
 - `data` still exists but must be explicitly hinted by the programmer
 - compound literals get the type of the corresponding compound type (e.g. tuple literals have tuple types)

You can select strict mode with
```
_pragma_ {strictTyping:true}
```
at the beginning of a module.

## Meta data

Modules, functions and cells can be annotated with meta data. The key word `_meta_` is followed by a constant JSON expression - which is by convention always an object:
```
module M _meta_ { ... }        // module with meta data
def f : t _meta_ { ... }       // function signature with meta data
cell c : t _meta_ { ... }      // cell signature with meta data
```

### Deprecation

The form is:
```
_meta_ { deprecated:true, alternatives: [ "alt1", "alt2", ... ] }
```

### Renaming

The form is:
```
_meta_ { renamed:true, alternative: "newname" }
```

### Module type

The form is (applies only to modules):
```
_meta_ { modType:"..." }
```
The following module types are supported:
 - `screen`
 - `agent`
 - `component`

If the builder adds a `modType` annotation, there is often more data about the interface of the module.

## Modules

Also see: [Modules](modules)

Define a module M without parameters:
```
module M
  ...
module end
```
The end marker, `module end` can be omitted when the module is stored in a file, but is required in the REPL.

Define a module M with parameters:
```
module M(p1:string, p2:number->data)
  ...
module end
```

Inside the module, you can define cells (`cell` keyword), defs (`def` keyword), and types (`type` keyword).

You can also import other modules:
```
module M
  import P
  ...
module end
```
Now, the defs and cells of `P` can be referenced via dot notation: `P.name`. (Since PR#483 there is also the notation `self.name` for referencing something that is defined in the current module, which is sometimes useful for disambiguation. And PR#800 introduces the notation `global.name` for referencing something in the global scope, e.g. `global.some`.)

Note that `P.name` returns the value if `name` is a def but a link if `name` is a cell. (Since PR#1331.)

At import time, it is possible to specify parameters:
```
module M
  import P(x, { headline: "This is M" })
  ...
module end
```
If parameters are not given as required, the imported module is considered as a function that takes the missing parameters and that returns the module.

You can also declare modules (globally, or inside other modules):
```
declare P(x:number, r:data)
```
This just expresses the expectation about the types of parameters. If finally `P` has different parameters, the compiler will report the mismatch and signal an error.

## Spreadsheet

See also: [Cells](cells)

### Defining cells

Define a variable cell that can be assigned:
```
var cell c1 = <expr>
```
Define a propagating cell that is updated and printed when the dependencies change:
```
cell c2 = <expr>
```
Both types of cells can be marked `private` meaning that you can only access it from within the module, and that the cells never print anything:
```
private var cell c3 = <expr>
private cell c4 = <expr>
```
Only private cells can be optimized by the spreadsheet optimizer.

Cells can be declared before use (also see [Declararing cells ahead of definition](cells#declaring-cells-ahead-of-definition)):
```
var cell c1 : data
cell c2 : number
private var cell c3 : string
private cell c4 : number -> string
```
Declaration and definition can be merged, e.g.
```
cell c2 : number = 5
```
If a cell is set to a function, there is also the syntax where the function parameters are given on the left-hand side of the equation:
```
cell c4(n) = "the value is: " + n          // instead of: cell c4 = (n -> "the value is: " + n)
```
The function can also be given as statements:
```
cell c4(n) {
  return "the value is: " + n
}
```

### Live cells

FIXME: this section is out of date!

Live cells can currently be used for queries that are automatically repeated when the query gives new or changed results (live queries).

```
live cell x = db.head() |> ...
```

Live cells must start with `db.head`, `db.all`, or `db.query`.

### Defining aliases

The syntax is:
```
alias x = y                    // alias of another cell y of the same module
alias x = lnk                  // alias the cell referenced by the link lnk
alias x = M(p).y               // alias of the cell y inside M. y must not be private!
```

Since #1235 aliases are always considered private, even when the aliased cell is not. For this reason, aliases can only follow a private declaration, e.g.
```
private cell x : number
alias x = y
```

Also see the whole page [Links](links).

### Links and aliases

Create a module `S` that accepts a variable cell as parameter, and outputs a view:
```
module S(l:link(string)<var>)
  alias x : string = l             // dereference the link
  ...
  cell view : data = ...
  ...
module end
module T
  var cell store = ""
  import S(store)
  alias S_view = S.view
  ...
module end
```

### Initializers (since PR 598)

A module can have an initializer section, and this is very useful for assigning values to `var cell`s:

```
module M
  var cell x1 = 0
  var cell x2 = 0
  ...
  initializer {
    let p = f(...);
    x1 = p.first;
    x2 = p.second
  }
```

The initializer must be the last thing that is defined in the module. Although it has access to all cells, not every cell may be defined at this point. The `var cell`s are always defined when the initializer runs.

A common use case of initializers is to call `viewstack.schedule` to run an action in the near future after the module has been initialized.

### Observers (since PR 732)

You can run an action when a cell is evaluated:
```
var cell p = 10
var cell q = 0
cell x = p+1
on x do { q = p }
```
This will run the assignment `q=p` after evaluating `x` for the first time and after any following evaluation (including when the value of `x` doesn't change). There is some logic that will prevent repeated evaluations for the same AMP request (automatic debouncing). Note that the precise time when the assignment is executed is not defined (like for `viewstack.schedule`) - it is just "soon".

You can also observe several cells: `on (x,y,z) do { ... }`. This runs the action when any of the mentioned cells is evaluated.

You can also make the execution of the action dependent on a condition: `on ... when <condition> do {...}`. Some examples:
 - `on x when x >= 20 do { ... }`: run the action whenever `x >= 20` is true after an evaluation of `x`
 - `on x when x'? do { ... }`: run the action after an evaluation of `x` but exclude the initial evaluation
 - `on (x,y) when x==y do { ... }`: run the action after an evaluation of `x` or `y` when both cells have the same value (note that all cells mentioned in the `when` condition must be observed)

Note that the `when` condition is run before debouncing. For example, in the last example `on (x,y) when x==y` it is possible that `x` and `y` get new values at different points in time (say, `x` gets the new value as a direct response, and `y` because of a following action). The `when` condition is checked after each update. This is different from `on (x,y) do { if (x==y) { ... } }` where the debouncer will cause that the check is only done after the first update of either `x` or `y`.

You can also use the following special triggers in the `when` condition (and nowhere else in the syntax):
 - `cellUpdated(x)`: this is true when `x` has been **updated** since the action was started the last time. The expression is also true before the action has been run at least once.
 - `cellChanged(x)`: the is true when `x` has been **changed** since the action was started the last time. The expression is also true before the action has been run at least once.

Examples:
 - `on (x,y) when cellUpdated(x) && cellUpdated(y) do { ... }`: run the action when updates to both cells `x` and `y` have been done, potentially in different propagation runs.
 - `on (x,y) when cellChanged(x) && cellChanged(y) do { ... }`: run the action when changed to both cells `x` and `y` have been done, potentially in different propagation runs.
 - `on (x,y) when cellChanged(x) && cellChanged(y) do { if (x'? && y'?) { ... } }`: same, but excludes the initial execution. Note that it is here crucial to run some checks after debouncing - otherwise the action would be run too often (in particular, after identical assignments `x=x; y=y`).

Regarding the question whether to put a check into the `when` condition or into an `if` also see this thread: https://github.com/remixlabs/protoquery/pull/732#issuecomment-615312822

Since PR1597, you can also use
```
on () do { ... }
```
to run some action once per module instance. This is very similar to `initializer { ... }` but is executed somewhat later, and the code in curly brackets has access to the chain of actions (e.g. `setNextActions` is available).

Note that `on` triggers only fire once per user interaction. This makes it impossible to program loops that propagate via `on`. However, there is a workaround: scheduled actions are considered to be a new user interaction. An example can be found in the description about `viewstack.schedule`: https://github.com/remixlabs/protoquery/wiki/stdlib-viewstack#schedule-actions

### Special notations

In expressions on the right-hand side of `cell` definitions these notations can occur:
 - the previous contents of cell `x` can be obtained with `x'` (see: [Get the previous value of a cell](cells#get-the-previous-value-of-a-cell))
 - `contents(lnk)` accesses the contents of the link `lnk` without creating a dependency on the referenced cell
 - `link(x)` creates a link to the cell `x` (see: [Creating link values](links#creating-link-values))
 - `cellName(x)` (since PR 599) returns the internal unique name of the cell. For a cell defined on the top level of a screen, the name follows the pattern `screen.name`. For a cell that is pulled in from another module there is an additional prefix (i.e. `prefix.screen.name`) that makes the name unique in the view. See [reflect.spreadsheet](stdlib-reflect#reflectspreadsheet) for how to retrieve further cell properties via the name.
 - `cellVersion(x)` is the (increasing) version number (see [Age and version](cells#age-and-version))
 - `cellAge(x)` is the age of the cell (see [Age and version](cells#age-and-version))
 - `cellSelect(x1, x2, ...)` returns the value of the input cells `x1`, `x2`, etc. that was updated last. Also see [cellSelect](cells#cellSelect)
 - `isCellAlive(x)` (since PR 1072) returns true when the cell behind link `x` exists and is operational. This is useful inside action bodies for testing whether the surrounding spreadsheet has already been torn down, e.g. because this is inside a circuitarray, and the array already created fresh cells replacing the old ones. The lifetime of actions is not limited by the lifetime of the surrounding spreadsheet, and hence it can occur that the action lives longer and is executed when the cells no longer exist.

On the right-hand side of a cell:
 - `thisCell` (since PR 599) is the cell currently being defined. E.g. to get the string name of a cell: `cell x = let name = cellName(thisCell); "my name is " + name`
 - `onRefresh` (since PR 607), e.g. `cell x = let _ = onRefresh; <expr>`, causes that this cell is recomputed when the function `viewstack.refresh` is called
 - `onView`, e.g. `cell x = let _ = onView; <expr>` requires that this cell is recomputed when the view is shown again (e.g. after popping back from a sub screen)

Anywhere:
 - `newConstCell(expr)` creates a new cell with the contents `expr` and returns a link to this cell. The cell has no upstream dependencies.
 - `newVarCell(expr)` create a new `var` cell with initial contents `expr` and returns a link to this cell.

Predefined cells:
 - `never` is a cell that is never updated and always returns `null`

## Definitions

In its basic form, a definition gives a value a name:
```
def x = <expr>
```
Definitions can be placed in modules, and can be entered in the REPL at global level. For binding a name in local contexts (e.g. inside a function), there is also the `let` binding (see below). Definitions can have any values, including functions.

Unlike local bindings (e.g. function parameters, `let` variables, etc.) definitions normally do not shadow older definitions with the same name, but instantly replace the older definition.

A definition is often preceded by a declaration that specifies the signature, e.g.
```
def x : <type>
def x = <expr>
```
There is also a merged version
```
def x : <type> = <expr>
```
but this version doesn't check that the type of the expression is as general as the type requires.

### Functional definitions

Often, a definition has a functional value. There are several ways to write that:
```
def f = (x -> <expr>)                   // only one param
def f = ((x1,x2) -> <expr>)             // two params
def f(x) = <expr>                       // only one param
def f(x1,x2) = <expr>                   // two params
```
Sometimes, a function has only a dummy parameter (NB. we do not support functions with empty parameter list - the closest to that is a function with one ignored parameter, as described in the following). You can write that as follows:
```
def f = (_ -> <expr>)
def f() = <expr>
```

If you prefer imperative programming, a function can also be defined with statements:
```
def f(x1,x2) {
  <statements>
}
```

If you want to declare the types of the parameters, there are plenty of possibilities:
```
def f : number -> string = (x -> "" + x)
def f = ((x:number) -> "" + x)
def f(x:number) = "" + x
```
You can also give a signature:
```
def f : number -> string
def f(x) = "" + x
```
A signature does not only assure the types, but also the generality of the typing in case that there are variables.

Since PR#1885 it is also possible to declare argument types and result type of
a function together with the function definition:
```
def f (x:number, msg: string) : string = msg + x
```

### Recursive definitions

Normally, you cannot recursively call the function you define. However, if there is a declaration prior to the definition, such calls are possible:
```
def fib : number -> number
def fib(n) = if (n <= 2) 1 else fib(n-1) + fib(n-2)
```

If you have several functions that call each other, the declarations must come before the first definition:
```
def countData : data -> number
def countArray : data -> number
def countObject : data -> number
def countData(d) =
  if (datacase(d) == "array")
    countArray(d)
  else if (datacase(d) == "object")
    countObject(d)
  else 1
def countArray(d) =
  array.reduce((x,acc) -> countData(x) + acc, 0, d)
def countObject(d) =
  map.reduce((x,acc) -> countData(x) + acc, 0, d)
```

### Foreign function definitions

A foreign function is implemented in the host environment of the Mix VM (e.g., in Amp, groovebox JS, or Rust mixrun) but can be applied like a native Mix function. It is declared using the following notation:

```
foreign def f: <type> = <name>
```

`<type>` is the function type and `<name>` is a string that identifies the foreign function in the host environment. For example:

```
foreign def get : option(string) -> string -> result(string, binary) = "$resource_get"
```

A number of foreign functions are declared in the Mix standard library (like the example above), and implemented in all host environments. If the implementation of a foreign function defined in an application is unavailable, the host environment may fail during initialization for that application.

Mix functions can be declared as fallbacks for a foreign definition in host environments where the foreign function is unavailable, using the following syntax:

```
foreign def f: <type> = <name>
  ( <id> -> <expr>
  | ... )
  ...
```

where `<id>` is a literal case from `stdlib.hostEnvironment` and `<expr>` must be of the same type as the foreign definition. For example:

```
def f_fallback (x: number) = x + 1

foreign def f : number -> number = "f"
  ( builderEnvironment -> f_fallback
  | widgetEnvironment -> (x -> x - 1) )
```

The first fallback whose condition matches the host environment is executed. The foreign function in the host environment is called when all conditions are false.

The following host environments can be used:

```
case builderEnvironment // Amp/builder REPL
case serverEnvironment  // Amp/not builder REPL
case webEnvironment     // client VM/groovebox JS
case widgetEnvironment  // Rust/mixswift
```

### Defining something for getting side effects (PR#483)

Occasionally, it is useful to run an effectful function while the module is being defined. You can use the notation

```
def _ = <expr>
```

for running the expression and dropping the result. For example,

```
def _ = reflect.enableTrace()
```

allows it to set the tracing flag of the spreadsheet before the first cell is defined.

## Statements

### Where statements can occur

First, the definition a `def` or `cell` can start in statement mode. This is indicated by putting the body into curly braces, e.g.
```
def d1(p) {
  ...
}
```
There is no `=`.

Second, in any expression you can put statements by wrapping them with a `do` block:
```
array.iter(x -> do {
  ...
}, a) 
```

### `let` and `var` bindings

```
let x1 = <expr>; ...
var x2 = <expr>; ...
```

A `let` binding is immutable whereas a `var` binding is assignable. (Note that `let` and `var` are also permitted in expressions.)

> There are more subtle differences between `let` and `var`. In particular, `let`-bound variables are type-checked in a more powerful way (type variables are generalized), and for this reason it is advised to use `let` wherever possible.

There can also be a type hint:
```
let x1 : <type> = <expr>; ...
var x2 : <type> = <expr>; ...
```
e.g. `let x : data = "hello"` would upcast the string to the bigger type `data`.

For `let` there is also a special variant for defining local functions:
```
let f(p1,p2) = <expr>; ...
```
(instead of `let f = ((p1,p2) -> <expr>); ...` which is also possible). (At the moment you cannot put type hints into this variant.)

### `let alias` (since PR 599)

This construction works also in statements (see [Let alias](.#let-alias-since-pr-599)).

### Sequences

Several statements can be executed in order by separating them with `;`:
```
x = 45; y = 78
```

### Returning

You can return from a `do` block or, if missing, from a function by using `return`:
```
return                // without value = return null
return <expr>         // return this value
```

If there is no `return`, the result of a `do` block or function is null.

### If Then Else

Conditional statements:
```
if (<condition-expr>) {
  <then-statements>
} else {
  <else-statements>
}
```
(Note that there is a second form of `if` that can occur inside expressions.)

The `else` branch is optional. The curly braces around `<then-statements>` are required. For testing multiple conditions in sequence, use:
```
if (<condition-expr>) {
  <then-statements>
} else if (<condition-expr>) {
  <then-statements>
} else {
  <else-statements>
}
```

Here are some examples
```
def x = if (check()) "yes" else "no"
def f(x) {if (check(x)) { return "yes"; } else { return "no"; } }
def x = if (check()) (
    let a = "yes";
    a
  ) else "no"
```

### Switch

Switches:

```
switch (<expr>) {
  case self.red: s = "red"
  case self.green: s = "green"
}
```

Also see the section about pattern matching below.


### While

```
while (<condition-expr>) {
  <statements>
}
```

### For (increment a variable)

```
for (var i = <expr>; <condition>; <incrementer>) {
  <statements>
}
```
e.g. `for (var i = 0; i < 10; i = i + 1) { debug("value: " + i) }`

Since PR-1300, the variable can also be introduced with `let`. In this case, it is not allowed to assign it in the loop body:
```
for (let i = 0; i < 10; i = i + 1) { debug("value: " + i) }          // GOOD
for (let i = 0; i < 10; i = i + 1) { debug("value: " + i); i=10 }    // BAD: i=10 is an error
for (var i = 0; i < 10; i = i + 1) { debug("value: " + i); i=10 }    // GOOD (only 1 iteration)
```

### For (iterate a stream)

```
for (var x in <stream-expr>) {
  <statements>
}
```
Since PR-1300: `let` is also permitted (and the variable is then immutable in the loop body):
```
for (let x in <stream-expr>) {
  <statements>
}
```

Common applications:
 - iterate over array indices: `for (let k in array.indexRange(a)) { ... }`
 - iterate over array values: `for (let k in array.valueRange(a)) { ... }`
 - iterate over map keys: `for (let k in map.indexRange(m)) { ... }`
 - iterate over map values: `for (let k in map.valueRange(m)) { ... }`
 - iterate over result of db query: `for (let k in db.head() |> ... |> db.toStream) { ... }`

### Assignments

```
varname = <expr>
```

The variable can be:
 - a local `var` binding, or
 - a `var` cell, or
 - a link to a `var` cell

There are also structured assignments:
```
v[k] = <expr>             // update array v by replacing index k
v[#2 of 4] = <expr>       // update index 2 of a 4-tuple (since PR#892)
v[#label] = <expr>        // update labeled position of a labeled tuple (since PR#892)
v.(k) = <expr>            // update map v by replacing key k
v.name = <expr>           // update map v by replacing key "name"
```
There can also be several levels:
```
v.style.width = 45
```
Note that values are immutable. A structured assignment doesn't mutate the value, but rather creates a modified copy and assigns this to the variable.

## Actions

Action closures occur in expressions, but contain statements:
```
action () { <statements> }          // no variable
action (v) { <statements> }
```
(The notation `action { <statements> }` is also permitted when there is no variable.)

Full example:
```
var cell text = ""
cell myDom =
  { "_rmx_type": "dom_text",
    "ontap": action(s) { text = s }
  }
```

Inside actions, you have access to the application state and can in particular mutate it. For example, it is only allowed there to write to the database. The application state exists in an automatically created variable with name `appstate` (or just `_`) and type `appstate`. (Up to PR#543, only `_` was recognized as name.) For example, you can write to the db:
```
def myAction = action { db.write(appstate, null, {entity:"person", name:"Vijay"}) }
```
It is permitted to pass the `appstate` to other functions and use it there. For example:
```
def setText : appstate -> string -> null
def setText(appstate, s) { text = s }
// TRAP: Do not use "_" instead of "appstate"!

cell myDom =
  { "_rmx_type": "dom_text",
    "ontap": action(s) { setText(appstate, s) }
  }
```
`setText` is allowed to mutate `text` because there is a variable in the environment with type `appstate`.

## Expressions

### Where expressions can occur

You can give the value of a def or cell by an expression. This is indicated by a `=`, as in
```
def p(arg) = <expr>
cell q = <expr>
```
Also, expressions occur where required by the syntax (e.g. the `if` condition is always an expression).

### `let` and `var` bindings

The syntax is the same as in statement context, e.g.

```
let x1 = <expr>; ...
var x2 = <expr>; ...
let x3 : <type> = <expr>; ...         // with type hint
var x4 : <type> = <expr>; ...
let f1 = ((p1,p2) -> <expr>); ...     // local function
let f1(p1,p2) = <expr>; ...           // function, too
```

A `let` binding is immutable whereas a `var` binding is assignable. Note, however, that you can only write assignments in statement context and not directly in expressions. This can e.g. be achieved by wrapping the assignments with a `do` block, e.g.
```
var r = 10;
do {
  ...
  r = 20;
  ...
  return true
}
```
Placing the `var` before the statement block makes it simpler to pass several results back.

### Order of evaluation

Expressions are evaluated left-to-right, and top-to-bottom, and regarding function calls the parameters are computed before the function body is evaluated (eager evaluation).

An expression bound by `let` or `var` is always computed before the scope where the variable is valid, e.g. for
```
let x = <expr1>; <expr2>
```
the order is `<expr1>`, then `<expr2>`.

If you evaluate something only for side effects, you can use `let _ = <expr>; ...`, e.g.
```
cell myCell = let _ = debug("x="+x+" y="+y); x+y
```
Note that there is no `;` operator for sequencing.

### `let alias` (since PR 599)

There is a special notation for aliasing a cell in local scopes:
```
let alias x1 = c1;              // c1 must be a cell
<expr>
```
After this, the cell `c1` is also accessible under the second name `x1` inside the following expression. The difference to a simple `let x1 = c1` is that the former also permits access to cell properties like cell version whereas the latter makes only a copy of the current value of the cell. Examples:

 - `cellVersion(x1)`: get the version number of `c1`
 - `cellName(x1)`: get the string name of cell `c1`
 - `x1'`: get the previous value of cell `c1`

### `if`

It is possible to put `if` tests into expressions using the syntax
```
if (<expr>) <expr> else <expr>
```
i.e. without the curly braces that are needed in statement context. The `else` branch is mandatory because an expression always needs to have a result.

(NB. Up to PR#886 we had to use the syntax `if <expr> then <expr> else <expr>` in expressions. This old form of "if" is still supported but generates a compiler warning.)

For example:
```
def max(x,y) = if (x > y) x else y
```

### `do` and `return`

The `do` block allows it to put statements into an expression. The value of a `do` block is the value passed back via `return` (or `null` if missing):
```
let x = do {
  var s=0;
  for (var k in array.valueRange(y)) { s = s + k };
  return s   // sets x to s
}
```

### Undefined

The value `undefined` is special:
 - some accesses like `m.field` may return `undefined`
 - any function may return `undefined`
 - `undefined` bubbles up through many operators
 - you cannot put `undefined` into structured values like arrays and maps
 - test for definedness: `x?`
 - equality that also covering definedness: `x === y` (returns true if both values are defined and equal, or if both values are undefined, and returns false otherwise)

See: [Undefined](undefined)

### Constructing and deconstructing values

Literals:
```
null         // null
10           // integer number
10.5         // FP number
1E3          // FP number with exponent
true         // bools
false
""           // strings
"1,2,3"
"\""
"\u1234"
"""no interpretation of \ and " here"""
```

Tuples and arrays: These constructions share the same representation. If the number of elements is fixed, we call the value an n-tuple, and when it is variable, we call it an array. In strict typing mode, tuples and arrays are distinct.
```
[]                          // empty array (NB. there is no empty tuple)
[1,2,3]                     // 3-tuple
[1,2,3]:array               // array with three elements
[1,2,3][#0 of 3]            // access index 0 of the 3-tuple (since PR#892)
[1,2,3]:array[0]            // access index 0 of the array
let k=0; [1,2,3]:array[k]   // array indices can be computed (whereas tuple indices cannot)
```
Accessing indices outside the valid range results in a runtime error. More about arrays: [Standard library - array](stdlib-array).

Since PR#892 there are also labeled tuples, but these require a type definition like `type person = [#name: string, #age: number]`:
```
[#name: "Tom", #age: 28]:person                // labeled 2-tuple
[#age: 28, #name: "Tom"]:person                // swapping elements is allowed (but not forgetting them or adding new ones)
[#name: "Tom", #age: 28]:person[#name]         // access the name
let name = "Tom"; let age = 28; [#name, #age]  // also possible
```

Maps:
```
{}                               // empty map
{a:1, b:2}                       // map with two elements
{a:1, b:2}.a                     // 1
{"a b c": 1}                     // quoted key
let x = "a b c"; { (x): 1 }      // same
{a:1, b:2}."1"                   // 1
let k = "1"; {a:1, b:2}.(k)      // 1
let a = 1; {a, b:2}              // instead of {a:a,b:2}
```
Note that you cannot use `m[k]` for accessing maps. Accessing keys outside the valid range will return `undefined`.  More about maps: [Standard library - map](stdlib-map).

Streams:
```
[1,2,3][]             // turn array into stream
[1,2,3][0..1]         // same, but only from indices 0 to 1 (incl.)
```
More about streams: [Standard library - stream](stdlib-stream).

Functional updates of arrays `a` and maps `m`:
```
a with [2] = "foo"               // sets index 2 to "foo"
m with .num = 66                 // sets key "num" to 66
m with ."num" = 66               // same
let k = "num"; m with .(k) = 66  // same
m with .idx[2] = true            // deep access possible
m with .x = "a" with .y = "b"    // chaining
```

Note that before PR#959 the syntax required the `update` keyword, e.g. `update(a with [2] = "foo")`. This keyword is now deprecated.

### Lambda functions

The syntax is
```
(x -> <expr>)                // one arg
((x1,x2) -> <expr>)          // two args
```

Since PR#483 it is possible to have a pattern with multiple alternatives, which is often used together with cases:

```
case red
case green
case blue

def toString =
  (self.red -> "red"
  |self.green -> "green"
  |self.blue -> "blue"
  )
```

### Function calls

When `f` is a variable bound to a function (via `def`, `cell`, `let`, `var` or as parameter of another function):
```
f(x)              // classical syntax
x |> f            // reverse application
```
For several args:
```
f(x1,x2)
x2 |> f(x1)       // mixed
```
Since PR-1295 there is more syntactic freedom for functions, e.g.:
```
r.f(x)            // call a function that is in a record element
(y -> ...)(x)     // call a lambda immediately
```

The language supports automatic currying. When there are fewer parameters than required in a definition, the value of the application is the functional remainder:
```
def f(x1,x2) = x1 + x2
def g = f(10)      // same as: def g(x2) = f(10,x2)
```

### Operators

Also see: [Stdlib](stdlib)

Dealing with definedness:
```
x?             true when x is defined, else false
a[k]?          true when array a has index k, else false
m.(k)?         true when map m has key k, else false
```
Also see the [`noDefault`](stdlib#nodefault) and [`withDefault`](stdlib#withdefault) functions.

Logic:
```
x && y
x || y
not x
```

Arithmetic:
```
x + y          addition (also for string+number, string+string, array+array, map+map)
x - y          subtraction
x * y          multiplication
x / y          division (float)
x % y          remainder (float)
floor(x)
ceil(x)
```

Comparisons:
```
x == y         equality for defined values, undefined for undefined values
x === y        equality, also comparing definedness
x != y         negation of ==
x !== y        negation of ===  
x < y
x <= y
x > y
x >= y
```
The comparisons `==`, `!=`, `<`, `<=`, `>`, and `>=` return `undefined` when one of the operands is undefined, and compare the values when both operands are defined. `==` and `!=` work for all manifest data types. `<`, `<=`, `>`, and `>=` work for null, bool, number, string, and arrays.

The comparisons `===` and `!==` treat `undefined` as normal value, i.e. `undefined` is equal to itself and unequal to any other value.

Case-insensitive comparisons (for strings only, since PR1821):
```
x ==:ci y
x !=:ci y
x <:ci y
x <=:ci y
x >:ci y
x >=:ci y
```

Other:
```
x ++ y         append streams x and y
x |> f         same as f(x)
```

### JSON constants with escaping (since PR 1121)

As JSON is also valid Mix source code, you can directly set constants to JSON values, e.g.
```
def c0 = { "name": "Gerd", "age": 50 }
```

We also use a variant of JSON where certain values are written with an escaping syntax. This allows us to also serialize values that are normally not expressible in JSON. There is a special notation for writing such "JSON with escapings":
```
def c1 = _escJSON_ { _rmx_type: "{tag}case:ok", _rmx_value: "hello" }
```
(which is equivalent to `def c1 = ok("hello")`).

## Patterns

(Largely since PR#702, improved by #814, and #892.)

Patterns allow it to select cases and to destructure values. For example,
```
let [x,y] = pair
```
checks that `pair` is a 2-tuple, and binds the first element to `x` and the second to `y`. If `pair` isn't a 2-tuple, a runtime error occurs. Note that in strict typing mode it is impossible to run into that because the type checker ensures that the type is correct. In the default non-strict mode, however, such runtime errors can happen.

Patterns are not only allowed after `let` but also in lambda functions:
```
def numberWord =
  ( 0 -> "zero"
  | 1 -> "one"
  | 2 -> "two"
  | _ -> "some number"
  )
```
As you can see, there can now be several patterns that are separated by `|`.

A third way of using patterns is with `switch`:
```
def numberWord(n) {
  switch(n) {
    case 0: return "zero"
    case 1: return "one"
    case 2: return "two"
    case _: return "some number"
  )
}
```

A mattern matching needs to be exhaustive to the degree that is checkable by the compiler. This means that all possible cases need to be covered (which you can enforce by adding a case for `_`, the default catch-all case). In the non-strict typing mode the compiler does not have all information for doing these checks, and because of this it is possible that you nevertheless run into runtime errors when no case matches.

### Matching constants

You can match against constants:
 - `undefined`
 - `null`
 - `true` and `false`
 - numbers
 - strings

### Matching tuples and arrays

Tuples and arrays share the same representation, only that tuples are assumed to be fixed length, and arrays variable length but with a common element type. In pattern matchings, the same notation is used for both, e.g.
```
def f(x,y) =
  [x,y] |> ( [true, 0] -> "case 1" | [true, _] -> "case 2" | [false,_] -> "case 3")
def g(a) =
  a |> ( [] -> "empty" | [x] -> x | _ -> "many" )
```
and it depends only on the context whether the type is assumed to be array or tuple. The rule of thumb: if the input value is known as an array, the pattern is assumed to have array type, and if it is a tuple or unknown, the pattern is assumed to have tuple type. (NB. This is quite important for the exhaustiveness check because the possible cases for tuples can be completely enumerated whereas an array match always needs a default case.)

At the moment, labeled tuples are not supported in matchings.

For arrays, we also support modifiers: `~multiple` and `~optional`:
```
def insideParens =
  ( [ "(", ~multiple x, ")" ] -> x   // x is also an array
  | _ -> fail("not matched")
  )

def parseRecord =
  ( [ surname, ~optional middlename, ~optional prename ] ->
        // middlename and prename are undefined if missing
        [ surname, option.create(middlename), option.create(prename) ]
  | _ ->
        fail("not matched")
  )
```

### Matching records and maps

At the moment, records and maps are considered `data` and do not have their own types. However, it is already possible to match against record patterns:
```
def f =
  ( { _rmx_type: "dom_group", children: children } -> children
  | _ -> []
  )
```

### Matching cases

Case matches are also possible. Because the notations of cases is indistinguishable from variables and functions, you need to prefix the case name with the module where the case is defined, or with `self` if the case is defined in the current module:
```
case transparent
case rgb([number,number,number])
type color = transparent | rgb

def colorName =
  ( self.transparent -> "#00000000"
  | self.color([r,g,b]) -> "#ff" + number.toHex(r) + number.toHex(g) + number.toHex(b)
  )
```

### Matching data cases

You can also match against types that are manifest data:
```
def typeName =
  ( type(string) -> "string"
  | type(number) -> "number"
  | type(bool) -> "bool"
  | _ -> "other"
  )
```

### Capturing values

The notation `x @ <pattern>` binds the value at the position of the pattern to the variable `x`, e.g.
```
def toString =
  ( s @ type(string) -> s
  | n @ type(number) -> "" + n
  | false -> "false"
  | true -> "true"
  | a @ type(array) -> "array with " + array.length(a) + " elements"
  | _ -> "other"
  )
```

### Comparisons, AND, OR

You can include comparisons that can be connected with `&&` and `||` to form more complex conditions:
```
def assess =
  ( n < 5 -> "less than five"
  | n == 5 -> "exactly five"     // could also use: n @ 5 -> "exactly five"
  | _ -> "larger than five"
  )

def inRange =
  ( n >= 3 && n < 7 -> "in range"
  | _ -> "out of range"
  )
```

### Match against a computed value

```
def limit = 10

def inLimit =
  ( x < limit -> "below limit: " + x
  | _ -> "beyond limit"
  )
```

Note that computed value are **only** allowed on the right-hand side of a comparison, and that these values must be simple variables that are **computed outside the pattern**.

### Guards

You can add boolean expressions to the arms of the pattern so that the arm is only selected when the guard is true:
```
def length =
  ( [] -> "empty"
  | a @ type(array) when array.length(a) > 10 -> "many"
  | a @ type(array) -> "some"
  )
```

## Types

Simple:
```
null               // only value "null"
bool
number
string
word               // = number or string
data               // serializable values
```

Functions:
```
number -> string         // function expecting number and returning string
number -> bool -> string // function expecting number and bool, ret. string
```

Streams:
```
stream(string)             // stream of strings
string*                    // DEPRECATED notation for stream(string)
```

Containers:
```
[bool, number]                 // tuple of bool and number (since PR#892)
array(number)                  // array of numbers (since PR#892)
[#name: string, #age: number]  // tuple with labeled elements (since PR#892)
{x:number, y:string}           // record
map(word)                      // map of words
```

See [Type system](type-system) for a more in-depth description, and some type constructions that are only rarely used.

## Cases

Also see [Case types](case-types).

A "case" allows it to name a data case. Without parameter, cases are just constants:

```
case red
case green
case blue
case black

def my_color = red

def is_my_color : data -> bool
def is_my_color(c) = c == red
```

It is possible to form union types of cases, like in:
```
type color = red | green | blue | black

def is_my_color : color -> bool
def is_my_color(c) = c == red
```

It is possible that cases carry parameters, e.g.
```
case euro(number)
case dollar(number)
type currency = euro | dollar

def my_wallet : currency = euro(10.5)
```

In order to get the parameter back, you can either use the inverse constructor, which is formed by appending `^` to the case name, or use pattern matching:

```
def n = dollar^(dollar(10))   // returns plain 10

def print_my_wallet() =
  my_wallet |>
    ( self.euro(value) -> debug("euro " + value)
    | self.dollar(value) -> debug("dollar " + value)
    )
```
Note that it is advisable to use the `self.` prefix in such patterns for disambiguation (so the compiler knows that you want to match against an existing `euro` case and do not want to define a new `euro` function). For referencing predefined cases in the global scope there is also the `global.prefix` (since PR#800), e.g.
```
x |> (global.some(v) -> ... | null -> ...)
```

## Other idioms

### Short projections

Certain functions, in particular the `filter` and `map` functions from the stdlib, support a short-hand notation for projections:

```
array.map(.field)              // same as: array.map(r -> r.field)
map.map({ .a, b:10 })          // same as: map.map(r -> {a: r.a, b: 10})
```
