# Standard library - `dom` and `domUtil`

```
module dom                  // whole module since PR#781
  type domRepr = dom
  type domProps

  // Property lists
  def propertyEmpty : domProps
  def propertyMap : map(data) -> domProps
  def propertyAdd : domProps -> domProps -> domProps
  def restoreProperties : domProps -> map(data)

  // Create
  def empty : dom
  def createNode : string -> map(data) -> map(data) -> map(data) -> map(data) -> map(data) -> array(dom) -> dom
  def createNodeFromProps : string -> domProps -> domProps -> domProps -> domProps -> domProps -> array(dom) -> dom
  def createCellRef : number -> option(string) -> dom
  def createTree : data -> dom

  // Access
  def children : dom -> array(dom)
  def rmxType : dom -> string
  def props : dom -> domProps
  def style : dom -> domProps
  def events : dom -> domProps

  // Serialize
  def toStream : dom -> number*
  def toArray : dom -> array(number)
  def fromStream : number* -> dom
  def fromArray : array(number) -> dom

  // Helpers
  def isDom : data -> bool
  def toDom : data -> option(dom)
  def isEmpty : data -> bool
  def isNode : data -> bool
  def isCellRef : data -> bool

  // Symbol table
  def symbolNumber : number -> number
  def symbol : data -> number
  def lookup : number -> data
  def emptyControlSymbol : number
  def firstChildControlSymbol : number
  def nextChildControlSymbol : number
  def endChildControlSymbol : number
  def dynamicControlSymbol : number
  def singleCellRefControlSymbol : number
  def arrayCellRefControlSymbol : number
  def numControlSymbols : number
  def numIntegerLiterals : number
  def numReservedSymbols : number
  def symbolOffset : number
  def integerOffset : number
module end
```

```
module domUtil                  // whole module since PR#786
  // Follow references
  def deref : dom -> dom

  // Restore
  def restore : dom -> data
  def restoreIf : bool -> dom -> data
  def restoreArrayIf : bool -> array(dom) -> array(data)
module end
```

## The `dom` data type

The type `dom` is a predefined type, and there are special notations for it.

You can create `dom` values with
```
{ _rmx_type: "dom_group",
  props: { style: { s1: v1, ... },
           events: { e1: u1, ... },
           p1: q1,
           ...
         },
  children: [ ... ]
}:dom
```
which looks a lot like a normal nested object, but because of the `:dom` suffix a `dom` value is created instead. There are a couple of restrictions:
 - On the first level, there can only be `_rmx_type`, `props`, and `children`.
 - The `_rmx_type` must be given as literal string.
 - Inside `props`, the `style` and `events` objects *should* be given literally as shown. The compiler also accepts computed styles and events (e.g. `let style = dom.propetyMap({ ... }); { ..., style:style, ... }:dom`) when the styles and events have type `domProps`. Note that creating `domProps` by calling `dom.propertyMap` involves some cost, and is not as cheap as a literal object.
 - The other keys and values (`s*`, `v*`, `e*`, `u*`, `p*`, `q*` in the above snippet) can be literals or be computed.
 - The children can be either given as literal array using `[ ... ]` notation, or can be factored out, i.e. `let children = ...; { ..., children:children, ... }:dom` is permitted.

If you need to create `dom` values in a more dynamic way there is the helper function `dom.createTree` (see below). Note, however, that `dom.createTree` is a lot slower than the above `dom` literals.

`dom` values are considered as being data, so serialization is possible. Remember, however, that `dom` values include references to the symbol table which is stored with the session. **In particular, you must not transmit `dom` values to other sessions, e.g. sending them to agents or retrieving them from agents!**

## DOM and `sync` cells

A `sync cell` is a special cell that can only contain DOM and whose contents are transmitted to the client via the synchronization protocol (so far enabled). The syntax is
```
sync cell x = ...
```
and the expression on the right-hand side must be of type `dom`.

