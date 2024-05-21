# Cells

## Types of cells

Here, `c` is the name of the cell:

 - variable (mutable) cell: `var cell c = <expr>`. Links to such a cell have type `link(T)<var>`.
 - normal cell: `cell c = <expr>`. Links to such a cell have type `link(T)`.
 - private cell: `private cell c = <expr>`. Links to such a cell have also type `link(T)`.

Note that cells are normally only visible for other cells, but not in defs.

## Variable cells

`var` cells are like global variables (but with propagation to other cells). You can get the value and set it. Note that the expression defining the cell is only evaluated once, at definition time.

Define: `var cell c = <expr>`

Get the value: `c`

Where is it allowed to get the value?
 - in a toplevel expression of the REPL
 - in an action closure
 - in another cell definition (with propagation)

Alternative: `contents(c)` - This is possible everywhere, even in defs. The `contents(...)` notation makes it clear that there is no automatic propagation, i.e. you get the value of the cell it currently has.

Set the value: `c = <expr>`.

Where is it allowed to set the value?
 - in a toplevel expression of the REPL
 - in an action closure
 - in a `def` with an `appstate` parameter (proving that it is called from the REPL or an action closure)
 - from the UI via a message

## Normal and private cells

Normal cells update their value when one of the cells in the defining expression changes its value.

It is not possible to set normal cells.

A normal cell prints the value to the REPL when it changes. When defined inside a module, a normal cell can be linked from the outside of the module.

A private cell does not print values, and is also not accessible at all from outside a module.

## Declaring cells ahead of definition

(Since protoquery PR 250.)

You can declare a cell before you define it, e.g.
```
cell x : data
cell x = y+z
```
Declarations and definitions can be mixed:
```
cell c1 : data
cell c2 : data
cell d = c1+c2
cell c1 = 5
cell c2 = 6
```
In this example, `d` is defined in terms of the not-yet-known cells `c1` and `c2`. As long as the definition is incomplete, `d` doesn't have a value (and requesting it will lead to a run-time error).

## The visibility concept

Cells are invisible inside defs. Why? Because this could lead to the false expectation that propagations also progress through defs. However, defs are intentionally a simpler abstraction (lower-level pure functions), and we don't want that defs and cells are arbitrarily mixed.

Exceptions to this rule:
 - Get the current value of an `in` cell anywhere: `contents(c)`
 - Get the current value of any cell when the `appstate` is in scope: `c`

Note that it is normally possible to turn defs into (normal) cells, even functions, so e.g. this does not work:

```
var cell n = 0
def nBiggerThan20 = (_ -> n >= 20)          // WRONG!!! DOES NOT COMPILE!!!
```

but this:

```
var cell n = 0
cell nBiggerThan20 = (_ -> n >= 20)          // changed "def" to "cell"
```



## The mutability concept

We don't want to allow that cells can directly update other cells, because this can lead to inconsistent situations. This is the main reason why assignments to "in" cells are restricted as outlined above.

## Get the previous value of a cell

Add a prime:

```
c'
```

Note that `c'` doesn't have a value immediately after defining the cell. In order to check whether it is defined, use `c'?`, e.g.

```
var cell incr = 1
cell counter = if (counter'?) counter'+incr else 0
```

(Change this counter by assigning to `incr`.)

## Freezing cells

(Available since PR #127.)

A frozen cell doesn't respond to any updates, and also doesn't propagate changes. Freezing a cell comes closest to removing a cell, but since we don't know exactly which cells are still referenced it would be quite risky to completely remove a cell.

```
freeze(c)
```

Calling `freeze` is allowed anywhere (but doesn't effect the current update cycle).

There is currently no way to "unfreeze" a cell.

## Age and version

(Available since PR #151.)

The spreadsheet version is a number that is increased with any assignment to any cell. In some sense, the version is the time axis of the spreadsheet. You can get the version when a cell was last updated with `cellVersion(c)`:

```
var cell x = 0
var cell y = 0
cell z = x+y
```

At this moment, `cellVersion(x)`, `cellVersion(y)` and `cellVersion(z)` are all 0 (no assignments yet). Now,

```
x = 8
```

sets `cellVersion(x)` and `cellVersion(z)` to 1, but leaves `cellVersion(y)` at 0, because `x` and `z` are updated, but `y` is not. After

```

y = 9
```

we get that `cellVersion(y)` and `cellVersion(z)` are 2, and `cellVersion(x)` remains at 1.

The `cellAge` function looks into the opposite direction. An age of 0 means that the cell was just updated. The age increases with any updates of different cells, i.e. it counts how long a cell was not updated. For example, after `y <- 9` we have that `cellAge(y)` is 0 as well as `cellAge(z)`, and `cellAge(x)` is 1.

You can access `cellVersion` and `cellAge` within the cell formula, e.g.
```
var cell x = 0
var cell y = 0
cell z = if (cellAge(x) < cellAge(y)) "x="+x else "y="+y
x = 8         // outputs "x=8"
y = 9         // outputs "y=9"
```

A special case are redefinitions of cells in the REPL. Because the value is changed, such redefinitions count as assignments and increase the version number.

You can call `cellVersion` and `cellAge` also on links to cells, and on aliases.

## cellSelect

(Since PR #207.)

This special form takes >= 1 cell parameters, and returns the value of the cell that was last modified:

```
[1] > var cell x1 = 0
x1 : data
[1] > var cell x2 = 0
x2 : data
[1] > var cell x3 = 0
x3 : data
[1] > cell y = cellSelect(x1,x2,x3)
y : data
y = 0
[1] > x1 = 7
y = 7
[1] > x2 = 9
y = 9
[1] > x3 = 10
y = 10
```

This works also for other types of cells (you can mix them), and also for aliases.

`cellSelect` bases upon `cellVersion` internally.

There are also the variants `cellSelectNotNull` and `cellSelectNotUnset`. These work like `cellSelect` only that it is ignored when any of the input cells is taking the value `null` or `unset`.

## Meta data

(Since PR #138.)

You can set constant meta data for a cell that can be retrieved at runtime. For example:
```
cell view = "hello" _meta_ { onIOS: false }
```
Here, `_meta_` is a new keyword that is followed by constant JSON. Meta data of cells can be retrieved with the `reflect.spreadsheet` function (https://github.com/remixlabs/protoquery/wiki/stdlib-reflect#reflectspreadsheet), and the `msg_introspect_spreadsheet` message.