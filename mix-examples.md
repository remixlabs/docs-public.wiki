# Language examples and discussion

## `all` and `head`

In the following examples, the source `all` is used, which returns all non-user-deleted objects in all versions. Instead, you can also use `head`, only returning the latest version of any non-user-deleted objects. (Note, however, that `head` is only available when the query engine is directly connected with the FigDB.)

## Simple filtering and projections

This projects the given field

```
db.all() |> db.map(r -> r.field)
```

This filters and then projects:

```
db.all() |> db.filter(r -> r.number > 100) |> db.map(r -> r.field)
``` 

Note that names with non-alphanumeric characters need to be put into double quotes, e.g. `r.":figly/id"`.

Also note that there is now an abbreviated syntax ("short projections"):

```
db.all() |> db.map(.field)
db.all() |> db.filter(.number > 100) |> db.map(.field)
```

## Appending to the stream

e.g. add the string "end" at the very end:

```
db.all() |> db.filter(r -> r.number > 100) |> db.map(r -> r.field) |> db.toStream ++ "end"
``` 

Construct a result from two streams that are concatenated:

```
let s1 = db.all() |> db.filter(r -> r.number > 100) |> db.toStream ;
let s2 = db.all() |> db.filter(r -> r.name == "Vijay") |> db.toStream ;
s1 ++ s2
```

## Construct new values

```
db.all() |> db.map(r -> { foo: r.field1, bar: r.number+1 })
```

The `+` operator is also defined for objects:

```
db.all() |> db.map(r -> r + { foo: r.field1, bar: r.number+1 })
```

With short projections this also works (the field `id` is just copied over from the input):

```
db.all() |> db.map({ .id, foo: .field1, bar: .number+1 })
```


## Counting the length of a stream:

```
db.all() |> db.length
```

## Accessing the history of objects

**At the moment this is not supported!**

The `history` function takes a record as argument, and returns the record plus any previous version of it. The record must come from the figDB (i.e. constructed records do not work here). Example:

```
db.head() |> db.filter(r -> r.":figly/id" == "0OMt9RvaoZGl-YDt562vtnQMaPw=") |> history
```

## Functions with one and with more than one argument

Syntax:
 - `(x -> expr)` is an anonymous function with one argument
 - `((x,y) -> expr)` has two args
 - `((x,y,z) -> expr)` has three args
 - etc.
 - note that there is no such thing like a function without argument

You can directly pass such anonymous functions as arguments to other functions, like

```
db.filter(x -> x > 2, s)
```

but also give the function a name and call it, like

```
let succ = (x -> x+1);
succ(4)
```

Use commas for separating the arguments when you have several (e.g. `f(1,2)`).

## Currying

As we are basing the language directly on the lambda calculus, there is - strictly speaking - also no such thing like a function with more than one argument, as we assume

```
((x,y) -> expr) := (x -> (y -> expr))
```

(similarly for three and more args). Two args are simulated by a function that returns a function, where each of the function "consumes" one arg. On the application side,

```
f(x,y) := let f1 = f(x); f1(y)
```

(where `f1` is a new variable).

This allows us:
 - We can call a function with fewer arguments than occurring in the definition - we get then the "rest function" back
 - We can call a function with more arguments than occurring in the definition - in this case the definition needs to return a further function "eating" the extra args

An example of the first phenomenon is:

```
db.all() |> db.filter(x -> x > 5)
```

Remember that `select` actually has *two* args, namely the filter function and the input element. In this example, `select` is only called with the filter function. The result of that is a rest function that still expects the input element before it starts running:

```
let rest = db.filter(x -> x > 5);            -- rest : data -> data*
db.all() |> rest
```

Let's also have a quick look at the second phenomenon:

```
let succ = (z -> z+1);
let pred = (z -> z-1);
let g = ((x,y) -> if (x > y) succ else pred);
g(1,2,3)                                   -- yields: pred(3) = 2 because not(1 > 2)
```

Here, `g` is defined for two args but called with three args. Depending on the first two args it returns either `succ` or `pred` which are again functions. This function is automatically called when we apply `g` to three args.

## Automatic conversions