If a `sync cell` is referenced from another cell (of any type), the DOM of the `sync cell` is not looked up directly, but by a so-called cell reference. Compare:
```
// x2 contains the DOM of x1 directly:
cell x1 = { _rmx_type: "dom_group" }:dom
cell x2 = { _rmx_type: "dom_group", children:[x1] }:dom

// y2 contains only a cell reference to y1:
sync cell y1 = { _rmx_type: "dom_group" }:dom
cell y2 = { _rmx_type: "dom_group", children:[y1] }:dom
```

If you convert here `x2` and `y2` back to a normal object (with `domUtil.restore`) you get:
```
cell x3 = domUtil.restore(x2)
// results in: { _rmx_type:"dom_group", children:[ { _rmx_type: "dom_group" } ] }

cell y3 = domUtil.restore(y2)
// results in: { _rmx_type:"dom_group", children:[ { _rmx_type: "cell", index: <index_of_y2> } ] }
```

and the `index` is the number of the cell `y2` in the array of cells that is stored with the spreadsheet.

## Property lists
```
  def propertyEmpty : domProps
  def propertyMap : map(data) -> domProps
  def propertyAdd : domProps -> domProps -> domProps
  def restoreProperties : domProps -> map(data)
```

Property lists are used for encoding the `props`, `style` and `events` properties of a DOM node.

`propertyEmpty` is the empty property list.

`propertyMap(m)` converts the properties in the map `m` into `domProps`.

`propertyAdd(p1,p2)` adds the properties found in the two lists `p1` and `p2`. The properties in `p2` take precedence if properties are defined in both lists.

`restoreProperties(p)` converts an encoded property list to a map.

Example:
```
let style = dom.propertyMap({color: computeColor(x)});
{_rmx_type:"text", props:{ style:style, value:"some text"}}:dom
```


## Create dynamically
```
  def empty : dom
  def createNode : string -> map(data) -> map(data) -> map(data) -> map(data) -> map(data) -> array(dom) -> dom
  def createNodeFromProps : string -> domProps -> domProps -> domProps -> domProps -> domProps -> array(dom) -> dom
  def createCellRef : number -> option(string) -> dom
  def createTree : data -> dom
```

The value `dom.empty` means a missing DOM value (like `null` in other contexts).

