# Links

Implemented in: https://github.com/remixlabs/protoquery/pull/85

The name of a spreadsheet cell is called a link (into the spreadsheet). Links are values and can be passed around. 

## Creating link values

The special form `link(cellname)` can be used for this:

```
[1] > var cell p = 10
p : number
[1] > cell name_of_p = link(p)
name_of_p : link(data)<var>
```

Now `name_of_p` is set to a special value that contains a reference to the spreadsheet and that contains the name of the linked cell (i.e. "p"). It is very important that links are first-class values that can be passed around, also into and out of functions.

If the cell `p` is in an imported module `M`, you can also use the syntax `link(M.p)`.

The type of links is denoted as `link(T)` when `T` is the type of the underlying cell. If the link points to an `var` cell, the type is extended by an attribute: `link(T)<var>`.

Since PR#955 there is also a simple way of creating a link from an expression:
```
> def p = newConstCell(10)
p : link(number)
> def q = newVarCell(10)
q : link(number)<var>
```

## Using link values

There is a new kind of definition that imports any link into the current context, and makes it available under a local identifier as if it was a locally defined cell. Continuing the example:

```
[1] > alias u = name_of_p
u : number
```

Now, `u` and `p` can be used interchangeably to reference the cell. Assignments to either name modify the same cell. Dependencies on either name are taken into account for propagating updates through the spreadsheet. For example:

```
[1] > cell p_follower = p*2
p_follower = 20
p_follower : data
[1] > cell u_follower = u*3
u_follower = 30
u_follower : data
[1] > p = 5
p_follower = 10
u_follower = 15
5
[1] > u = 8
p_follower = 16
u_follower = 24
8
```

Typically you create the link and the alias on the same line:

```
alias u = link(p)           // both in one
alias u = p                 // the same even shorter!
```

In this case you can even omit `link` because it is already clear from the context that only a link to `p` can be meant. Omitting `link` is generally allowed wherever there is enough context information.

## Links and aliases

There is certainly some confusion why links and aliases are needed, and why links and aliases are different things. A link is best imagined as the name or the storage location of a cell. We distinguish this from the value of a cell. Normally, when we write `p` we mean the value of `p`, which can be different every time we are looking at it, because the spreadsheet could have been updated, and new values were propagated to `p`. The link of `p`, however, does not change when the spreadsheet is updated - because the name of the cell does not change nor the location where it is stored. So, `link(p)` remains the same even after the spreadsheet is updated.

