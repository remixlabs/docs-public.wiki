(Links: https://github.com/remixlabs/protoquery/wiki/links)

This is an attempt to write up my understanding of the motivation for links and aliases, and where they can be used. It may be useful to others...

## Context

In mix there are two quite different objects you can work with: data and cells. Cells can hold data, but more importantly, cells express a spreadsheet dependence. A cell's value can be a function of other cells, and when its dependencies change, it changes.

Expressions involving cells are special, because they are inherently cell-valued:

```
[1] > cell x = 1
x : data
[1] > cell y = x + 1
y : data
[1] > def z = x + 1
.:1:9 (to 1:10): Type error: cell inaccessible here: x
[1] > def f = (a -> a + x)
.:1:19 (to 1:20): Type error: cell inaccessible here: x
```

`x + 1` here only makes sense as the value of another cell; you can't use it in a `def` expression as the value of a variable, even a function.

## Links: using a cell as a regular variable

Sometimes, though, we want to work with a cell in the abstract -- that is, we want to work with a cell without creating a new cell or spreadsheet dependency. For example, the meaning of the function `f` above doesn't actually depend on the _value_ of the cell `x`, just that it's a cell.

```
[1] > def link_adder = ((lnk, n) -> contents(lnk) + n)
link_adder : link(data)[in] -> data -> data
[1] > var cell i = 1
i : data
[1] > let plusi = link_adder(link(i)); plusi(5)
6
```

Here, `link_adder` is defining a function that depends on a cell (at evaluation time), but isn't creating any new cells or spreadsheet logic.

A "real world" example might be a module with some configuration data in an `in cell`, and some helper functions to update some other data based on the config. Suppose we want a function like:

```
[1] > var cell config = {style: "yellow"}
[1] > def add_default_style(view) = if (view.style?) view else view + {style: config.style}
.:1:86 (to 1:98): Type error: cell inaccessible here: config
```

We're not trying to create a new spreadsheet cell, just a function that depends on `config`. With a link we can do it:

```
[1] > def add_default_style(view) = ((config_lnk, view) -> if (view.style?) view else view + {style: contents(config_lnk).style})
add_default_style : link(data)<var> -> data -> data
[1] > let with_style = add_style(link(config)) in with_style({label: "hello world"})
{ "style": "yellow", "label": "hello world" }
```

### But still can't use in a def

I'm not quite sure why, but you still can't really use links in a `def` expression because there's no way to create one without referring to a cell:

```
[1] > def link_adder = ((lnk, n) -> contents(lnk) + n)
link_adder : link(data)<var> -> data -> data
[1] > var cell i = 1
i : data
[1] > def iplus1 = link_adder(link(i), 1)
.:1:25 (to 1:32): Type error: cells inaccessible here
[1] > def icontents = contents(link(i))
.:1:26 (to 1:33): Type error: cells inaccessible here
```

It seems to me like `link(c)` should be okay in a `def`, but perhaps I'm missing something.

## Modules

More interesting applications of links are to be found in modules.

### Aliases: direct access to module cells

Cells inside of modules normally aren't accessible by importing code, but links/aliases give a way around this:

```
module M
var cell x = 1
cell y = x + 1
module end
...
[1] > import X
[1] > var cell link(myx) = link(X.x)
myx : data
[1] > cell link(myy) = link(X.y)
myy : data
[1] > cell yout = myy
yout = 2
yout : data
[1] > myx = 41
yout = 42
```

Here, the double link syntax is "undoing" the link on the RHS and making, eg, `myx` an _alias_ of `X.x`. An alias is just another name for the same cell, and reads/writes/functions work exactly as if you were working with the original cell.

Aliases let you give cells in a module a local name. They also provide an explicit work-around to the restriction that module cells aren't normally accessible, though perhaps this restriction should be relaxed.

Note that while aliases use the link keyword in their syntax, and are implemented in terms of links underneath the hood (?), they're really a separate concept, and could exist without links.

### Link parameters to modules

Here, though, is a novel behavior you can only get with links -- modules with link parameters.

Recall that you can parametrize modules with data:

```
module M(x:data)
cell y = x + 1
module end
...
[1] > import M
M : number -> module M
[1] > def m1 = M(1)
m1 : module M
[1] > cell link(myy) = link(m1.y)
myy : data
[1] > cell yout = myy
yout = 2
yout : data
```

You can use a cell for that data, which makes the module itself cell-valued!

```
[1] > var cell i = 10
i : data
[1] > def mi = M(i)
.:1:11 (to 1:14): Type error: cell inaccessible here: i
[1] > cell mi = M(i)
m10 : module M
[1] > cell link(my_yi) = link(mi.y)
my_yi : data
[1] > cell yi_out = my_yi
yi_out = 11
yi_out : data
```

So you can create a cell to hold the module, and then work with its "sub cells" as before.

But note! If you update the input cell, that creates a new `mi` cell value, which is to say, a new sub-spreadsheet, every time, which breaks the links!

```
[1] > i = 100
100
[1] > my_yi
11
[1] > yi_out
11
```

You'd have to redefine the link to get the new value:

```
[1] > cell link(my_yi) = link(mi.y)
yi_out = 101
my_yi : data
```

There's a better way to parametrize a module with a mutable value: use a link!

```
module M(x:link(data)[in])
var cell link(x_local) = x
cell y = x_local + 1
module end
...
[1] > var cell x = 1
x : data
[1] > cell link(myy) = link(M(link(x)).y)
myy : data
[1] > cell yout = myy
yout = 2
yout : data
[1] > x = 10
yout = 11
10
```

Here, we pass a link into the module, which means rather than being tied to the cell's value, a module we instantiate is tied to the cell _itself_, and doesn't update if the cell's value changes.

We can get spreadsheet linkage from the input cell to local cells, though, by using an alias. Here we alias `x_local` to the cell linked by the `x` input parameter.

### Why bother?

Why bother using a link parameter to a module? Couldn't we just use an alias to write to a module's in cells directly? Indeed, this works:

```
module M
var cell x = 1
cell y = x + 1
module end
...
import M
var cell link(x) = link(M.x)
private cell link(y) = link(M.y)
cell yout = y
x = 10
```

This works, but a) touches the modules internals rather than its "exposed" API, which you might think of as its parameters and out cell(s), and b) doesn't let you connect multiple components to the same cell.

#### Connecting components with a shared link

As an example of why you might care about (b), consider a pair of controller components that control a single value. Perhaps a slider and a text field that each control a particular numerical setting. Imagine we want moving/editing one to affect the other. If we rely on in cells internal to each controller, there's no way to make this connection. (That is, given two in cells, there's no way to say "tie these cells together so changing one changes the other".)

But we _can_ make this work via link parameters:

```
module Slider(val:link(data)<var>)
var cell link(val_local) = val
cell view = ... # logic to display/set val_local
module end

module TextField(val:link(data)<var>)
var cell link(val_local) = val
cell view = ... # logic to display/set val_local
module end

# client code
import Slider
import TextField
var cell some_val = 0
cell link(slider_view) = link(Slider(some_val))
cell link(text_view) = link(TextField(some_val))
# now you have two views that both edit some_val
```