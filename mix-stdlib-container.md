# Standard library - `container`

Module:
```
module container
  // Lookup
  def safeGet : word -> data -> data          // since PR#379
  def descend : array(word) -> data -> data   // since PR#379

  // Update
  def pathUpdate : array(word) -> data -> data -> data.          // since PR#769
  def pathUpdateAndAugment : array(word) -> data -> data -> data // since PR1804

  // Iterating
  def deepIterPath : (data -> array(word) -> null) -> data -> null  // since PR#478

  // Mapping
  def shallowMap : (data -> data) -> data -> data
  def deepMap : (data -> data) -> data -> data      // since PR#379

  // Searching
  def shallowFind : (data -> bool) -> data -> data    // since PR#379
  def deepFind : (data -> bool) -> data -> data       // since PR#379
  def shallowFindMapped : (data -> S) -> data -> S    // since PR#379
  def deepFindMapped : (data -> S) -> data -> S       // since PR#379
  def shallowFindIndex : (data -> bool) -> data -> word      // since PR#379
  def deepFindPath : (data -> bool) -> data -> array(word)   // since PR#379

  // Merging
  def shallowMerge : data -> data -> data             // since PR#769
  def deepMerge : data -> data -> data                // since PR#769
  def deepMergeBuilder : data -> data -> data                 // since PR#1700
  def mergeReplaceBuilder: data -> data -> data               // since PR#1675

  // Conversion
  def toStream : data -> data*
  def toStreamPairs : data -> [data,data]*
module end
```

The `container` module contains functions that operate on both arrays and maps.

## Lookup

```
  def safeGet : word -> data -> data          // since PR#379
  def descend : array(word) -> data -> data   // since PR#379
```

`safeGet(key,c)` looks up a string-valued `key` in a map `c` or a number-valued `key` in an array `c`. If there is any problem doing the lookup, the value `undefined` will be returned (i.e. when `c` is neither a map nor an array, or when `key` or `c` are undefined, or when `key` does not fit to `c`, or when the container does not contain the key).

`descend(path,c)` walks the `path` in `c` and returns the final element. The `path` is an array of numbers and strings. For a number, it is expected that the remaining container is an array, and for a string it is expected that the remaining container is a map. On any problem walking the path, the value `undefined` is returned.

Example:
```
def c = { a: [1, 2, { b: "a", d: "X" } ], { b: { c: [ 3, "4" ] } } }
def v1 = descend(["a", 2, "d"], c)    // returns "X"
def v2 = descend(["b"], c)            // returns { c: [ 3, "4" ] }
def v3 = descend([], c)               // returns c
def v4 = descend(["a", 3, "b"], c)    // returns undefined
def v5 = descend(["b"], null)         // returns undefined
```

## Update
```
  def pathUpdate : array(word) -> data -> data -> data.          // since PR#769
  def pathUpdateAndAugment : array(word) -> data -> data -> data // since PR1804
```

The function `pathUpdate(path, newValue, c)` descends into the container `c` following `path` and changes the value there to `newValue`.

Example:
```
def c = { a: [1, 2, { b: "a", d: "X" } ], b: { c: [ 3, "4" ] } }
def d = pathUpdate(["a", 1], "hello", c)
  // returns { a: [1, "hello", { b: "a", d: "X" } ], b: { c: [ 3, "4" ] } }
```

Note that there is also the built-in `with` notation for the case that the path is statically known:

```
def c = { a: [1, 2, { b: "a", d: "X" } ], b: { c: [ 3, "4" ] } }
def d = c with .a[1] = "hello"
  // returns { a: [1, "hello", { b: "a", d: "X" } ], b: { c: [ 3, "4" ] } }
```

The function `pathUpdateAndAugment(path, newValue, c)` is similar to `pathUpdate`. The difference is that if the path runs into a part of `c` where the object fields and array indices are missing, these fields/indices are added.

