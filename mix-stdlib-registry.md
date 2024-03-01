# Standard library - `registry` (experimental)

```
module registry
  type key
  def add : any -> key
  def addOnce : any -> key        // since PR#1012
  def find : key -> option(any)
module end
```

## Example 1: identifying functions by name in the current session

The `registry` stores arbitrary case values, and permits quick lookup by name. Using the registry is a bit tricky. The following snippet gives an idea: We want to put the function `f1` (actually `string.uppercase`) into the registry and then read it back as `f2`:

```
> import registry
registry : module type registry
> import string
string : module type string
> def f1 = string.uppercase
f1 : string -> string
> case stringMapper(string -> string)
> def m1 = stringMapper(f1)
m1 : stringMapper(string -> string)
> case uppercaseStored(stringMapper(string->string))
> def s1 = uppercaseStored(m1)
s1 : uppercaseStored(stringMapper(string -> string))
> def k1 = registry.add(s1)
k1 : registry.casekey(string)
> k1
$value : registry.casekey(string)
$value = registry.casekey ("uppercaseStored")
> def x2 = registry.find(k1)
x2 : option(any)
> def f2 = x2 |> type(any) |> (some(stringMapper(f)) -> f | _ -> fail("not found"))
f2 : string -> string
> f2("abc")
$value : string
"ABC"
```

The core of the technique is to define a case type `uppercaseStored(x)` for each value to store. When storing such value in the registry, you get a key `k1`. When you look up by key, you get the *parameter* `x` back.

The snippet follows the following recipe:
 - define a case type for the type of value you want to store - here `stringMapper` for storing functions `string -> string`
 - define a case type for the concrete value (usually function) to store - here `uppercaseStored`
 - add values of the second case type to the registry and get keys back

Regarding the lookup:
 - found keys need to matched against the first case type
 - knowledge of the second case type is not needed! If you e.g. also store a second function as `lowercaseStored` the same lookup can be used to get it back

The role of the first case type is to tag the type of the value to store.

The role of the second case type is to give the functions a name.

## Example 2: a number generator for the whole session

Every time `next()` is called a new number of the sequence is returned:
```
case gentype(stream(number))
case genstored(A)

private def key = registry.addOnce(genstored(gentype(stream.enumUnbound())))

def next : null -> number
def next() =
  registry.find(key)
  |> type(any)
  |> ( some(gentype(s)) ->
         stream.first(s)
     | _ ->
         fail("counter.next")
     )
```