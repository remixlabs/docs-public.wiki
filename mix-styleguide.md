# Style Guide

The following guide is a side product on my work on the new indentation-based grammar. If you stick to it, you can be sure that the new parser will be able to read existing code. The new parser will also have some new constructions that I'm leaving out for now, and some keywords will be optional.

## Definitions and cells

 - The starting keyword (`def`, `cell` etc.) starts on column 1
 - The content (after `=`) follows either completely on the same line, or indented in the following lines, but not partly on the first line and on the following lines

Good:

```
def x = 1                   # all on a single line
def y =                     # content on followling line, indented
  2
def incr =                  # multiline content, indented
  (x ->
     x+1
  )
in cell x = null            # same with cells
cell y =
  if (x'?) 1 else x'+1
```

Bad:

```
def f = (x ->               # BAD: content both on first line and following lines
  x+1)
def g =                     # BAD: content not indented
1+2
  cell x = 42               # BAD: definition doesn't start on column 1
```

## General indentation rules

 - everything is ok if a subexpressions starts and ends on the same line (=> you can evade indentation by putting everything on the same line)
 - indentation must be used for expressions covering multiple lines
 - indentation must "fit" into the bracket structure

Good:

```
cell y = if (x) "hello" else "world"       # all on one line, perfect!
cell x =                  # subexpressions respect indentation
  if (x)
    "hello " + world      # subexpression 1
  else
    "bye " + world        # subexpression 2
```

Bad:

```
cell x =                 # BAD: subexpression 1 starts with an LINDENT but doesn't end with RINDENT
  if (x)
    "hello " + world else
    "bye " + world
```

## How to close brackets

 - ideally the right bracket is on the same column as the left bracket
 - but we are generous: it is ok to have a "bracket trail" on a single line, closing lots of expressions
 - it is forbidden that the right bracket is more to the left than the left bracket

Good:

```
cell x =           # When spanning multiple lines, the right bracket is on the same pos than the left bracket
  [ { foo: 1 },
    { foo: 2,
      bar: "x"
    }
  ]
cell y =           # Bracket trail on the last line
  [ { foo: 1 },
    { foo: 2,
      bar: "x" } ]
```

Bad:

```
cell z =           # BAD: Closing brackets are badly indented
  [ { foo: 1 },
    { foo: 2,
      bar: "x"
  } ]              # } is more to the left than the matching {
```

## Function calls

 - either everything on the same line
 - or: function name on line 1, parenthesized arguments on line 2 with indentation
 - arguments can be spread over multiple lines, but any following argument must start on the same column as the first argument

Good:

```
f(1,2,3)      # all on one line
f             # name on line 1, args on line 2
  (1,2,3)
f(1,          # args with line breaks, aligned on the same column
  2,
  3)
f             # args with line breaks, aligned on the same column
  (1,
   2,
   3)
```

Bad:

```
longname(1,    # BAD: args are not aligned
  2,
  3)
longname(      # BAD: we dislike this because this violates the bracketing layout
  1,
  2,
  3)
```

## Long arithmetic expressions

If you have a long arithmetic formula and you want to break it at an operator like `+`, ensure that the continuation line starts with the operator symbol.

Good:

```
"hello " + "world"             # Continuation line starts with operator
  + " was my first program"
```

Bad:

```
"hello " + "world" +            # BAD: Operator on the line to be continued
  " was my first program"
```

## Commas and other separators

 - either, all the comma-separated elements are entirely on one line, or
 - every comma-separated element is on a new line, with a comma at the line end (except for the last element)

(NB. in the new grammar, the comma at the line end will be optional)

Good:

```
def list1 =       # all on one line
  [ 1, 2, 3 ]
def list2 =       # every element on a new line, commas at line end
  [ 1,
    2,
    3
  ]
```

Bad:

```
def list3 =       # BAD: several elements on a line, but multiline
  [ 1, 2,
    3 ]
def list4 =       # BAD: comma before element, not after
  [ 1
  , 2
  , 3 ]
```

## Sequences of `let`

 - Every `let` should be on a new line
 - The `let` keywords are aligned
 - The `;` is at the line end (similar to a comma)
 - The expression after `=` can be multiline, but needs to be indented then
 - The expression following the last `;` needs not to be indented (though it can be)

Good:

```
def f =                 # Two let's, aligned
  (x ->
    let a = x+2;
    let b = x*x*x;
    a+b )
def g =                 # let with indented subexpressions
  (x ->
    let a =
      x*x
        -x;
      a+a
  )
```

Bad:

```
def h =               # BAD: `;` not trailing on a line
  (x ->
    let a = x+2
    ; a*a
  )
```