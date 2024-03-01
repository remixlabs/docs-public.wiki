# Type system

The following mostly applies to strict typing mode which can be enabled by putting
```
_pragma_ {strictTyping: true}
```
at the beginning of modules.

## Overview

**TYPES**

 - null (bottom type for data)
   * value: `null`
   * type: `null`
 - any (top type)
   * value: n/a (every value is `any`)
   * type: `any`
   * warning: do not use `any` in your own code as the typing rules are tweaked for certain purposes
 - bool
   * values: `false`, `true`
   * type: `bool`
 - number
   * values: integers and floats
   * type: `number`
 - string
   * values: string literals
   * type: `string`
 - word
   * values: all of `number` and `string`
   * type: `word`
 - data
   * values: all of `null`, `bool`, `number`, and `string`, and any tuple, array, record or map where the elements are also `data`
   * type: `data`
   * specialty: `data` is the type of serializable values. The compiler includes a comfy mechanism that casts data to any smaller type without having to add code for that (at the price of getting a compiler warning)
 - tuple
   * values: like `[ element1, element2, element3 ]`
   * type: like `[ string, number, bool -> string ]`
   * access:
      - with pattern: `let [fst, snd] = pair` (preferred)
      - projection: `pair[#0 of 2]` (index 0 of a 2-tuple)
 - labeled tuple
   * values: like `[ #name: "Tom", #age: 28 ]:person`
   * type: like `[ #name: string, #age: number ]`
   * access:
      - projection: `person[#name]` (index corresponding to the `name` label)
 - array
   * values: like `[ element1, element2, element3 ]:array`
   * type: like `array(string)`
   * access: like `a[i]`
   * test for membership: like `a[i]?` (results in a bool)
 - record
   * values: like `{ field1: element1, field2: element2 }`
   * type: like `{ field1: number, field2: bool -> string }`
   * access: like `rec.field1` or `rec."field1"` (but not the form `rec.(expr)`)
 - map
   * values: any record can be upcast to a map, also immediately like `{ field1:10, field2:20 }:map`
   * type: like `map(number)`
   * access: like `m.(key)`
   * test for membership: like `m.(key)?` (results in a bool)

**UNDEFINED**

The `undefined` value is element of all types.


**TYPE VARIABLES**

Type variables can be used for polymorphic type schemes where parts of the type are left unspecified.

 - unconstrained variable
   * notation: `T`
   * must start with uppercase letter
   * when the type scheme is instantiated, unconstrained variables can be replaced by any other type
 - anonymous variable
   * notation: `_`
   * every `_` is like a fresh unconstrained variable
 - variable constrained to `data`
   * notation: `T@datarange`
 - variable constrained to `word` 
   * notation: `T@wordrange`

Internally, the compiler uses more kinds of constrained variables, but these forms are hidden from the user.

**CASE AND UNION TYPES**

Cases define new values, and can optionally have arguments:
 - `case green`
 - `case grey(number)`

The type `null` is also a case type.

Unions of cases can be created with `|`, e.g. `red | green | blue`.

**USER TYPES**

 - Definition: like `type myPerson = { name:string, age:number, group:string }`
 - With parameters: like `type myGroup(P) = { name:string, members:array(P) }`
   * parameters must start with an uppercase letter
   * there must not be further type variables on the rhs that are not parameters
 - a user type is only an abbreviation of the notation (like a type alias in Elm)

**TYPE HINTS**

A type hint specifies the type of a variable or definition. With respect to type variables a type hint can only make the typing tighter than the compiler would have found it out by itself. In some cases, a hint is needed to put the type checker on the right track (the type system includes ambiguities).

**A type hint is purely a compile-time indication that does not generate additional code!**

Notations:
 - hinted variable: `x:T`
 - hinted "let": `let x:T = expr in expr`
 - hinted definition: `def f : T = expr`
 - hinted cell: `cell c : T = expr`

**TYPE ASSERTIONS**

Type assertions can be used to dynamically assert that a value fits to a certain type. For this purpose the compiler generates an additional runtime check. Type assertions are limited - only types that are in `data` can be asserted.

