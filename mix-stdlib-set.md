# Standard library - `set`

The module:
```
module set
  type t = data

  def empty : t
  def singleton : string -> t
  def add : string -> t -> t
  def remove : string -> t -> t
  def ofStream : string* -> t
  def ofArray : array(string) -> t

  def isEmpty : t -> bool
  def isNotEmpty : t -> bool
  def length : t -> number
  def toStream : t -> string*
  def toArray : t -> array(string)
  def toString : t -> string

  def reduce : (string -> A -> A) -> A -> t -> A
  def map : (string -> string) -> t -> t
  def iter : (string -> null) -> t -> null
  def filter : (string -> bool) -> t -> t
  def exists : (string -> bool) -> t -> bool
  def contains : string -> t -> bool

  def union : t -> t -> t
  def intersection : t -> t -> t
  def difference : t -> t -> t
  def isSubset : t -> t -> bool
module end
```

## Basics

This module implements sets of strings. The type of such sets is specified here as `t` (or `set.t` outside of this module). At the moment `t = data` because sets are simply maps where the presence of a key means that the key is member of the set. Note, however, that we'll switch to a private type when such types are implemented in the type system, and sets will then be more or less opaque from the outside of the `set` module.

Sets are immutable.

## Creation

```
  def empty : t
  def singleton : string -> t
  def add : string -> t -> t
  def remove : string -> t -> t
  def ofStream : string* -> t
  def ofArray : array(string) -> t
```

`empty` is the empty set. `singleton(e)` creates a set with just one member `e`. `add(e,s)` adds the member `e` to `s` if not yet present, and returns the new set. `remove(e,s)` removes the member `e` from `s` if present, and returns the new set. Note that in all these cases the input set remains unmodified.

`ofStream(str)` creates a new set that takes the elements from the stream `str`. `ofArray(arr)` takes the elements from an array `arr`, which is expected to only contain strings.

## Accessing

```
  def isEmpty : t -> bool
  def isNotEmpty : t -> bool
  def length : t -> number
  def toStream : t -> string*
  def toArray : t -> array(string)
  def toString : t -> string
```

`isEmpty(s)` returns whether `s` is the empty set. `isNotEmpty(s)` returns whether `s` is a set that is not empty. `length(s)` returns the number of members.

`toStream(s)` is a new stream that contains the elements from the set, in an unspecified order. `toArray(s)` returns an array of strings containing the elements, again in an unspecified order.

`toString(s)` returns the elements as a comma-delimited string, e.g. if the elements are `"x"` and `"y"`, the returned string is `"x,y"` or `"y,x"` (because the order is again unspecified).

## Iterators

```
  def reduce : (string -> A -> A) -> A -> t -> A
  def map : (string -> string) -> t -> t
  def iter : (string -> null) -> t -> null
  def filter : (string -> bool) -> t -> t
  def exists : (string -> bool) -> t -> bool
  def contains : string -> t -> bool
```

`reduce(f,acc0,s)` reduces over the elements of the set `s` in an unspecified order. The function `f` is called as `f(e,acc)` where `e` is another element, and `acc` the current accumulator. `acc0` is the initial value of the accumulator.

`map(f,s)` maps the elements of the set `s`. For every element `e` the function `f` is called as `f(e)` and the result is included into the output set. It is not required that `f` is injective, i.e. there can be several input elements that are mapped to the same output element.

`iter(f,s)` iterates over the elements of `s` in an unspecified order, and calls `f(e)` for every element `e`.

`filter(f,s)` returns a new set that contains the elements `e` of the set `s` for which `f(e)` returns true.

`exists(f,s)` is true when the set `s` contains an element `e` where `f(e)` is true.

`contains(e,s)` tests whether `e` is an element of `s`.

## Set-theoretic functions

```
  def union : t -> t -> t
  def intersection : t -> t -> t
  def difference : t -> t -> t
  def isSubset : t -> t -> bool
```

`union(s1,s2)` returns a new set that contains the elements from `s1` and from `s2`.

`intersection(s1,s2)` returns a new set that contains the elements from `s1` that are also member of `s2`.

`difference(s1,s2)` returns a new set that contains the elements from `s1` that are not member of `s2`.

`isSubset(s1,s2)` returns true when all elements of `s1` are also elements of `s2`.