# Statements versus Expressions

Mix is a hybrid language and unifies both functional and imperative programming in a single syntax. However, both aspects are clearly separated and backed by specific notations, and the strictness of this may be a bit surprising.

## Expressions

Expressions are composed of operator applications (like `x+y`), function applications (like `f(x)` or `x |> f`), function abstractions (like `(x -> expr)`), and a few additional constructions:
 - `if`/`else` (note that `else`is mandatory inside expressions - and also note that in expresions `if` is written without curly braces)
 - `let`
 - `var`
 - `with` notation

You can define functions and cells as expressions like:
```
def f1(x,y) = 2*x + 3*y
def f2 = ((x,y) -> 2*x + 3*y)
cell c1 = if (c2 > 0) 10 else c3 + 5
cell d1 = let x = "foo"; { bar: x }
```

**The essence of an expression is that it has a result.**

An expression is **not** necessarily **total**, because evaluating an expression may lead to runtime errors, which will cause the current coroutine to be killed. You can force a runtime error in an expression with `fail("message")`. Note that runtime errors cannot be caught without the help of the coroutine machinery.

The result of an expression can also be `undefined` - which is a very special value (e.g. it interacts specially with comparisons and logic, and often bubbles up, and cannot be put into containers).

We aim at ensuring that expressions **do not have effects**, but note that at the moments there are some loop-holes in the language that still allow it. An "effect" is here mainly meant in the sense of a mutation of a variable or `var cell` (there are other definitions of "effect" in the literature).

An expression has a fixed evaluation order. For example, we only evaluate the "then" part of an `if` when the condition is true. For example, a `let` variable is set before the expression is evaluated using it. This is important for evading runtime errors.

There are a couple of constructions that are **not allowed**:
 - `return`: you cannot jump out of an expression. The result of an expression is always the last computed value.
 - `for` and `while`: if you want to program loops, you have to use functional programming tools (like recursion or reductions)
 - `if` lacking `else`: because an expression must have a result, the `else` branch must exist
 - `if` with curly braces: the curlies are seen as an indication for programming with statements (see below), and this is opposed to programing with expressions
 - `switch` is not directly possible, but there is an alternate notation using functions with pattern matching, e.g. `x |> (pat1 -> expr1 | pat2 -> expr2 | ...)`
 - assignment: this would be an effect, and expressions should not have effects

## Statements

Code can alternatively also be written with statements. In Mix, statements are always grouped together with **curly braces**, and the statements of the group are separated with **semicolons**, e.g.
```
{
  var x = 0;
  x = x + 1;
  return x;
}
```
The statements can themselves be:
 - `let`
 - `var`
 - assignment
 - `return`
 - `if` with curly braces (and `else` is optional)
 - `while` and `for` loops
 - `switch`
 - expressions (and the result of the expression is dropped)

**The essence of a statement is that it has an effect.**

It is a different composition principle. Expressions are composed from simpler expressions by taking the result of the latter and combining them to the final result. In contrast, statements are executed in sequence and mutate variables during that - later statements pick up effects made by earlier statements.

You can write functions and cells with statements, e.g. 
```
def f1(x,y) { return 2*x + 3*y }
def f2(x,y) { var acc = 2*x; acc = acc + 3*y; return acc }
cell c1 { if (c2 > 0) { return 10 }; return c3 + 5 }
```
Because a function or cell needs a result, the statement delivers the result by using `return` (which also jumps directly out of the function). If you miss using `return` the function will implicitly return `null` and not the last expression - which is meaningful for an effect-only function (see below) and in this case the result type of the function is `null`.

In Mix, the curly braces are syntactic indicators for statements, e.g.
```
// With statements:
def minimum(x,y) {    // curly brace = statements follow
  var z = x;
  if (y < z) {        // "if" as statement uses curlies too
    z = y;
  };
  return z;
}

// Same with expressions
def minimum(x,y) =         // no curly = no statement but expression
  if (x < y) x else y      // "if" in expression has no curlies
```

Keep in mind that inside statements there may also be expressions, which can be a bit confusing. In particular:
 - On the right-hand side of `let` and `var` there is an expression (because we need a result)
 - After `return` there is an expression
 - After the arrow `->` there is an expression

For example:
```
def minimum(x,y) {
  let z = if (x < y) x else y;
  return z
}
```

You can see `let` as a syntactic way to use expressions inside of statements.

And it is possible to do the opposite as well:

## `do` blocks

Sometimes it is useful to write only a portion of a function with statements, but not the whole function. In other words, it is useful to have a block of statements inside an expression. This is a `do` block:
```
def min_of_array(a) = 
  array.reduce((x, acc) -> do {
    var z = x;
    if (acc < z) { z = acc };
    return z;
  }, a)
```
(Of course, you could write the inner function also with an expression...)

The `do` block wraps a sequence of statements, and the result of the block is delivered via `return`. So in this example, `return z` does not return from the function, but from the `do` block.

A better example: we want to concatenate the elements of an array to a string, separated by commas:
```
def join(a) {
  var s = "";
  array.iter(x -> do {
    if (s != "") { s = s + ", " };
    s = s + x;
  }, a);
  return s
}
```
Note that `do` is here necessary because after the arrow `->` the syntax expects an expression.

Another example: a local function written with statements:
```
def something(...) {
  let f(...) = do {
  };
  ...
}
```
(Local functions can be defined with `let` but we do not support (yet?) `let f(...) { ... }` as this is too ambiguous - but maybe we figure this out some day...)

## How to mutate cells: actions

The effectful functions above all mutate local variables only. Is there a way to also mutate cells?

Any such mutation must be rooted in an action. In an action the mutation is immediately possible:

```
var cell x = 0

cell a = action {
  x = 10;
}
```
Syntactically, the `action` is written with curly braces, as it contains statements.

Now imagine that we want to use helper functions in the action. Is this possible? If you try this like
```
// Warning: the following will not work:
def set_x() { x = 10 }
cell set_x() { x = 10 }
```
you run into an error telling you that cells are either inaccessible (in the `def` case) or not mutable.

The trick is to pass the virtual parameter `appstate` to the function:
```
// hurray!
def set_x(appstate:appstate) { x = 10 }
```
The `appstate` is available inside actions, so you can call the helper function from there:
```
cell a = action {
  set_x(appstate)
}
```
**A function that takes `appstate` as parameter is allowed to access and mutate cells.**