Now, what we want to achieve is a way how to modify the structure of the spreadsheet. Normally, when we define a cell like
```
cell rows = [ row1, row2 ]
```
we describe both the structure (i.e. `rows` is dependent on `row1` and `row2`), and how the values are computed (i.e. `rows` is an array containing the values from the two other cells). The point is now that both levels are connected in this definition. What we get now with links is that we can talk about the structure without having to talk about the values. Some noteworthy properties of links:

 - `link(p)` does not give you the value like `p` but the (abstract) name/location of the cell
 - links can be passed around like other values (which is crucial to pass module boundaries)
 - `link(p)` is still the same even when the value of `p` is updated - links live outside the dependency graph
 - when using `link(p)` in some other cell, there is no direct way of adding the linked cell to the list of dependencies (in other words, using `link(p)` in a cell expression doesn't make it dependent on `p`)

Now, what is an alias? With links we switched to a structural language and can name cells that are defined anywhere. However, the question is how to get back to the level of values and data flow. How can I say that I access the value referenced by a link, and how do I make further cells dependent on the link? The alias essentially switches back to the normal way of defining spreadsheets. After flying we need to land. The alias gives the link a local name that works very much the same as a cell. After saying `alias u = name_of_p` the variable `u` again means the value of the aliased cell, not its name. Also, I can define further cells that use `u` in exactly the same way as if it was a normal cell.

Note that `cell u2 = name_of_p` wouldn't do the same. Here, `u2` would still be a link value, put into a cell.

Also note that aliasing makes the alias and the linked cell completely interchangeable. When I set the alias to a value, the linked cell is also set (because it is actually the same thing), and vice versa. Also, the dependency chain is physically the same - when I add a dependent cell to either the alias or the linked cell, the cell is also a dependent on the other side.

## Linking into modules

The spreadsheet of a module is normally inaccessible from the outside. By using links we can change this. For example, this module defines some cells and an action closure for mutation:

```
module M
  var cell x = 0
  cell y = x+1
  def act = action { x = x+1 }
module end
```

Now, we link an outer cell to `M.y` and invoke the action closure:

```
[1] > import M
M : module M
[1] > alias z = M.y           // make z an alias of M.y
z : number
[1] > cell print = z
print = 1
print : number
[1] > M.act
{
  "name": "M.$closure_c531_0",
  "env": "$cloenv_1",
  "_rmx_version": "0.0",
  "_rmx_type": "msg_view_invoke"
}
[1] > #invoke M.$closure_c531_0 "$cloenv_1" null
print = 2
```

Note that we still cannot look directly into modules. `M.x` is still an error:

```
[1] > def x = M.x
.:1:1 (to 1:4): Type error: accessing cells is only allowed inside link(...)
```

## Modules with parameters

When a module has parameters, we consider it as a function that creates the spreadsheet cells defined in the body of the module. When a module is instantiated ( = all parameters are passed) the cells are created. When it is instantiated several times, several instances of the same cells are created. By using links this feature is now observable:

```
module M(x0:number)
  var cell x = x0
  cell y = x+1
  def act = action { x = x+1 }
module end
```

Now, let's use this module several times:

```
[1] > import M
M : number -> module M
[1] > def M1 = M(3)
M1 : module M
[1] > def M2 = M(5)
M2 : module M
[1] > alias z1 = M1.y
z1 : number
[1] > alias z2 = M2.y
z2 : number
[1] > cell print1 = z1
print1 = 4
print1 : number
[1] > cell print2 = z2
print2 = 6
print2 : number
[1] > M1.action
{
  "name": "M.$closure_6c5d_0",
  "env": "$cloenv_1",
  "_rmx_version": "0.0",
  "_rmx_type": "msg_view_invoke"
}
[1] > #invoke M.$closure_6c5d_0 "$cloenv_1" null
print1 = 5
```

As you see the two instances of the module are independent of each other. The cells are differently initialized, and the action closure only influences the `M1` instance.

The thing to remember is: Whenever you call a function like `M` that results in a module value, an independent instance of the included spreadsheet is created.

Note that linking does not creates dependencies to other cells in addition to the cells that are linked. For example, consider

```
var cell z = 8
alias zz = M(z).y
```

This links `zz` with `y`. However, there is also an occurrence of `z`. The link isn't created again when the value of `z` changes. It is only the value of `z` at the time of definition that matters. There is an experimental feature (`dependent_link`) allowing this (see below).

## Passing links to modules

So far we connected the output of a module to a cell of the surrounding sheet so that data can flow out of the scope of the module. The question is whether we can also do the opposite: Connect the input of a module so that data can flow into a module. If we accomplish this, modules can abstract parts of sheets that represent subgraphs, and such a subgraph would have a couple of inputs and a couple of outputs, and data would only flow over links to and from the subgraph. Such an abstraction is fairly valuable, because it can be used to build bigger spreadsheets from smaller building blocks that are spreadsheets themselves.

The idea is to pass links to modules via parameters, and to create cell aliases this way:

```
module M(l:link(data)<var>)
  alias p = l
  cell q = { label: "This value of p is: ", value: p, "action": action(x) { p = x } }
module end
```

Here, `p` is an input, and `q` an output of the sheet. Now, let's integrate into a caller:

```
[1] > import M
M : link(data)<var> -> module M
[1] > var cell p1 = 42
p1 : number
[1] > alias q1 = M(link(p1)).q      // abbreviated version: alias q1 = M(p1).q
q1 : data
[1] > cell print1 = q1
print1 = {
  "value": 42,
  "label": "This value of p is: ",
  "action": {
    "name": "M.$closure_d2a1_0",
    "env": "$cloenv_1",
    "_rmx_version": "0.0",
    "_rmx_type": "msg_view_invoke"
  }
}
print1 : data
```

So, with `link(p1)` we get the name of `p1`, and `M(link(p1))` instantiates the module with this name as parameter. Remember that when `l` has the value `link(p1)` the definition of `p` reads: `alias p = link(p1)`. Because of this, `p` becomes an alias of `p1`.

Note that also in this case, the explicit `link` invocation can usually be omitted for brevity. `M(p1).q` is as good as `M(link(p1)).q`.

Let's invoke the closure:

```
[1] > #invoke M.$closure_d2a1_0 "$cloenv_1" 7
print1 = {
  "value": 7,
  "label": "This value of p is: ",
  "action": {
    "name": "M.$closure_d2a1_0",
    "env": "$cloenv_2",
    "_rmx_version": "0.0",
    "_rmx_type": "msg_view_invoke"
  }
}
```

It is easy to imagine that you can pass several input links to connect several inputs. But how to connect several outputs? It looks like as if you could only return one link with output data from a module.

Actually, we already did that. We just need to split the instantiation of the module and the cell linking up into several statements:

```
[1] > cell m = M(p1)
m : module M
[1] > alias q2 = m.q
q2 : data
// now create more links to m.*
```

**Possible simplification:** There is an idea for an alternate way of connecting in cells of modules, described here: https://github.com/remixlabs/protoquery/issues/92

## Assigning to links

Links to "var" cells can be used on the left-hand side of assignments (inside actions):

```
[1] > def make_action = (lnk -> action(x) { lnk = x })
make_action : link(data)<var> -> data
[1] > var cell x = 0
x : number
[1] > make_action(link(x))
{
  "name": "$closure_4db5_0",
  "env": "$cloenv_1",
  "_rmx_version": "0.0",
  "_rmx_type": "msg_view_invoke"
}
[1] > #invoke $closure_4db5_0 "$cloenv_1" 42
[1] > x
42
```

Note that such assignments are normally only possible directly within action closures. If done in a `def` you normally get the error that "cells are not mutable in this context". This is fixable by passing an `appstate` to the function. This proves that the call is rooted in an action closure. For example:

```
[1] > def set_link = ((lnk, x) -> do { lnk = x })
.:1:29 (to 1:37): Type error: cells are not mutable in this context
[1] > def set_link : appstate -> _ -> _ -> _ = ((appstate, lnk, x) -> do { lnk = x })
set_link : appstate -> link(A)<var> -> A -> data
[1] > def make_action = (lnk -> action(x) { set_link(_, lnk, x) } )
make_action : link(data)<var> -> data
[1] > var cell x = 0
x : data
[1] > make_action(link(x))
{
  "name": "$closure_7ec1_0",
  "env": "$cloenv_1",
  "_rmx_version": "0.0",
  "_rmx_type": "msg_view_invoke"
}
[1] > #invoke $closure_7ec1_0 "$cloenv_1" 42
[1] > x
42
```

Further remarks:
 - You can also read the value of the linked cell with the `contents` special form, e.g. `contents(link(x))` would get the value of `x` back (as if you only wrote "`x`")
 - Calling `link` doesn't create a dependency to the linked cell, because the name of the linked cell does not change when the contents of the cell changes. This allows it to look up the value of cells without adding a dependency, like `cell y = contents(link(x))`. Here, `y` is not updated when `x` is mutated. This might sometimes be useful.

## Passing links to the UI

For links to "var" cells there is the special function `inCellName` which returns the internal name of the backing cell. This can be used by the UI to pass values back, e.g. captured camera pictures:

```
var cell picture = null
...

cell view =
  ...
  { "_rmx_type": "msg_camera_capture",
    "name": inCellName(link(picture))
  }
  ...
```

## Experimental: recomputed links

As already mentioned, linking cells is only done once and the link is not changed when another "ingredient" of the link is updated. For an example, let's use the module `M` in the version of

```
module M(x0:data)
  var cell x = x0
  cell y = x+1
  def act = action { x = x+1 }
module end
```

Now:

```
[1] > import M
M : data -> module M
[1] > var cell z = 8
z : data
[1] > alias zz = M(z).y
zz : data
[1] > zz
9
[1] > z = 20
20
[1] > zz
9                    // zz is not updated!
```

This is intentional. While it is possible to consider this dependency on `zz` automatically in the implementation of the spreadsheets, there is the problem that it is often more complicated than this in practice. In particular, we want to have more control what triggers the recomputation of the link. For instance, imagine that `zz` is in reality an array of rows. Often, we do not want to recompute the link unconditionally, but only when this array is changed in a certain way (because recomputation means to instantiate the module again, usually with the consequence that all UI elements are created again), like that the length changes, or that there are rows with different IDs.

The special form `dependentLink` tackles this problem area. It takes two parameters: The first is a function creating the link. The second is an arbitrary value, and only when this value changes, the link is created again:

```
[1] > alias zz2 = dependentLink(_ -> M(z).y,  _ -> floor(z % 5))
zz2 : data
[1] > zz2
21
[1] > z = 21
21
[1] > zz2
22
[1] > z = 31
31
[1] > zz2
22
```

Because the second function is `_ -> floor(z % 5)` we generally have a dependency to `z` now, but it is only in effect when this formula changes its value. A change from `z=20` to `z=21` counts, but the second change to `z=31` does not (same number when taken modulo 5).

## Experimental: pulling arrays of cells into a single cell

Imagine you have an array of modules, and every module (which could e.g. implement a UI component) defines some cell, and we want to define another cell that is the array of these values:

```
module M(rows_lnk:link(data)<var>, k:data)
  alias rows = rows_lnk
  cell view = "Name: " + rows[k].first_name + " " + rows[k].last_name
module end

import M
var cell rows = [ { id:1, first_name:"Vijay", last_name:"C" }, { id:2, first_name:"John", last_name:"D" }]
cell view = ???
```

There is a special form `mapLinkArray` helping with this:
```
   mapLinkArray : (data -> data -> link(data)) -> data -> link(data)
// mapLinkArray : (int -> T -> link(T)) -> array(T) -> link(array(T)) // if we had better type system
```

The idea is that it takes an array like `rows`, applies a function to it like `array.map` would do, but instead of returning the mapped array it returns a link to a cell with the mapped array.

```
[1] > alias view = mapLinkArray((k, _) -> M(rows, k).view, rows)
view : data
[1] > view
[ "Name: Vijay C", "Name: John D" ]
```

Now, `view` is updated when the `rows` array changes. Note, however, that this function does not create the links again when the rows change. Because of this, this example runs into a runtime error when the length of the `rows` array is increased. (Combine with `dependent_link` to resolve.)

## Limitations

**No links between views:** it is not possible to pass links to new views as push parameter. Views are top-level modules and always start a fresh spreadsheet, and cannot integrate cells from a completely different environment.