Notation:
 - assert that expr has type T: `type(T,expr)` or `expr |> type(T)`
 - as function: `type(T)` is a function doing the check
 - the type T must not contain type variables except the anonymous variable `_`

## Introduction

The details are described below. Certain types share constructors and accessors, for example a literal `[10, 20]` can both mean a tuple of two numbers, or an array of numbers. This may look unconventional, but actually follows a design principle. Static types are here introduced as descriptive layer on top of the executable code, and are meant as a guiding aid for writing (more) correct programs. A type describes the possible values at a certain point of execution (instead of spanning up the value space). The values created by same expression `[10,20]` can be described in two different ways - as a tuple or as an array. In this thinking, (static) types describe data that exists beforehand. The point is that we do not make a fundamental difference between tuples and arrays like in other languages where a tuple can never be regarded as an array. In Mix this is possible.

Another rather unusual choice is that users cannot define completely new types (with the exception of case types). It is only possible to give an existing description another name (as a notational abbreviation). For example, after the definition `type t = {name:string, age:number}` the new type name `t` and the description `{name:string, age:number}` can be used interchangeably. This is different from many other languages where the type definition introduces a new type which is categorically different from all other types, even from those with an identical description.

A third design choice is that we allow to switch between dynamically typed code sections and statically typed ones (to some degree). The `data` type has not been removed, and a value typed as `data` is now considered as a dynamically typed value (of manifest, that means serializable and not functional data). Accessing `data` as e.g. array is still possible (though the compiler generates warnings).

The consequence of that is a rather complicated type inference engine that has to deal with a lot of cases. Fortunately, the user doesn't see much of the complexity, but gets the benefits. For example, it is possible that unrelated modules use the same types for describing the same things, allowing it to mix modules from multiple sources without running into dependency problems.

## Simple types: bool, number, string

These types are associated with the usual literals:
```
> def x1 = 10
x1 : number
> def x2 = true
x2 : bool
> def x3 = "hello"
x3 : string
```

The addition operator `+` is special because it is overloaded. You can add two numbers resulting in a number, or two numbers and/or strings, in which case you get a string back. More on that below (addition is also defined for arrays and maps).

Arithmetic using `-`, `*`, `/` and `%` works on numbers and results in numbers.

Comparisons can (as before) applied to `data` (even mixed, like a number and a string), and return a `bool`.

## Tuples and arrays

As already mentioned, tuples and arrays are created in almost the same way, reflecting that the underlying representation is identical:
```
> def t1 = [ 1, "hello" ]
t1 : [ number, string ]

> def a1 = [ 1, 2 ] : array     // alternative: def a1 : array = [ 1, 2 ], i.e. the array hint can also be given by context
a1 : array(number)
```
In strict typing mode, the brackets default to creating tuples if no other type indication is given. The bracket literals are reinterpreted as arrays if the context demands this (e.g. `array.length([1,2])` is typable).

Accessing elements of tuples:
```
> def t11 = let [ _, s ] = t1; s    // alternative: def t11 = t1[#1 of 2]
t11 : string
```
It is recommended to use pattern matching for getting tuple elements. There is, however, also a way to project by index with `tuple[#k of n]` when both the index and the tuple length are given as literals.

Accessing elements of arrays:
```
> def a11 = a[1]
a11 : number
```
For array, the simple bracket index is used (and the index can also be computed).

## Labeled tuples

Because accessing tuples is a fast operation, it is advisable to prefer tuples over records for representing compound values. Mix supports this with labeled tuples. In this case, a type definition is needed:
```
type person = [ #name: string, #age: number ]       // a 2-tuple with two labeled fields
```
Note that all fields must be labaled - it is not allowed to mix labeled and unlabeled elements.

You can create values like:
```
[ #name: "Tom", #age: 33 ]:person
```
Note that all labels must be present, but it is allowed to give them in a deviating order.

Access is possible with:
```
let name = p.[#name]
```
when `p` is known to be a `person`. The compiler will complain when it doesn't know `p` as a labeled tuple. In this case you should add a type hint (e.g. `let p:person = ...`).

The labels do not exist at runtime.

