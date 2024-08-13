# Standard library - `array`

```
module array
  // Basics:
  def empty : array(S)                           // since PR#379
  def singleton : S -> array(S)                  // since PR#379
  def length : array(S) -> number
  def get : number -> array(S) -> S
  def safeGet : number -> data -> data           // since PR#379
  def set : number -> S -> array(S) -> array(S)  // since PR#379
  def add : array(S) -> array(S) -> array(S)     // since PR#379
  // Mapping and filtering:
  def map : (S -> T) -> array(S) -> array(T)
  def map2 : (S -> T -> U) -> array(S) -> array(T) -> array(U)                  // since PR#769
  def indexedMap : (number -> S -> T) -> array(S) -> array(T)
  def indexedMap2 : (number -> S -> T -> U) -> array(S) -> array(T) -> array(U) // since PR#769
  def indexOnlyMap : (number -> T) -> array(S) -> array(T)
  def flatMap : (S -> array(T)) -> array(S) -> array(T)
  def flatten : array(array(T)) -> array(T)                                     // since PR#769
  def zip : array(S) -> array(T) -> array([S,T])                                // since PR#769
  def partition : (S -> bool) -> array(A) -> [array(A), array(A)]               // since PR#1822
  def filter : (S -> bool) -> array(S) -> array(S)
  def indexedFilter : (number -> S -> bool) -> array(S) -> array(S)             // since PR#1822
  def deduplicateKeepFirst : (S -> string) -> array(S) -> array(S)              // since PR#775
  def deduplicateKeepLast : (S -> string) -> array(S) -> array(S)               // since PR#775
  // Reducing:
  def reduce : (S -> T -> T) -> T -> array(S) -> T
  def reduceRight : (S -> T -> T) -> T -> array(S) -> T
  def indexedReduce : (number -> S -> T -> T) -> T -> array(S) -> T
  def indexedReduceRight : (S -> T -> T) -> T -> array(S) -> T
  // Result chaining:
  def andThen : (T -> result(S, U)) ->   // since PR1353
                result(S, array(T)) ->
                result(S, array(U))
  // min/max reductions:
  def minIndex : array(S) -> number               // since PR#695
  def minValue : array(S) -> S                    // since PR#695
  def minIndexBy : (S -> T) -> array(S) -> number // since PR#695
  def minValueBy : (S -> T) -> array(S) -> S      // since PR#695
  def maxIndex : array(S) -> number               // since PR#695
  def maxValue : array(S) -> S                    // since PR#695
  def maxIndexBy : (S -> T) -> array(S) -> number // since PR#695
  def maxValueBy : (S -> T) -> array(S) -> S      // since PR#695
  // Construction:
  def initialize : number -> (number -> S) -> array(S)
  def enumerate : number -> array(number)
  def keys : array(S) -> array(number)
  def rev : array(S) -> array(S)
  // Streaming:
  def indexRange : array(S) -> number*
  def indexRangeRev : array(S) -> number*    // since PR#379
  def valueRange : array(S) -> S*
  def valueRangeRev : array(S) -> S*         // since PR#379
  // Other iterations:
  def iter : (S -> null) -> array(S) -> null
  def exists : (S -> bool) -> array(S) -> bool
  def forAll : (S -> bool) -> array(S) -> bool               // since PR#1822
  def find : (S -> bool) -> array(S) -> S                    // since PR#379
  def findIndex : (data -> bool) -> data -> number           // since PR#379
  def findMapped : (data -> T) -> data -> T                  // since PR#379
  def findIndexMapped : (number -> data -> T) -> data -> T   // since PR#379
  // Queries on arrays:
  def contains : S -> array(S) -> bool
  def featuresOne : array(S) -> array(S) -> bool             // since PR#811
  def featuresAll : array(S) -> array(S) -> bool             // since PR#811
  // Special elements, slicing:
  def first : array(S) -> S
  def firstWithDefault : S -> array(S) -> S
  def last : array(S) -> S
  def lastWithDefault : S -> array(S) -> S
  def skip : array(S) -> array(S)
  def skipn : number -> array(S) -> array(S)
  def firstn : number -> array(S) -> array(S)
  def lastn : number -> array(S) -> array(S)
  // Sort and merge:
  def grouped : (S -> data) -> array(S) -> array(array(S))
  def merge : (S -> data) -> (S -> data) -> array(S) -> array(S) -> array(S)
  def sort : (S -> data) -> array(S) -> array(S)
  def sort_ci : (S -> string) -> array(S) -> array(S)                            // since PR#1821
  def dirSort : bool -> (S -> data) -> array(S) -> array(S)                      // since PR#769
  def dirSort_ci : bool -> (S -> string) -> array(S) -> array(S)                 // since PR#1821
  def sortBy : (A -> A -> bool) -> array(A) -> array(A)                          // since PR#1821
  def sortLike : string -> array(string) -> array(map(data)) -> array(map(data)) // since PR1715
  // Relations
  def innerJoin : (S -> string) -> array(S) ->
                  (T -> string) -> array(T) -> (S -> T -> U) -> array(U)  // since PR#769
  // Conversions:
  def toStream : array(S) -> stream(S)
  def toStreamPairs : array(S) -> stream([number, S]) 
module end
```