DOM values can be either nodes or references to cells. `dom.createNode` creates a node directly and has a lot of fine-grained control. `dom.createCellRef` creates a cell reference directly (not recommended for users, because you don't know the cell index). There is also `dom.createTree` which converts a whole tree of nodes from a conventional object.

`dom.createNode(rmxType, staticProps, dynProps, staticStyle, dynStyle, events, children)` creates the node with the given `rmxType` and the given props, style and events maps. Note that `props` must not contain `style` and `events` as elements. These objects are passed as separate maps. The protocol distinguishes between static and dynamic props/style maps. The static one is assumed not to be changed, and is put as a whole into the symbol table. The dynamic map is assumed to contain volatile data. If there is a key in both the static and dynamic maps, the latter has precedence. The `events` map is always considered volatile.

`dom.createNodeFromProps` is like `createNode` but takes encoded property lists instead of maps.

`dom.createTree(data)` creates a node or cell reference from the given conventional object, e.g.
```
dom.createTree({_rmx_type: "dom_text", props:{ value: "hello" }})
```
The object can also include `children` which are then recursively converted to `dom` values. The fields are here always considered volatile.

## Access
```
  def children : dom -> array(dom)
  def rmxType : dom -> string
  def props : dom -> domProps
  def style : dom -> domProps
  def events : dom -> domProps
```

## Serialize
```
  def toStream : dom -> number*
  def toArray : dom -> array(number)
  def fromStream : number* -> dom
  def fromArray : array(number) -> dom
```

The function `toStream(d)` returns `d` as a stream of numbers (and `toArray(d)` as array of numbers). The numbers are symbols, and reference the symbol table of the current session (which is not represented in the output of these functions).

The inverse functionality can be obtained with `fromStream` and `fromArray`.

## Helpers
```
  def isDom : data -> bool
  def toDom : data -> option(dom)
  def isEmpty : data -> bool
  def isNode : data -> bool
  def isCellRef : data -> bool
```
The function `isDom(d)` checks whether `d` is actually a `dom` value.

The function `toDom(d)` returns `some(dd)` when `d` is actually a `dom` value, and `dd` is then typed `dom`. Otherwise, `null` is returned.

The function `isEmpty(d)` checks whether `d` is the empty DOM value.

The function `isNode(d)` checks whether `d` is a DOM node.

The function `isCellRef(d)` checks whether `d` is a `dom` value referencing a cell.

## Symbol table
```
  def symbolNumber : number -> number
  def symbol : data -> number
  def lookup : number -> data
  def emptyControlSymbol : number
  def firstChildControlSymbol : number
  def nextChildControlSymbol : number
  def endChildControlSymbol : number
  def dynamicControlSymbol : number
  def singleCellRefControlSymbol : number
  def numControlSymbols : number    // 16
  def numIntegerLiterals : number   // 2001
  def numReservedSymbols : number   // 31
  def symbolOffset : number         // 2048
  def integerOffset : number        // 16
```

Symbols are small non-negative integers. They come in three flavors:
 - Control symbols: These give arrays of symbols structure so that the start and end of nodes can be recognized
 - Integers literals: Small integers in the range 0 to 2000 have their own symbols.
 - Table symbols: These symbols reference literal values or array of symbols, and these are stored in the symbol table.

Control symbols:
 - `emptyControlSymbol`: means the empty DOM node
 - `firstChildControlSymbol`: marks the beginning of a (non-empty) list of children
 - `nextChildControlSymbol`: marks that the next child follows now
 - `endChildControlSymbol`: marks that no further children follow
 - `dynamicControlSymbol`: marks that dynamic properties/styles/events follow
 - `singleCellRefControlSymbol`: means that a cell reference follows

The control symbols are represented by integers in the range 0 to `numControlSymbols-1`.

Integer literals: The integer literals in the range of 0 to `numIntegerLiterals-1` are represented by symbols in the range `integerOffset` to `integerOffset+numIntegerLiterals-1`. For example, the integer literal 99 is represented by the symbol `integerOffset+99 = 115`.

Table symbols: The symbols >= `symbolOffset` mean values stored in the symbol table. For example, as `symbolOffset = 2048` the symbol `2050` would mean the value in `symbol_table[2]`. The values stored there follow these conventions:
 - null, bool, numbers and strings: these are stored directly in the symbol table
 - arrays and maps: these literals are wrapped. For example, the array `[ 5, "oh" ]` would be put as `{literal: [ 5, "oh" ]}` into the symbol table.
 - key/value lists: a list of keys and values is represented as an unwrapped array of symbols. The even indices of the array contain the symbols for the keys (which must be strings), and the odd indices contain the symbols for the values. Key/value lists are used for static properties and styles.

The function `symbolNumber(n)` returns the symbol for the integer `n` (preferring integer literal symbols if possible).

The function `symbol(d)` returns the symbol for data `d` (null/bool/number/string/array/map).

The function `lookup(sym)` returns the value for the symbol `sym` (note that key/value lists are indistinguishable from arrays of numbers).

## `domUtil`: Restore
```
  def restore : dom -> data
  def restoreIf : bool -> dom -> data
  def restoreArrayIf : bool -> array(dom) -> array(data)
```
The `domUtil.restore` function converts the `dom` value (including any children) to a conventional object.

`domUtil.restoreIf(en,d)` converts `d` only if `en` is true, and otherwise returns `d` unconverted.

`domUtil.restoreArrayIf(en,a)` converts the array of dom `a` only if `en` is true, and otherwise returns `a` unconverted.