## records and maps

TO BE DONE

## null

The type `null` has the only value `null`.

In pure functional programming there are not many uses for a `null` type - because it does not make much sense to get a value out of nothing, or to compute nothing out of something. When it comes to imperative code parts, however, functions with `null` in their signature indicate that there is an effect (either triggered by the function or observed by the function). (At the moment, little use for this in Mix - but this might change.)

## word, data and any

We have:
 - `word` is the union of `number` and `string`
 - `data` is a word, a bool, or a tuple/array where all elements fall into `data` or a record/map where all elements fall into `data` (in short, `data` are the serializable values)
 - `any` is the set of all values (i.e. the top type in the hierarchy)

The type inference engine may generate `word` and `data` when it automatically tries to generalize heterogeneous tuples to arrays or heterogeneous records to maps. For example, the type of the record `{ foo: 10, bar: [ 11,12 ] }` can be generalized to `map(data)` when a map is required instead of a record.

You can "upcast" any value to a more general type by adding a type hint:
```
> def x : word = 10
x : word
> def y = let p : data = [ 15 ] in { p: p, q: null }
y : { p:data, q:null } 
```

This makes in particular sense for "var" cells:
```
> var cell c : data = null
c : data
```
(Without the type hint, `c` would have type `null` and you could never assign any other value.)

There is also a way to "downcast", i.e. assure that the actual value is more strict than the static typing suggests:
```
> def x : word = 10
x : word
> def x1 = x |> type(number)
x1 : number
```
The syntax is `type(T, expr)` where `T` is a type term, and `expr` a value that is expected to conform to `T` at runtime. The `type(...)` notation generates a runtime check whether this is really true. This is limited, though:
 - You can only check for bool, number, string, tuples, arrays, records, and maps, but not for functions, streams, or any other type (reason: these other types are not represented at runtime)
 - The type term `T` may only contain the anonymous variable `_` but not any other variables. For example, you cannot check whether the element types of a pair are equal (i.e. forbidden: `type([T,T])`), but you can check whether a tuple is a pair (i.e. allowed: `type([_,_])`).

## Additions

TO BE DONE

The `+` operator is overloaded:
 - adding two numbers yields a number
 - adding two words (other than two numbers) yields a string (e.g. "x" + 10 yields "x10")
 - adding two arrays concatenates the arrays
 - adding two maps means to override the bindings of the first map with the second map

For an inference-based type system, overloading is a big challenge, because you often don't know the types of the operands when you need the type of the result. The solution implemented for Mix is to delay the computation of the result type of `+` if there is no other way. This is written `S + T` where `S` and `T` are the types of the operands (or actually, `A@(S + T)` because `+` is formally a constraint for a type variable). Normally, these types do not appear, because latest when the definition is finished, the types are fully known, and `+` can be resolved. However, it is possible to see `+` terms when the types of operands are unspecified:

```
[1] > def incr = (n -> n+1)
incr : A -> A + number
[1] > incr(1)
$value = 2
[1] > incr("x")
$value = "x1"
[1] > def x1 = incr(1)
x1 : number
[1] > def x2 = incr("x")
x2 : string
```

You can also add arrays (note that tuples are - at the moment - cast to arrays when added, and thus type information is lost):

```
[1] > def extend = (d -> d + [0])
extend : A -> A + [number]
[1] > extend([10, "a"])
$value = [ 10, "a", 0 ]
[1] > def x = extend([10, "a"])
x : [number, string] + [number]  // BUG: should be array(word)
[1] > def x0 = x[0]
x0 : word
```

And it also works for maps.

## Type definitions

You can name type terms for notational brevity:
```
type myrecord = { name:string, age:number }
```
and then use `myrecord` instead of the full record type. Note that such definitions are purely optional - `myrecord` works in exactly the same way as `{ name:string, age:number }`.

Type definitions can have parameters (to be written with capital letters like type variables):
```
type myrecord(G) = { name:string, age:number, group:G }
type employees = { employeeID:string }
type customers = { customerID:number }
```
Now, `myrecord(employees)` and `myrecord(customers)` would be possible instantiations.

