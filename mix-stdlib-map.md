# Standard library - `map`

Module type:
```
module map
  // Basics:
  def empty : map(S)                                // since PR#379
  def singleton : string -> S -> map(S)             // since PR#379
  def length : map(S) -> number
  def keys : map(S) -> array(string)
  def values : map(S) -> array(S)
  def bindings : map(S) -> array([string,S])        // since PR#1102
  def get : string -> map(S) -> S
  def safeGet : string -> data -> data              // since PR#379
  def getWithDefault : string -> S -> map(S) -> S   // since PR#280
  def set : string -> S -> map(S) -> map(S)         // since PR#379
  def remove : string -> map(S) -> map(S)           // since PR#280
  def add : map(S) -> map(S) -> map(S)              // since PR#379
  // Mapping and filtering:
  def map : (S -> T) -> map(S) -> map(T)
  def indexedMap : (string -> S -> T) -> map(S) -> map(T)
  def indexOnlyMap : (string -> T) -> map(S) -> map(T)
  def fullMap : (string -> S -> [string, T]) -> map(S) -> map(T)
  def filter : (S -> bool) -> map(S) -> map(S)
  def indexedFilter : (string -> S -> bool) -> map(S) -> map(S)
  // Reducing:
  def reduce : (S -> T -> T) -> T -> map(S) -> T
  def indexedReduce : (string -> S -> T -> T) -> T -> map(S) -> T
  // Result chaining:
  def andThen : (string -> T -> result(S, U)) ->  // since PR1353
                result(S, map(T)) ->
                result(S, map(U))
  // Streaming:
  def indexRange : map(S) -> stream(string)              // since PR#379
  def valueRange : map(S) -> stream(S)                   // since PR#379
  // Other iterations:
  def iter : (S -> null) -> map(S) -> null
  def contains : string -> map(S) -> bool                    // since PR#379
  def find : (S -> bool) -> map(S) -> S                      // since PR#379
  def findIndex : (S -> bool) -> map(S) -> string            // since PR#379
  def findMapped : (S -> T) -> map(S) -> T                   // since PR#379
  def findIndexMapped : (string -> S -> T) -> map(S) -> T    // since PR#379
  // Deep access:
  def descend : array(string) -> map(data) -> data   // since PR#280
  def descendWithDefault : array(string) -> data -> map(data) -> data    // since PR#280
  // Complex operations:
  def invert : map(array(string)) -> map(array(string))   // since PR#440
  // Conversions:
  def toStream : map(S) -> stream(S)
  def toStreamPairs : map(S) -> stream([string,S])
  def ofStreamPairs : stream([string, A]) -> map(A)         // since PR1353
  def ofStreamMulti : stream([string, A]) -> map(array(A))  // since PR1440
module end
```

## `dataMap`

There is also the module `dataMap` which is identical to `map` except that it is limited to `map(data)`.

## Basics

```
  def empty : map(S)                                // since PR#379
  def singleton : string -> S -> map(S)             // since PR#379
  def length : map(S) -> number
  def keys : map(S) -> array(string)
  def values : map(S) -> array(S)
  def bindings : map(S) -> array([string,S])        // since PR#1102
  def get : string -> map(S) -> S
  def safeGet : string -> data -> data              // since PR#379
  def getWithDefault : string -> S -> map(S) -> S   // since PR#280
  def set : string -> S -> map(S) -> map(S)         // since PR#379
  def remove : string -> map(S) -> map(S)           // since PR#280
  def add : map(S) -> map(S) -> map(S)              // since PR#379
```

`empty` is the empty map (same as `{}`).

`singleton(k,v)` is the map with one element where the key `k` is associated with value `v` (same as `{ (k): v }`).


The `length` function returns the number of map elements.

The `keys` function returns the array of keys in lexicographic order.

The `values` function returns the array of values in the same order as `keys`.

The `bindings` function returns the array of key/value pairs in the same order as `keys`.