Example:
```
pathUpdateAndAugment([ "p", "y", "z" ], "hello", { p: { x: "hi" }, q: [ 99 ] })
  // returns { p: { x: "hi", y: { z: "hello" } }, q: [ 99 ] }
```

## Iterating
```
  def deepIterPath : (data -> array(word) -> null) -> data -> null  // since PR#478
```
The function `deepIterPath(f, c)` iterates over `c` and its direct and indirect children, and calls `f(n, p)` back. Here, `n` is the iterated node, and `p` the path to this node.

## Mapping

```
  def shallowMap : (data -> data) -> data -> data
  def deepMap : (data -> data) -> data -> data      // since PR#379
```

The function `shallowMap` maps the elements of an array or a map with a function.

The function `deepMap(f,c)` maps the container `c` with `f` and then recurses into the children of the array and maps and also maps these.

## Searching

```
  def shallowFind : (data -> bool) -> data -> data    // since PR#379
  def deepFind : (data -> bool) -> data -> data       // since PR#379
  def shallowFindMapped : (data -> S) -> data -> S    // since PR#379
  def deepFindMapped : (data -> S) -> data -> S       // since PR#379
  def shallowFindIndex : (data -> bool) -> data -> word      // since PR#379
  def deepFindPath : (data -> bool) -> data -> array(word)   // since PR#379
```

The `shallow` functions just search the direct children of an array or map:
 - `shallowFind(f, c)`: searches an element `v` in `c` where `f(v)` is true, and returns `v`
 - `shallowFindMapped(f, c)`: searches an element `v` in `c` where `y = f(v)` is defined, and returns `y`
 - `shallowFindIndex(f, c)`: searches an element `v` in `c` where `f(v)` is true, and returns the key for `v`

If the element does not exist, `undefined` will be returned.

The `deep` functions search the given container and any direct or indirect member. The order is unspecified except that children of elements `x` are searched after `x`.
 - `deepFind(f, c)`: searches a member `v`somewhere in `c` where `f(v)` is true, and returns `v`
 - `deepFindMapped(f, c)`: searches a member `v` somewhere in `c` where `y = f(v)` is defined, and returns `y`
 - `deepFindPath(f, c)`: searches a member `v`somewhere in `c` where `f(v)` is true, and returns the path of `v` (see `descend` above)


Example:

Search for a key anywhere in a map. `x` is of type `data` and must be typecast or datacased. The example returns the value of the first instance where the object key is `key`. If you return anything other than undefined (like a string) for a failed match, the value of the first key in the map will be returned.
```
deepFindMapped(x -> if (datacase(x) == "object") x."key" else undefined, map)
```

## Merging
```
  def shallowMerge : data -> data -> data             // since PR#769
  def deepMerge : data -> data -> data                // since PR#769
  def deepReplace: data -> data -> data               // since PR#1675 
```

`shallowMerge(c1,c2)` merges the outermost structure of the containers `c1` and `c2`:
 - if both `c1` and `c2` are objects, the objects are merged with key/value pairs from both inputs. If a key is defined in both objects, the value from `c2` has precedence.
 - if both `c1` and `c2` are arrays, an array is returned with as many elements as the larger input. If an index is defined in both arrays, the value from `c2` has precedence.
 - otherwise, the return value is `c2`

`deepMerge(c1,c2)` applies the merge operation also to deeper nesting levels: If a key or index is defined in both inputs, the result on the nesting level is determined by running `deepMerge` recursively on both values.

`deepMergeBuilder(c1,c2)` applies the merge operation also to deeper nesting levels, but it does not replce values with `null`s to respect the Builder's merge semantics.

`mergeReplaceBuilder(c1,c2)` applies the merge operation also to deeper nesting levels: If a key or index is defined in first and second inputs, the second is value is used. This algorihm underpins "without passthrough" in the builder's Object node

## Conversion

```
  def toStream : data -> data*
  def toStreamPairs : data -> [data,data]*
```

`toStream` returns the elements of an array or map as a stream.

`toStreamPairs` returns the indices/keys of an array or map as a stream of pairs `[k,x]`.