## Cases and unions

You define new values with cases and unite several cases to union types. See [Case types](case-types) for more information.

## Typed queries

A Mix query typically looks now like:
```
db.head() |> db.filter(._rmx_type == "person") |> db.toArray |> type(array({_rmx_id:string, first_name:string, last_name:string}))
```
As you can see, `head` is still dynamically typed (`head` returns `map(data)*`). Then, a certain type of document is filtered out, and because the `head` stream still includes everything and not only the doc type we want, the filter is written for the untyped data. Finally, we assert a certain type for the result, and we get then an array of type
```
array({_rmx_id:string, first_name:string, last_name:string})
```

A few more remarks:
 - The `type(...)` assertion is actually a runtime check. If it fails, amp treats this as a runtime error.
 - The `type(...)` assertion can not be handled by the database at the moment (no acceleration). It should be placed at the very end
 - A record assertion as shown doesn't fail when there are more fields in the record than asserted

## Typed cells

Of course, cells are now also typed. Normal cells and `out` cells simply receive their type from the defining expression. You can also give a hint, like
```
cell p : array(person) = ...
```
For `var` cells this is also possible and even often required. Imagine a cell like
```
var cell x = null
```
Because `null` is also a type, the type of `x` is not "anything" as you might expect, but `null`. In other words, you can only assign `null` to this cell. Of course, this is useless. The idiom to remember is
```
var cell x : person = null
```
because this allows it to assign any `person` to `x` and not only `null`.

## Type hints

Sometimes it is useful to give the type checker a hint which type an expression will have. Generally, such hints are written "expression : type", but they are syntactically only allowed at certain places:

```
let x : data = expression in ...             // the expression shall have type data
null : data                                  // a null literal for type data
[10, 20, 30] : array(_)                      // an array literal - the element type _ will be figured out automatically
{ a: f1, b: f2 } : map(string -> number)     // a map literal
f : (string -> number)                       // variable f hinted as function; note the parentheses
```

Also, defs and cells can be hinted:

```
def x : data = null
in cell c : data = null
```

Hints are good for several purposes:
 - Sometimes, the types automatically inferred are too specific. A good example is the `null` literal which gets always a too small type (namely `null`), but this gets sometimes in the way inside larger expressions.
 - Sometimes, the error messages reported by the type checker are confusingly long. By adding hints, the shorter types from the hints are also used in the messages.
 - If you don't know exactly where the type error is, you can add hints to figure out where the inferred type is the one you expect, and where not
 - Finally, the type checker isn't perfect (we are still working on it). Generally, if you add hints you can make the types less complicated, and easier to understand for the checker.

### A hint is not a type assertion!

Hints influence directly the type inference, i.e. the checker tries to get evidence that the expression has the hinted type. This is something that happens purely on the level of reasoning about code. It does not generate code.

In contrast, the `type(...)` assertions always generate a runtime check. The input expression can have any type, and the type of the output is the asserted one. Because we can only check certain types at runtime, type assertions are more limited (e.g. you cannot assert function types, whereas you can hint function types). Type assertions, however, also work when you don't know anything about the input, e.g. when the data comes from an untyped source.

## Locally polymorphic types

(Since PR 1424.)

The syntax is: `~forall <vars>: <function-type>`, e.g. `~forall A: A -> A`

The quantifier is automatically stripped when a named function is used, or when such a polyfunction is called.

`polyFunction(f)` for a simple variable `f` looks `f` up, but leaves the quantifier in place.

Examples:
```
> _pragma_ {strictTyping: true}       // absolutely required for polyfunctions
> def identity(x) = x
identity : ~forall A : A -> A         // automatic universal quantification
> def special(x:string) = x
special : string -> string            // no generalization -> no quantifier
> identity
$value : A -> A                       // quantifier gone
$value = "<unprintable>"
> polyFunction(identity)              // quantifier retained
$value : ~forall A : A -> A
$value = "<unprintable>"
> polyFunction(identity)(10)          // polyfunction called
$value : number
$value = 10
```
See https://github.com/remixlabs/protoquery/pull/1424 for more examples.