The `get` function returns the element with the given key `k`. Another notation is `m.(k)` (or - if the field name is a constant - `m."name"`, or even `m.name` when the name can be parsed as an identifier and is not a keyword). Accesses outside the valid range for `k` return `undefined` (since PR#338).

`safeGet(k, m)` is a safe variant of `get` that returns `undefined` even when `m` is not a map at all.

The `getWithDefault` function allows it to specify a substitute value for the case that the field is missing in the map. (Since PR#280.)

`set(k, v, m)` returns a new map where key `k` is associated with value `v` and the associations from `m` (except for `k`) also exist.

You can remove a key from a map with `remove`, which returns a new map with the key removed. (Since PR#280.)

`add(m1,m2)` returns a new map with the keys from both `m1` and `m2`. The keys are associated with the same values as in `m1` and `m2`. If a key exists in both maps, the value from `m2` is preferred.

Map literals have the forms:
 - `{ (k1): v1, (k2): v2, ... }` for arbitrary key and value expressions
 - `{ "name1": v1, "name2": v2, ...}` when the keys are constants
 - `{ name1: v1, name2: v2, ... }` when the keys are constants that can be parsed as identifiers

Updating maps: In functional context, the `with` notation constructs a new map where the given key is changed to antoher value: `update(m with .(k) = v)`. For constant keys, `update(m with ."name" = v)` and `update(m with .name = v)` are also supported.

In imperative pieces of code, you can also declare a mutable variable, and update the map contents:
```
def changeIt(m) {
  var b = m;
  b.field = 42;
  return b
}
```

The addition can be used to add/update a map with a second map: e.g. `{a:1, b:2} + {b:3, c:4}` returns `{a:1, b:3, c:4}`.

### `null`

(Since PR#338.)

The simple observers `map.length` and `map.keys` treat `null` like an empty map. This doesn't extend to any iterators like `map.map`, though.

### `undefined`

(Since PR#338.)

When a field isn't found in a map, the result is `undefined`. E.g.
```
let obj = { abc: 10, def: 20 } in obj.ghi
```
is `undefined`. Also, `undefined.field` is undefined for any field.

It is not permitted to set a map entry to `undefined`.

The simple observers `map.length` and `map.keys` bubble `undefined` up (i.e. the result is undefined for an undefined input). All other operations signal an error when they see `undefined`.


## Mapping and filtering

```
  def map : (S -> T) -> map(S) -> map(T)
  def indexedMap : (string -> S -> T) -> map(S) -> map(T)
  def indexOnlyMap : (string -> T) -> map(S) -> map(T)
  def fullMap : (string -> S -> [string, T]) -> map(S) -> map(T)
  def filter : (S -> bool) -> map(S) -> map(S)
```

`map` returns a new map where the elements are mapped by calling the argument function.

`indexedMap` additionally also passes the key of the elements.

`indexOnlyMap` only passes the key but not the value of the element.

`fullMap` calls `f(k,x)` for every key `k` and element `x` of the map, and expects that this function returns a pair (2-element array) `[k2,x2]` where `k2` is the new key and `x2` is the new value of the element. If several elements map to the same new key it is undefined which element wins. The other elements are discarded. If the new key is `null` the element is always discarded.

`filter` returns a new map that only contains the elements of the input map where the argument function returns `true`.

## Reducing

```
  def reduce : (S -> T -> T) -> T -> map(S) -> T
  def indexedReduce : (string -> S -> T -> T) -> T -> map(S) -> T
```

`reduce` iterates over the map elements in undefined order and computes
```
reduce(f,acc0,{k0:x0,k1:x1,k2:x2,...,kLast:xLast]) =
  f( ... f(f(f(acc0,x0),x1),x2) ..., xLast)
```

`indexedReduce` additionally also passes the key to `f`.

## Result chaining
```
  def andThen : (string -> T -> result(S, U)) ->  // since PR1353
                result(S, map(T)) ->
                result(S, map(U))
```

`map.andThen(f,res)`
 - returns `res` when it is already `error`
 - otherwise, maps `f` over the elements of the input map. If `f` returns `error` this is the final result, but if
   an ok value is returned, it is put into the output map. 


## Streaming

```
  def indexRange : map(S) -> stream(string)              // since PR#379
  def valueRange : map(S) -> stream(S)                   // since PR#379
```

`indexRange` returns a stream with the keys from the map.

`valueRange` returns a stream with the values from the map.

## Other iterations

```
  def iter : (S -> null) -> map(S) -> null
  def contains : string -> map(S) -> bool                    // since PR#379
  def find : (S -> bool) -> map(S) -> S                      // since PR#379
  def findIndex : (S -> bool) -> map(S) -> string            // since PR#379
  def findMapped : (S -> T) -> map(S) -> T                   // since PR#379
  def findIndexMapped : (string -> S -> T) -> map(S) -> T    // since PR#379
```

`iter` iterates over the elements of the map in undefined order, and calls the function for each element, and discards the result.

`contains(k, m)` is true when the key `k` exists in map `m` (same as `m.(k)?`).

`find(f, m)` returns a value `v` from `m` where `f(v)` is true. If there are several such values, it is unspecified which one is returned. If there is no such value, `undefined` will be returned.

`findIndex(f, m)` returns a key `k` from `m` where `f(m.(k))` is true. If there are several such keys, it is unspecified which one is returned. If there is no such key, `undefined` will be returned.

`findMapped(f, m)` returns `y = f(v)` for a value `v` from `m` where `y` is defined. If there are several such values, it is unspecified which one is returned. If there is no such value, `undefined` will be returned.

`findIndexMapped(f, m)` returns `y = f(k,v)` for a key `k` and a value `v` from `m` where `y` is defined. If there are several such values, it is unspecified which one is returned. If there is no such value, `undefined` will be returned.


## Deep access

(Since PR#280.)

```
  def descend : array(string) -> map(data) -> data   // since PR#280
  def descendWithDefault : array(string) -> data -> map(data) -> data    // since PR#280
```

The `descend` function retrieves a value from a nested map. E.g. `map.descend(["a","b"],{a:{b:10}})` returns `10`. It is a runtime error when a key does not exist.

The `descendWithDefault` functions additionally specifies a subtitute value for the case that one of the given fields doesn't exist in the nested map.

## Inversion

```
  def invert : map(array(string)) -> map(array(string))   // since PR#440
```

`invert` swaps left and right side of the mapping, e.g.
```
invert({a: ["x","y"], b:["x"], c:["y"]})
  == {x: ["a","b"], y:["a","c"]}
```

That means, when the input `m` maps *a* to an array including *x*, the output `m_inv` maps *x* to an array including *a*. The arrays in the output map `m_inv` are in no particular order, but contain every string at most only once.

## Conversions

```
  def toStream : map(S) -> stream(S)
  def toStreamPairs : map(S) -> stream([string,S])
  def ofStreamPairs : stream([string, S]) -> map(S)         // since PR1353
  def ofStreamMulti : stream([string, S]) -> map(array(S))  // since PR1440
```

`toStream` returns the elements of the map as stream in undefined order.

`toStreamPairs` returns pairs `[k,x]` of the keys `k` and elements `x` of the map as stream in undefined order.

`ofStreamPairs` reconstructs the map from a stream of keys and values.

`ofStreamMulti` handles the case that a key occurs twice, and represents multiple occurrences of the same key as array value.
