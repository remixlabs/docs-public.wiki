# Standard library - `uniqArray` (experimental)

**The following signature is only a subset of the defined functions!**

```
module uniqArray  // since PR 969
  type kind(A)
  type t(A)

  // Create kinds:
  def kind : (A -> string) -> pref -> kind(A)

  // Create arrays:
  def empty : t(A)
  def singleton : kind(A) -> A -> t(A)
  def fromArray : kind(A) -> array(A) -> t(A)
  def fromStream : kind(A) -> stream(A) -> t(A)
  def appendArray : kind(A) -> t(A) -> array(A) -> t(A)
  def prependArray : kind(A) -> array(A) -> t(A) -> t(A)
  def removeAt : kind(A) -> number -> t(A) -> t(A)
  def removeKey : kind(A) -> string -> t(A) -> t(A)
  def remove : kind(A) -> A -> t(A) -> t(A)

  // Convert to other data types:
  def toArray : t(A) -> array(A)
  def toStream : t(A) -> stream(A)
  def toStreamPairs : t(A) -> stream([number, A])
  def toMap : t(A) -> map(A)
  def toSet : t(A) -> set.t

  // Access:
  def length : t(A) -> number
  def isEmpty : t(A) -> bool
  def domain : t(A) -> array(number)
  def get : number -> t(A) -> A
  def keys : t(A) -> array(string)
  def getByKey : string -> t(A) -> A
  def contains : kind(A) -> A -> t(A) -> bool

  // Set operations:
  def union : kind(A) -> t(A) -> t(A) -> t(A)
  def intersection : kind(A) -> t(A) -> t(A) -> t(A)
  def difference : kind(A) -> t(A) -> t(A) -> t(A)
  def isSubset : t(A) -> t(A) -> bool

  // iterations:
  def reduce : (A -> T -> T) -> T -> t(A) -> T
  def iter : (A -> data)-> t(A) -> null
  def filter : kind(A) -> (A -> bool) -> t(A) -> t(A)
module end
```

## Types

The type `t(A)` is a unique-array with elements of type `A`. For each element there is a corresponding string key, and it is ensured that each key occurs only once in the array. Other than that, a unique-array behaves like an ordinary array, and the elements are sequenced up at index positions 0 to n-1 (when n is the length of the array).

A unique-array needs to be configured so that Mix knows how to obtain the key for an element. Also, you can set whether you prefer to keep the leftmost or rightmost occurrence of an element with duplicate key:

 - for `prefLeft`: if you try to add another element with the same key after the existing occurrence, the new element is silently dropped. However, if you put the element before the existing element, the new element is added, and the existing one is removed.
 - for `prefRight`: if you try to add another element with the same key before the existing occurrence, the new element is silently dropped. However, if you put the element after the existing element, the new element is added, and the existing one is removed.

The configuration of the unique-array is also called the *kind* of the array. You can create a kind with the `kind` function, e.g.:
```
def recordKind = uniqArray.kind((r:data) -> r._rmx_id, prefLeft)   // the key for an array of records is the _rmx_id of the record
def stringKind = uniqArray.kind((s:string) -> s, prefLeft)         // the key for an array of strings is the string itself
def numberKind = uniqArray.kind((n:number) -> "" + n, prefLeft)    // the key for an array of numbers is the number converted to string
```

Many of the `uniqArray` functions take the kind as first parameter when needed, but a number of these functions also don't need it.

**FUTURE DIRECTIONS:** In the future we will provide a `forKind` helper function that makes passing the kind more systematic (see https://github.com/remixlabs/protoquery/pull/969#issuecomment-750859517).

## Examples

First, let's create some demo data:

```
def colors =
  [ { name: "red", code: "#ff0000" },
    { name: "green", code: "#00ff00" },
    { name: "blue", code: "#0000ff" }
  ]

def dupColors =
  [ { name: "GREEN", code: "#00ff00" },
    { name: "BLUE", code: "#0000ff" }
  ]

def colorKindLeft =
  uniqArray.kind(color -> color.code, prefLeft)
def colorKindRight =
  uniqArray.kind(color -> color.code, prefRight)
```

The uniqueness is here defined for the color code - each code is only allowed to occur once.

Now let's create unique-arrays:

```
def u1 = uniqArray.fromArray(colorKindLeft, colors)
def u2 = uniqArray.fromArray(colorKindLeft, colors + dupColors)
def u3 = uniqArray.fromArray(colorKindRight, colors + dupColors)
```

You can get the underlying array back with e.g. `uniqArray.toArray(u1)`:

```
def a1 = uniqArray.toArray(u1)
// just red, green, blue
def a2 = uniqArray.toArray(u2)
// again red, green, blue because dupColors are recognized as duplicates and we want to keep the leftmost ones
def a3 = uniqArray.toArray(u3)
// this is: red, GREEN, BLUE because of prefRight
```