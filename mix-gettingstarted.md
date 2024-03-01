# Getting Started

## Get the "mix_client" binary

 - If you don't have it yet, install homebrew: See https://brew.sh/
 - `brew upgrade gnutls`
 - `brew upgrade rlwrap`
 - get the `mix_client` binary
 - Check it out: `rlwrap ./mix_client`. If it greets you "Entering REPL" everything is ok. (Stop with "#quit", CTRL-C or CTRL-D.)

## Get data from a amp server

e.g. `rlwrap ./mix_client -url https://amp.remixlabs.com/dev -app ticketapp`

## Defining spreadsheets

 - Define a variable cell with name "x": `var cell x = 5`. Here, `var cell` are keywords. The value, `5`, is normally just a constant, and the cell is then just set to this value. If it is an expression, the expression is evaluated once only at definition time, and the result is stored in the cell.
 - Define a dependent cell with name "y": `cell y = x*2`. The cell is automatically updated whenever any cell in the expression is updated (e.g. if now x is changed to 10, y automatically follows and is set to 10*2 = 20). By default, the new value for `y` is also printed (or sent to a renderer).
 - Define a private cell with name "z": `private cell z = y`. Private cells are like other dependent cells, only that the value is not printed/rendered.
 - Change the value of a variable cell with name "x": `x = 25`. If the value is an expression, it is evaluated now, and the result is written to x. Any dependent cells automatically follow.

Sample session:

```
> var cell x = 10
x : data
> cell y = x*2
y : data
y = 20
> y
20
> x = 35
y = 70
> y
70
```

## The old value

By adding a prime (') to the name of the cell, you refer to the old value before the update cycle started (i.e. before the "=" command). For example, "z" is here set to "y'":

```
> var cell x = 10
x : data
> cell y = x*2
y : data
y = 20
> x = 35
y = 70
> cell z = y'
z : data
z = 20
```

## Accessing the database

Before you can access the db you need to import the module `db`:
```
> import db
```

The special function `head()` is the stream of all records of the db. Usually it is not standing alone, but the start of a "query pipeline".

E.g. filter with the `db.filter` function like:

```
> import db
> db.head() |> db.filter(.name < "M")
{ "name": "Gerd", "id": 1, "email": "gerd@figlyinc.com" }
{ "name": "JD", "id": 3, "email": "john@figlyinc.com" }
```

E.g. project:

```
> db.head() |> db.filter(.name < "M") |> db.map(.email)
"gerd@figlyinc.com"
"john@figlyinc.com"
```

E.g. count the number of records:

```
> db.head() |> db.filter(.name < "M") |> db.length
2
```

## Creating record-like or DOM-like data

You can also create streams out of constants (or computed data), e.g.

```
> { "id": 1, "name": "Gerd", "email": "gerd@figlyinc.com" } ++ { "id":3, "name": "JD", "email": "john@figlyinc.com" }
{ "name": "Gerd", "id": 1, "email": "gerd@figlyinc.com" }
{ "name": "JD", "id": 3, "email": "john@figlyinc.com" }
```

## Creating DOM-like data from the db

Get some records and rewrite them into entries:

```
> db.head() |> db.filter(.name < "M") |> db.map({ "type": "entry", "col1": .name, "col2": .email })
{ "type": "entry", "col2": "gerd@figlyinc.com", "col1": "Gerd" }
{ "type": "entry", "col2": "john@figlyinc.com", "col1": "JD" }
```

Put all that into a surrounding listbox:

```

> { "type": "listbox", "elements": db.head() |> db.filter(.name < "M") |> db.map({ "type": "entry", "col1": .name, "col2": .email }) |> db.toArray }
{
  "type": "listbox",
  "elements": [
    { "type": "entry", "col2": "gerd@figlyinc.com", "col1": "Gerd" },
    { "type": "entry", "col2": "john@figlyinc.com", "col1": "JD" }
  ]
}
```

The `toArray` function converts a stream of elements into an array of elements (which are separate types in this language, although conceptually quite similar - a stream is an open-ended sequence of elements whereas an array has a fixed and known number of elements - as a rule of thumb, streams are the result of db queries and we need arrays when we want to put data into DOM trees).

## Global definitions

The `def` notation allows it to define global things that are immutable (unlike cells):

```
> def limit = "M"
limit : data
> db.head() |> db.filter(.name < limit) |> db.length
2
```

This is also the preferred notation to define functions:

```
> def entry = ((col1, col2) -> { "type": "entry", "col1": col1, "col2": col2 })
entry : data -> data -> data
> def listbox = (children -> { "type": "listbox", "elements": children })
listbox : data -> data
```

The REPL responds with the type of the function `data -> data -> data` - read this as: the function takes two parameters of type `data` and returns a result of type `data`. Call the functions like:

```
> listbox(db.head() |> db.filter(.name < "M") |> db.map(entry(.name, .email)) |> db.toArray)
{
  "type": "listbox",
  "elements": [
    { "type": "entry", "col2": "gerd@figlyinc.com", "col1": "Gerd" },
    { "type": "entry", "col2": "john@figlyinc.com", "col1": "JD" }
  ]
}
```
Note that functions can be recursive, but in order to enable this you need to precede the definition with a declaration of the type (this helps the type checker because the typing of recursive functions is quite tricky):

```
> def fib : data -> data
fib : data -> data
> def fib = (n -> if n <= 2 then 1 else fib(n-2)+fib(n-1))
fib : data -> data
> fib(3)
2
> fib(7)
13
```

## Putting all together

Let's define a spreadsheet where the limit is the input cell:

```
> var cell lim = "M"
lim : data
> cell dom = listbox(db.head() |> db.filter(.name < lim) |> db.map(entry(.name, .email)) |> db.toArray)
dom : data
```

Now, let's check what we get and what happens when we change `lim`:

```
> dom
{
  "type": "listbox",
  "elements": [
    { "type": "entry", "col2": "gerd@figlyinc.com", "col1": "Gerd" },
    { "type": "entry", "col2": "john@figlyinc.com", "col1": "JD" }
  ]
}
> lim = "V"
> dom
{
  "type": "listbox",
  "elements": [
    { "type": "entry", "col2": "gerd@figlyinc.com", "col1": "Gerd" },
    { "type": "entry", "col2": "john@figlyinc.com", "col1": "JD" },
    { "type": "entry", "col2": "suma@figlyinc.com", "col1": "Suma" }
  ]
}
```

## Minor things

 - Comments: either `//` until the end of the line, or comment regions starting with `/*` ranging until `*/`