The type checker assumes that any type `T` is a subtype of `T*`, the corresponding stream. In other words, any value can also be considered as a stream of exactly one element. At runtime, we need a conversion that wraps the value into a one-element stream. The type checker inserts this conversion at the right places.

Example: `1 ++ 2`. Here we call the stream concatenation function `++` with two non-streams (1 and 2). After adding the conversions, the expression looks like `wrap(1) ++ wrap(2)` (where `wrap` is the function that does the wrapping). Note that this rewritten expression is not visible to the user.

This mechanism is also available to callbacks, e.g.

```
all |> (x -> x.field)
```

Note that the `|>` operator actually expects a function that returns a stream, as if we called it as

```
all |> (x -> wrap(x.field))
```

The underlying mechanics is somewhat more complicated - actually the conversion looks more like

```
let w = ((f,x) -> wrap(f(x)));
all |> w(x -> x.field)
```

Limitations: we do not support this conversion for streams of streams (because this creates an ambiguity). Also, the type checker walks in a certain order through the expression, and where such conversions are inserted depends on this order, even whether this will succeed. Example for this:

```
let f = (x -> let z = map(y->y+1, x); z ++ (x+1));
f(1)
```

results in a type error because `x` is here first used as arg to `map` and hence `x` must be a stream, and hence it is not possible to compute `x+1` (as addition is not defined for streams). However, the expression

```
let f = (x -> let z = x+1; map(y->y+1, x) ++ z);
f(1)
```

happens to type-check successfully because here `x+1` is discovered first, and the type checker concludes that `x` must be `data`. The call of `map` is found next, and here `x` can be converted to a stream.

Note that this only happens with constructed examples. Also note that the type-checking algorithm can be fixed, but at the price of very poor runtime (O(n!) instead of O(n) when we try all permutations of the order in which type checking is done).

## Complex examples

```
db.all() |> db.filter(x -> x.name >= "M") |> db.toStream |> stream.reduce((x,acc) -> acc+x.number, 0) |> stream.map(x -> x/2) ++ "end"
```


## Streams are consumed when read

We can only read data from a stream by consuming the data. This means that the data is taken away from the stream. For example:

```
let s = db.all() |> db.map(x -> x.name);
let n1 = s |> db.length;
let n2 = s |> db.length;
n2
```

This query always returns 0, because the second `db.length` takes the data from an empty stream. In order to avoid that you can buffer up the stream by putting the data into an array:

```
let s = db.all() |> db.map(x -> x.name);
let buf = db.toArray(s);
let n1 = buf[] |> stream.length;
let n2 = buf[] |> stream.length;
n2
```

Remember that `buf[]` is the stream that takes the data from the array `buf`.

## Global definitions

This feature is not available for normal queries but only in the REPL and when reading code from files!

The syntax is as follows:

```
def <name> : <type>
def <name> = <expr>
```

The type declaration is optional, but enables recursion and forward references. For example:

```
def fib : data -> data
def fib = (n -> if (n<=2) 1 else fib(n-1)+fib(n-2))
```

The idea is to put these definitions into files and to read them in when needed. Also, in the REPL you can extend the definition corpus step by step.

Global definitions are different from `let` bindings in these ways:
 - The scoping is different. When a global name is declared with a type, a new scope for this name is created.
 - Definitions can be overwritten. A second definition (i.e. the form with `=`) replaces any previous definition in the same scope, which means that any reference to the name in the same scope sees now the new definition. This also applies to uses of the name in the past. E.g. after the sequence `def x : data   def y = (arg -> x)   def x = 1    def x = 2` a call of `y` would return `2`.
 - Once a scope is created, the global name can be used in recursions, and it can also be forward-referenced.
 - It is a runtime error when code is executed and the global is declared but not yet defined.

If you omit the type declaration, and there hasn't been a type declaration given yet, the type is inferred from the definition.

Automatic conversions are applied when the type of the definition does not exactly match the type of the declaration, e.g.

```
def make_stream : T -> T*
def make_stream = (x -> x)
```

Because the requested type demands a stream as output, the definition is wrapped by a converter that creates the stream. (Remember that single elements are automatically converted to streams of single elements.)