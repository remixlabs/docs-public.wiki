# Standard library - `gset`

The module:
```
module gset
  // module since PR1424
  type t(A)   // type of generic sets of element type A
  type kind(A) = [ #getKey: A -> string ]
  type ops(A) = ...
    { empty: t(A),
      isEmpty: t(A) -> bool,
      ... // lengthy type of all operations 
    }

  def makeKind : (A -> string) -> kind(A)
  def stringKind : kind(string)
  def numberKind : kind(number)
  def forKind : kind(A) -> ops(A)
module end
```

After making a set type for a certain kind (e.g. `def numSet = gset.forKind(gset.numberKind)`), the set type behaves very much as if it was backed by a module like:

```
module <Special set>
  def empty : t(A)
  def singleton : A -> t(A)
  def add : A -> t(A) -> t(A)
  def remove : A -> t(A) -> t(A)
  def ofStream : stream(A) -> t(A)
  def ofArray : array(A) -> t(A)

  def isEmpty : t(A) -> bool
  def isNotEmpty : t(A) -> bool
  def length : t(A) -> number
  def toStream : t(A) -> stream(A)
  def toArray : t(A) -> array(A)
  def toString : t(A) -> string

  def reduce : (A -> B -> B) -> B -> t(A) -> B
  def map : (A -> A) -> t(A) -> t(A)
  def iter : (A -> null) -> t(A) -> null
  def filter : (A -> bool) -> t(A) -> t(A)
  def exists : (A -> bool) -> t(A) -> bool
  def contains : A -> t(A) -> bool

  def union : t(A) -> t(A) -> t(A)
  def intersection : t(A) -> t(A) -> t(A)
  def difference : t(A) -> t(A) -> t(A)
  def isSubset : t(A) -> t(A) -> bool
module end
```


## Basics

This module implements sets of any type where a representative key can be computed. The key - which must be a string - identifies the value. For example, if you want to have a set of numbers, a possible way of getting the key would be to take the decimal representation of the number as string.

At runtime, generic sets are simply maps from the key to the value. These maps are immutable.

The kind of a `gset` defines how to compute the key. For example, if you want to have a set of booleans, you could define:
```
def keyOfBool =
  ( false -> "f"
  | true -> "t"
  )
def boolKind = gset.makeKind(keyOfBool)
```

There are the predefined kinds `gset.numberKind` and `gset.stringKind`.

After that, you can define the special set, here the set of booleans:
```
def boolSet = gset.forKind(boolKind)
```

And then, `boolSet`
 - behaves like the `set` module and you have functions like `boolSet.add` or `boolSet.contains`
 - is, however, in reality a record of functions - though the difference to a module usually doesn't matter

The recommendation for the builder is to define a _code module_ in your app with the sets you want to use:
```
def boolSet = gset.forKind(...)
def numberSet = gset.forKind(...)
def colorSet = gset.forKind(...)
```

## Creation

```
  def empty : t(A)
  def singleton : A -> t(A)
  def add : A -> t(A) -> t(A)
  def remove : A -> t(A) -> t(A)
  def ofStream : stream(A) -> t(A)
  def ofArray : array(A) -> t(A)
```

`empty` is the empty set. `singleton(e)` creates a set with just one member `e`. `add(e,s)` adds the member `e` to `s` if not yet present, and returns the new set. `remove(e,s)` removes the member `e` from `s` if present, and returns the new set. Note that in all these cases the input set remains unmodified.

`ofStream(str)` creates a new set that takes the elements from the stream `str`. `ofArray(arr)` takes the elements from an array `arr`.

## Accessing

```
  def isEmpty : t(A) -> bool
  def isNotEmpty : t(A) -> bool
  def length : t(A) -> number
  def toStream : t(A) -> stream(A)
  def toArray : t(A) -> array(A)
  def toString : t(A) -> string
```

`isEmpty(s)` returns whether `s` is the empty set. `isNotEmpty(s)` returns whether `s` is a set that is not empty. `length(s)` returns the number of members.

`toStream(s)` is a new stream that contains the elements from the set, in an unspecified order. `toArray(s)` returns an array of strings containing the elements, again in an unspecified order.

`toString(s)` returns the elements as a comma-delimited string, e.g. if the elements are `"x"` and `"y"`, the returned string is `"x,y"` or `"y,x"` (because the order is again unspecified).

## Iterators

```
  def reduce : (A -> B -> B) -> B -> t(A) -> B
  def map : (A -> A) -> t(A) -> t(A)
  def iter : (A -> null) -> t(A) -> null
  def filter : (A -> bool) -> t(A) -> t(A)
  def exists : (A -> bool) -> t(A) -> bool
  def contains : A -> t(A) -> bool
```

`reduce(f,acc0,s)` reduces over the elements of the set `s` in an unspecified order. The function `f` is called as `f(e,acc)` where `e` is another element, and `acc` the current accumulator. `acc0` is the initial value of the accumulator.

`map(f,s)` maps the elements of the set `s`. For every element `e` the function `f` is called as `f(e)` and the result is included into the output set. It is not required that `f` is injective, i.e. there can be several input elements that are mapped to the same output element.

`iter(f,s)` iterates over the elements of `s` in an unspecified order, and calls `f(e)` for every element `e`.

`filter(f,s)` returns a new set that contains the elements `e` of the set `s` for which `f(e)` returns true.

`exists(f,s)` is true when the set `s` contains an element `e` where `f(e)` is true.

`contains(e,s)` tests whether `e` is an element of `s`.

## Set-theoretic functions

```
  def union : t(A) -> t(A) -> t(A)
  def intersection : t(A) -> t(A) -> t(A)
  def difference : t(A) -> t(A) -> t(A)
  def isSubset : t(A) -> t(A) -> bool
```

`union(s1,s2)` returns a new set that contains the elements from `s1` and from `s2`.

`intersection(s1,s2)` returns a new set that contains the elements from `s1` that are also member of `s2`.

`difference(s1,s2)` returns a new set that contains the elements from `s1` that are not member of `s2`.

`isSubset(s1,s2)` returns true when all elements of `s1` are also elements of `s2`.