# This page is outdated

See [Syntax - Statements](syntax#statements)

# Imperative programming

(Available since PR 209.)

## Mutable variables: `var`

The `var` keyword works like `let` but flags the variable as mutable:

```
def f =
  (arg ->
    var x = arg;          // alternatively: var x = arg in
    x = x + 1;            // alternatively: x <- x + 1;
    x
  )
```

Remarks:
 - Both `var` and `let` can now be terminated with a semicolon instead of `in`
 - The assignment operator is `=`, but `<-` also works
 - There are restrictions on the function when `var` is used (see below)

NB: We support here two notations for the same thing. It is likely that we drop `in` and `<-`  at some time but this still needs discussion.

## Generalized assignment

A mutable variable can be deeply assigned, as in:

```
def f =
  (k ->
    var x = [1,2,3];
    x[k] = 5;                     // array assignment, same as: x = (x with [k] = 5);
    x
  )

def g =
  (k ->
    var x = {a:2, b:3};
    x.(k) = 5;                    // map assignment, same as: x = (x with .(k) = 5)
    x
  )

def h =
  ((k,j) ->
    var x = [ {a:2, b:3}, {c:4,d:9} ];
    x[k].(j) = 5;                 // deep assignment, same as: x = (x with [k].(j) = 5 )
    x
  )
```

Remarks:
 - this really only assigns the variable but does not mutate the array/map
 - also works for "in" cells
 - this type of assignment is rejected if tried on something that is neither a variable nor a cell

## Loops

```
def reverse =
  (a ->
    var b = a;
    var k = 0;
    let n = length(a);
    while (k < n) (            // note the round parentheses!
      b[n-1-k] = a[k];
      k = k + 1
    );
    b
  )
```

Remarks:
 - There are round parentheses around the loop body. I've tried to also support curly braces but this creates lots of reduce/reduce conflicts in the grammar, e.g. `{ .fieldname }` is an inherently ambiguous body. There are chances to catch most of the non-ambiguous cases and handle them, e.g. by printing a compiler warning that the curly braces should be replaced by round ones, but this requires more work in the compiler.
 - The compiler is picky about where semicolons are allowed - so far they are true separators, so there must be an expression after the semicolon
 - The "value" of a "while" loop is always null
 - I just picked "while" loops as an example. We can also support other forms.

Note that you can also combine mutable variables with functional iteration:

```
def reverse =
  (a ->
    var b = a;
    let n = length(a);
    fold_array((k,x,_) -> b[n-1-k] = x, null, a);
    b
  )
```

## There is some notion of statement

We do not allow assignments in places where a value is needed (here: typo, `=` instead of `==`):

```
[1] > def f = (n -> if n = 5 then 1 else 2)
.:1:18 (to 1:23): Effect error: this assignment is not allowed here because a value is needed, and the assignment doesn't return one
```

Assignments are forbidden:
 - in the `if` condition
 - as initialization value of `let` and `var`
 - inside array and map literals
 - as arguments of functions/builtins

Assignments are always allowed:
 - to the left of `;`
 - as the final expression of a function
 - inside action closures

## The other case of `if`

The `if` construction can also be used for statements, like:

```
if cond then x = 10 else (x = 12; y = false)
```

If the `else` branch is empty, a special notation highlights this:

```
if cond then x = 10 else ()
```

Actually, `()` is just another way of writing null in the scope of statements.

Remarks:
 - `()` is considered a statement (i.e. a no-op), and it is only allowed where statements (assignments) are allowed
 - we could also support that `else` can be completely omitted, but:
   * this is the famous "dangling else" problem
   * this should only be allowed for `if` as statement, not for `if` as expression, and we cannot always say in which case we are

## More natural notation to define functions

We also support now:
```
def f(x,y) = x+(y-1)
cell g(i) = data[i]
```

A local function defined with `let` cannot use this syntax, though.

## Effects cannot escape

Effects on local variables could be "exported" to the call site of functions if we did not restrict somewhat what is allowed in the presence of such variables. For instance:

```
def getset =                    // THIS DEFINITION IS NOT ACCEPTED BY THE COMPILER!
  (initval ->
     var x = initval;
     let f = (newval -> if newval!=null then x = newval else ());
     f
  )
```

Use as in:

 - Create an effectful function: `def r = getset(42)`
 - Get the current value: `r(null)`
 - Set the current value: `r(56)`

Now, we don't want this because functions such as `getset` aren't pure anymore. They can be used to emulate effectful behavior. The compiler rejects this:

 - If a function includes a mutable variable, it is not permitted that this function returns another function (in this example, `getset` includes the variable `x` and it cannot return the function `f`)

Remarks:
 - This is the simplest possible criterion to reject effectful defs. There are better criterions that also allow to return functions, but this needs a lot more work (the compiler needs to trace effects for this). I don't think it is worth to support this because in imperative programming it is not that common to return functions, and functional defs are still possible
 - There is another problem we do not handle, namely that action closures can write effectful functions like `f` into "in" cells. I think this is not a big problem, because this doesn't violate the expectation of the programmer. Action closures are effectful anyway. (On the other hand, this allows it to have a side store that is even accessible from inside the spreadsheet - so code of the really bad sort - so we might think of adding another criterion to prevent this, like that action closures lose their special privileges after defining a mutable variable.)