## `dataArray`

There is also the module `dataArray` which is identical to `array` except that it is limited to `array(data)`.

## Basics

```
  def empty : array(S)                            // since PR#379
  def singleton : S -> array(S)                  // since PR#379
  def length : array(S) -> number
  def get : number -> array(S) -> S
  def safeGet : number -> data -> data           // since PR#379
  def set : number -> S -> array(S) -> array(S)  // since PR#379
  def add : array(S) -> array(S) -> array(S)     // since PR#379
```

`empty` is the empty array (same as `[]`).

`singleton(x)` is the array with the single element `x` (same as `[x]`).

The `length` function returns the number of array elements.

The `get` function returns the k-th element, where `0 <= k < length(a)`. Another notation is `a[k]`. Accesses outside the valid range for `k` result in a runtime error.

The `safeGet` function returns `undefined` if the array access is impossible (instead of the runtime error). (Since PR#379.)

The `set` function returns a new array where the given index is changed to the given value.

The `add` function concatenates two arrays and returns the sum.

Array literals have the notation: `[x0, x1, x2, ...]`.

Updating arrays: In functional context, the `with` notation constructs a new array where the given index is changed to antoher value: `update(a with [k] = v)`.

In imperative pieces of code, you can also declare a mutable variable, and update the array contents:
```
def changeIt(a) {
  var b = a;
  b[1] = 42;     // assignment only valid for "var" variables
  return b
}
```

The addition can be used to concatenate arrays: `[1,2] + [3,4]` returns `[1,2,3,4]`.

### `null`

(Since PR#338.)

The simple observers `array.length` and `array.keys` treat `null` like an empty array. This doesn't extend to any iterations, though.

### `undefined`

(Since PR#338.)

The simple observers `array.length` and `array.keys` bubble `undefined` up (i.e. the result is undefined for an undefined input). All other operations signal an error when they see `undefined`.

## Mapping and filtering

```
  def map : (S -> T) -> array(S) -> array(T)
  def map2 : (S -> T -> U) -> array(S) -> array(T) -> array(U)                  // since PR#769
  def indexedMap : (number -> S -> T) -> array(S) -> array(T)
  def indexedMap2 : (number -> S -> T -> U) -> array(S) -> array(T) -> array(U) // since PR#769
  def indexOnlyMap : (number -> T) -> array(S) -> array(T)
  def flatMap : (S -> array(T)) -> array(S) -> array(T)
  def flatten : array(array(T)) -> array(T)                                     // since PR#769
  def zip : array(S) -> array(T) -> array([S,T])                                // since PR#769
  def partition : (S -> bool) -> array(A) -> [array(A), array(A)]               // since PR#1822
  def filter : (S -> bool) -> array(S) -> array(S)
  def indexedFilter : (number -> S -> bool) -> array(S) -> array(S)             // since PR#1822
  def deduplicateKeepFirst : (S -> string) -> array(S) -> array(S)              // since PR#775
  def deduplicateKeepLast : (S -> string) -> array(S) -> array(S)               // since PR#775
```

`map` returns a new array where the elements are mapped by calling the argument function. Example:
```
let x = array.map(k -> k+1, [1,2,3])       // returns [2,3,4]
```

`map2` returns a new array from two inputs where the elements are mapped by calling the argument function. The two input arrays must have the same length. Example:
```
let x = array.map2((x,y) -> x+y, [1,2,3], [4,5,6])       // returns [5,7,9]
```

`indexedMap` additionally also passes the index of the elements (`0 <= k < length(a)`).

`indexedMap2` is the same for two inputs (like `map2`).

`indexOnlyMap` only passes the index but not the value of the element.

`flatMap` concatenates the arrays returned by the argument function, e.g.
```
def sample =
  (a -> array.flatMap(x -> [x,x], a))
```
Now, `sample([1,2])` returns `[1,1,2,2]`.

`flatten` eliminates one nesting level of an array of arrays, e.g.
```
array.flatten([[1,2],[],[3,4,5]])
```
returns `[1,2,3,4,5]`.

`zip` returns an array of tuples, where the left elements of the tuples come from the first input array and the right elements from the second input array. Both inputs must have the same lengths. Example:
```
array.zip([1,2,3], ["a","b","c"])     // returns [[1,"a"],[2,"b"],[3,"c"]]
```

`partition` splits an input array into two output arrays, the left and the right output. There is also a function, and if the function returns `true` for an element of the input, the element is put into the left output, and otherwise into the right output. The relative order of the elements is kept as-is. Example:
```
array.partition(x -> x % 2 == 0, [ 11, 30, 15, 20, 0 ])  // returns [[30,20,0],[11,15]]
```

`filter` returns a new array that only contains the elements of the input array where the argument function returns `true`, for example:
```
array.filter(x -> string.length(x) == 3, [ "a", "abc", "def", "ghij" ])
  // returns [ "abc", "def" ]
```

`indexedFilter` is a variant of `filter` that also passes the index of the element `x` to the callback function.

`deduplicateKeepFirst` and `deduplicateKeepLast` remove duplicate elements from an array. A "duplicate" is here an array element where a projection returns the same string as a previous or later element. `deduplicateKeepFirst` leaves then the first element in the array and removes the other ones, whereas `deduplicateKeepLast` leaves the last element and removes the preceding ones. For example:
```
let obj1 = { name:"Paul", age: 34 };
let obj2 = { name:"Ethan", age: 67 };
let obj3 = { name:"Tom", age: 34 };
let l = [ obj1, obj2, obj3 ];
array.deduplicateKeepLast(obj -> "" + obj.age, l)
  // returns [ obj2, obj3 ]
```

## Reducing

```
  def reduce : (S -> T -> T) -> T -> array(S) -> T
  def reduceRight : (S -> T -> T) -> T -> array(S) -> T
  def indexedReduce : (number -> S -> T -> T) -> T -> array(S) -> T
  def indexedReduceRight : (S -> T -> T) -> T -> array(S) -> T
```

* `reduce` iterates over the array from left to right and applies a reduction function `f` at every step:

  ```
    reduce(f,acc0,[x0,x1,x2,...,xLast])
  = f(xLast, ... f(x2, f(x1, f(x0,acc0))) ...)
  ```

  The function `f` is supplied with the current array element as well the intermediate result of the reduction process, the *accumulator*. The initial value of the accumulator is `acc0`. In particular, applying `reduce` to an empty array yields `acc0`:

  ```
    reduce(f,acc0,[])
  = acc0
  ```

  Applying `reduce` to a three-element array, for example, computes:

  ```
    reduce (f, acc0, [0,1,2])
  = f(2, f(1, f(0, acc0)))
  ```

* `reduceRight` is almost identical but iterates from right to left computing

  ```
  reduceRight(f,accLast,[x0,x1,x2,...,xLast]) =
    f(x0, f(x1, f(x2, ... f(xLast,accLast) ...)))
  ```

* The variants `indexedReduce` and `indexedReduceRight` additionally pass the array index to the function `f`.

### Examples

* Sum of an array of numbers

  A typical use-case for `reduce` is summing over an array of numbers. The sum of an empty array should be `0` so that's our initial accumulator value, `acc0`. At each iteration, we then add the current array element `x` to the intermediate result `sum`:

  ```
  def array_sum(xs) =
    array.reduce ((x, sum) -> x + sum, 0, xs)
  ```

  Applied to `[0,1,2]` this computes:

  ```
    array_sum([0,1,2]) 
  = reduce((x, sum) -> x + sum, 0, [0,1,2])
  = (2 + (1 + (0 + 0))
  = 3
  ```


* Concatenating an array of strings

  Given an array of strings `xs`, we would like to create one long string consisting of the concatenation of all the array elements. This is very similar to the previous example: the initial value is now the empty string and the reduction step concatenates the current string `x` with the intermediate result `prefix`. Note that the order in which we concatenate matters here!

  ```
  def array_string_concat(xs) =
    array.reduce ((x, prefix) -> prefix + x, "", xs)
  ```


* Collecting a set of values from an array

  Image we maintain a contact list as an array of `person` records, where each `person` has a `name` and optionally an `email` address. Some people might share an email address. To email the entire contact list, we need a set of email addresses. If the contact list is empty, there is nobody to email so the accumulator should be `set.empty` initially. For each contact `p`, we add their email address to the set `all` of already collected addresses (if it actually exists):

  ```
  (p, all) -> if (p.email?) set.add (p.email, all) else all
  ```

  Putting it all together:

  ```
  import set

  def all_emails (contact_list) =
    array.reduce ((p, all) -> if (p.email?) set.add (p.email, all) else all,
                  set.empty,
                  contact_list)
  ```
  
  To see this function in action, we supply a concrete contact list
  
  ```
  def contact_list =
    [ {name:"Alice", email:"alice@example.com"},
      {name:"Bob"},
      {name:"Carol", email:"shared@example.com"},
      {name:"David", email:"shared@example.com"} ]
  all_emails (contact_list)
  ```

  This returns a set consisting of just "alice@example.com" and "shared@example.com".

## Result chaining
```
  def andThen : (T -> result(S, U)) ->   // since PR1353
                result(S, array(T)) ->
                result(S, array(U))
```

`array.andThen(f,res)`
 - returns `res` when it is already `error`
 - otherwise, maps `f` over the elements of the input array. If `f` returns `error` this is the final result, but if
   an ok value is returned, it is put into the output array 


## Min/max reductions
```
  def minIndex : array(S) -> number               // since PR#695
  def minValue : array(S) -> S                    // since PR#695
  def minIndexBy : (S -> T) -> array(S) -> number // since PR#695
  def minValueBy : (S -> T) -> array(S) -> S      // since PR#695
  def maxIndex : array(S) -> number               // since PR#695
  def maxValue : array(S) -> S                    // since PR#695
  def maxIndexBy : (S -> T) -> array(S) -> number // since PR#695
  def maxValueBy : (S -> T) -> array(S) -> S      // since PR#695
```

These functions iterate over an array, and return either the index of the minimum/maximum, or return the value of the minimum/maximum:
 - `minIndex`: returns the index of the minimum
 - `minValue`: returns the value of the minimum
 - `maxIndex`: returns the index of the maximum
 - `maxValue`: returns the value of the maximum

The variants with a name ending in "By" do not take the minimum/maximum of the array elements directly, but first after mapping the elements with a function.

If several elements have the desired minimum/maximum, the functions returning an index will return the index of the first occurrence.


## Construction

```
  def initialize : number -> (number -> S) -> array(S)
  def enumerate : number -> array(number)
  def keys : array(S) -> array(number)
  def rev : array(S) -> array(S)
```

`initialize` createa an array with `n` elements, and calls the function to get the value for an index. For example, `initialize(5, k -> k*k)` returns `[0, 1, 4, 9, 16]`.

`enumerate` creates an array with `n` elements where the k-th index is set to `k`. For example, `enumerate(5) = [0,1,2,3,4]`.

`keys` returns an array with the indices of the input array, e.g. `keys(["a","b","c"])` returns `[0,1,2]`.

`rev` reverses the order of the elements.

## Streaming

```
  def indexRange : array(S) -> number*
  def indexRangeRev : array(S) -> number*    // since PR#379
  def valueRange : array(S) -> S*
  def valueRangeRev : array(S) -> S*         // since PR#379
```

`indexRange(s)` is the stream of all array indices in ascending order.

`indexRangeRev(s)` is the stream of all array indices in descending order.

`valueRange(s)` is the stream of all array elements in ascending order.

`valueRangeRev(s)` is the stream of all array elements in descending order.

## Other iterations

```
  def iter : (S -> null) -> array(S) -> null
  def exists : (S -> bool) -> array(S) -> bool
  def forAll : (S -> bool) -> array(S) -> bool               // since PR#1822
  def find : (S -> bool) -> array(S) -> S                    // since PR#379
  def findIndex : (data -> bool) -> data -> number           // since PR#379
  def findMapped : (data -> T) -> data -> T                  // since PR#379
  def findIndexMapped : (number -> data -> T) -> data -> T   // since PR#379
```

`iter` iterates over the array from left to right, and calls the function for each element. The result is discarded.

`exists` returns `true` when the function returns `true` for any of the array elements.

`forAll` returns `true` when the function returns `true` for all of the array elements.

`find(f,a)` returns the first element `x` of the array where `f(x)` is true. If there is no such element, `undefined` is returned instead.

`findIndex(f,a)` returns the index `k` of the first element where `f(a[k])` is true. If there is no such index, `undefined` is returned instead.

`findMapped(f,a)` returns the value `y = f(x)` for the first element `x` of the array where `y` is defined. If there is no such value, `undefined` is returned instead.

`findIndexMapped(f,a)` returns the value `y = f(k,x)` for the first index `k` and the element `x = a[k]` of the array where `y` is defined. If there is no such value, `undefined` is returned instead.

## Queries on arrays
```
  def contains : S -> array(S) -> bool
  def featuresOne : array(S) -> array(S) -> bool             // since PR#811
  def featuresAll : array(S) -> array(S) -> bool             // since PR#811
```
(These functions can be used inside `db.filter`.)

`contains` returns `true` when the element is contained in the array.

`featuresOne(a1,a2)` is true when ´a1` and `a2` have an element in common.

`featuresAll(a1,a2)` is true when all elements of `a2` are also elements of `a1` (i.e. `a1` is superset of `a2`).

## Special elements, slicing

```
  def first : array(S) -> S
  def firstWithDefault : S -> array(S) -> S
  def last : array(S) -> S
  def lastWithDefault : S -> array(S) -> S
  def skip : array(S) -> array(S)
  def skipn : number -> array(S) -> array(S)
  def firstn : number -> array(S) -> array(S)
  def lastn : number -> array(S) -> array(S)
```

`first` is the first element of the array (or a runtime error for the empty array).

`firstWithDefault` returns the first element, or if the array is empty, the substitute.

`last` is the last element of the array (or a runtime error for the empty array).

`lastWithDefault` returns the last element, or if the array is empty, the substitute.

`skip` returns a copy of the array without the first. Applied to the empty array, the empty array is returned.

`skipn` returns a copy of the array without the first n elements. If there are less than n elements, the empty array is returned.

`firstn` returns a copy of the array only containing the first n elements. If there are less than n elements, all elements are returned.

`lastn` returns a copy of the array only containing the last n elements. If there are less than n elements, all elements are returned.

## Sort and merge

```
  def grouped : (S -> data) -> array(S) -> array(array(S))
  def merge : (S -> data) -> (S -> data) -> array(S) -> array(S) -> array(S)
  def sort : (S -> data) -> array(S) -> array(S)
  def sort_ci : (S -> string) -> array(S) -> array(S)                            // since PR#1821
  def dirSort : bool -> (S -> data) -> array(S) -> array(S)                      // since PR#769
  def dirSort_ci : bool -> (S -> string) -> array(S) -> array(S)                 // since PR#1821
  def sortBy : (A -> A -> bool) -> array(A) -> array(A)                          // since PR#1821
```

`grouped(f,a)` splits `a` into groups of adjacent similar elements. `x` and `y` are similar when `f(x) == f(y)`. For example, `grouped(string.length, ["a", "b", "ab1", "abcd", "ghfd"])` returns `[["a","b"], ["ab1"], ["abcd","ghfd"]]`.

`merge(pleft,pright,left,right)` merges two arrays `left` and `right` so that when both array are sorted, the result is the sorted merged array. Whether the next element is taken from `left` or `right` depends on the result of `pleft(x_left)` and `pright(x_right)`. If `pleft(x_left) < pright(x_right)`, the element from the left `x_left` is taken. If `pright(x_right) < pleft(x_left)`, the element from the right `x_right` is taken. In case of equality, both elements are taken (in undefined order).

`sort(f,a)` sorts the array by `f` and returns the sorted array.

`sort_ci(f,a)` sort the array by the string result of `f` in a case-insensitive way, and returns the sorted array.

`dirSort(r,f,a)` sorts the array by `f` in ascending or descending direction and returns the sorted array. If `r` is true, it is descending, otherwise ascending.

`dirSort_ci(r,f,a)` is the case-insensitive version.

`sortBy(f,a)` sorts the array `a` by `f` where `f` is the greater-than relation.

`sortLike(key,order,a)` sorts the array `a` like the given array `order`. It is assumed that `a` is an array of maps, and the maps shall be sorted by the value of their elements at `key` in the sense that these values are brought into the given `order`. Example:
```
> array.sortLike("key", ["b", "f", "g", "q", "a" ], [ {"key": "a"}, { "key": "b" }, { "key": "q" }])
$value : array(map(data))
$value = [ { key: "b" }, { key: "q" }, { key: "a" } ]
```

## Relations
```
  def innerJoin : (S -> string) -> array(S) ->
                  (T -> string) -> array(T) -> (S -> T -> U) -> array(U)       // since PR#769
```

The function `innerJoin(kl,sl,kr,sr,proj)` computes the inner join between the array of records `sl` and the array of records `sr`, and returns the projected result. In particular, it relates the rows `xl` from `sl` with the rows `xr` from `sr` where `kl(xl) == kr(xr)` and returns the array of the elements `proj(xl,xr)`.

The functions `kl` and `kr` must returns strings or `undefined`. In the latter case, the row is ignored.

Example: Let's assume we have data about persons and rooms, and want to derive data about which phone extension a person has (which depends on the office):
```
def persons =
  [ { name:"John", room:"101" },
    { name:"Greg", room:"102" },
    { name:"Brenda", room:"102" },    // shares room with Greg
    { name:"Betty", room:"201" }
  ]
def rooms =
  [ { room:"101", extension:"3453" },
    { room:"102", extension:"5612" },
    { room:"103", extension:"0192" }
    // room 201 doesn't have a phone
  ]
```
Now:
```
def person_extension =
  array.innerJoin(person -> person.room |> type(string), persons,
                  room -> room.room |> type(string), rooms,
                  (person,room) -> { name:person.name, extension:room.extension })
```
This would return:
```
[ { name:"John", extension:"3453" },
  { name:"Greg", extension:"5612" },
  { name:"Brenda", extension:"5612" }
]
```
Betty doesn't occur because an inner join implicitly deletes rows without match (we'd need a left outer join for this - TODO).

Note that the `type(string)` annotations are needed because the type system is far too limited to figure out the string type here on its own, but join keys have to be strings.

## Conversions

```
  def toStream : array(S) -> S*
  def toStreamPairs : array(S) -> [number, S]* 
```

`toStream` returns a stream that delivers the elements of the array from left to right.

`toStreamPairs` returns a stream that delivers the pairs `[k, a[k]]` of the array from left to right (where `k` is the index into the array `a`).