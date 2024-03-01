# DOM synchronization and compression

**Important note: at the moment this requires a couple of PRs:**
 - protoquery: https://github.com/remixlabs/protoquery/pull/786
 - amp: https://github.com/remixlabs/amp/pull/1273
 - turntable: https://github.com/remixlabs/turntable/pull/4863
 - walkman: master is ok

## Required changes on the Mix level

### The `dom` type

There is a new `dom` data type featuring a special notation. The type is accompanied by the `dom` module (see https://github.com/remixlabs/protoquery/wiki/stdlib-dom).

Values of type `dom` use a symbol table for storing the scalar (and sometimes non-scalar) values the DOM tree is composed of. These values are then simply referenced via indices into this table. The compiler understands a notation like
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
where the important part is the `:dom` suffix. There are also a couple of restrictions of this notation, see https://github.com/remixlabs/protoquery/wiki/stdlib-dom#the-dom-data-type for details.

Now, values of type `dom` are  already represented as arrays of integers in Mix, and each of these integers is considered a symbol. When a cell of type `dom` is printed, the `dom` representation is converted back to conventional records, but this really happens only when printing cells. For example look at this REPL session:
```
> cell p = {_rmx_type:"foo"}:dom
p : dom
p = { _rmx_type: "foo" }
> p
$value = dom.domNode ([ [ 2139, 2051, 2051 ], [  ] ])
```
The **cell printer** automatically converts the value back, but when you look **directly** at the value, you'll see the array encoding. At this point, this means that the new `dom` type is fairly backwards-compatible from the perspective of clients (because these only look at the printed cell values).

### The `sync` keyword

The other necessary ingredient is spreadsheet synchronization. You can mark cells with the `sync` keyword, like:
```
sync cell p = {_rmx_type:"foo"}:dom
```
We now require that the value on the right-hand side of a `sync cell` must have type `dom`. The `sync` keyword marks that the contents of this cell are **synchronized** to the client, i.e. the cell may appear in the special `$sync` messages that are used for this purpose in the track protocol. Whenever the contents of the cell change, the cell is automatically transmitted again.

Also, when a sync cell is used in another cell, the sync cell is only included by reference. In JSON notation such references look like `{ _rmx_type:"cell", index: <index> }` where the `index` is the numeric index of the cell in the spreadsheet. The new `dom` data type also supports cell references (i.e. these can be encoded with symbols).

Now, the protocol is extended: The `$sync` messages transmit the contents of cells no longer as JSON values, but as arrays of symbols. **This means that you need to enable synchronization in order to get the benefits of the DOM compression**.

### Full REPL example with `-enable-sync`

```
$ rlwrap ./progs/mix_client -local-vm -no-libs -enable-sync
> sync cell p = {_rmx_type:"foo"}:dom
p : dom
$symbols = [ null, false, true, [  ], "", "dom_agenda", "dom_agendaItem", "dom_calendar", "dom_cameraPreview", "dom_datePeriod", "dom_datePicker", "dom_group", "dom_icon", "dom_intField", "dom_image", "dom_lottieView", "dom_map", "dom_mapMarker", "dom_markedDate", "dom_scrollGroup", "dom_statusBar", "dom_switch", "dom_text", "dom_textInput", "alignContent", "alignItems", "alignSelf", "backgroundColor", "borderBottomColor", "borderBottomLeftRadius", "borderBottomRightRadius", "borderBottomStyle", "borderBottomWidth", "borderColor", "borderLeftColor", "borderLeftWidth", "borderRadius", "borderRightColor", "borderRightWidth", "borderStyle", "borderTopColor", "borderTopLeftRadius", "borderTopRightRadius", "borderTopWidth", "borderWidth", "bottom", "color", "display", "flexBasis", "flexDirection", "flexGrow", "flexShrink", "flexWrap", "fontFamily", "fontSize", "fontStyle", "fontWeight", "height", "justifyContent", "left", "lineHeight", "name", "margin", "marginBottom", "marginLeft", "marginRight", "marginTop", "minHeight", "minWidth", "outline", "overflowX", "overflowY", "padding", "paddingBottom", "paddingLeft", "paddingRight", "paddingTop", "placeholder", "position", "right", "shadowColor", "shadowOffset", "shadowOpacity", "shadowRadius", "textAlign", "textDecorationLine", "top", "type", "value", "width", "zIndex", "foo" ]
$sync = [ "view-0", 3, [ 2139, 2051, 2051 ] ]
$sync = [ "view-0" ]
$syncSwitch = "view-0"
p = { _rmx_type: "cell", index: 3 }
> sync cell q = {_rmx_type:"bar", children:[p]}:dom
q : dom
$symbols = [ "bar" ]
$sync = [ "view-0", 4, [ 2140, 2051, 2051, 1, 5, 19, 0, 3 ] ]
$sync = [ "view-0" ]
$syncSwitch = "view-0"
q = { _rmx_type: "cell", index: 4 }
```
As you can see, `p` (index 3) and `q` (index 4) are now both printed as cell reference. The contents of the cell are put into `$sync` **only**.

Continuing the example:
```
> sync cell p = {_rmx_type:"hello"}:dom
p : dom
$symbols = [ "hello" ]
$sync = [ "view-0", 3, [ 2141, 2051, 2051 ] ]
$sync = [ "view-0" ]
$syncSwitch = "view-0"
p = { _rmx_type: "cell", index: 3 }
q = { _rmx_type: "cell", index: 4 }
```
When replacing the contents of `p` only `p` is transmitted again. The cell `q` remains unchanged, because `p` is only included by reference.

## Enabling synchonization

You can enable spreadsheet synchronization by including a special field into the `msg_session_create` request to amp:
```
{ _rmx_type: "msg_session_create",
  syncProtocol: 1,
  ...
}
```
The field `syncProtocol` specifies the version of the synchonization protocol supported by the client. At the moment, the version must be 1.

## The synchonization protocol

There are a couple of messages:
 - `$sync`: transmit new cell contents
 - `$syncSwitch`: switch to a different spreadsheet
 - `$syncDrop`: drop a spreadsheet no longer needed

Spreadsheets are identified by a name (e.g. `view-1`), and these are usually the spreadsheets of the viewstack. There is a **current spreadsheet** which is the top-most one of the viewstack.

Cell references may or may not designate the spreadsheet where the referenced cell lives (e.g. `{_rmx_type:"cell", index:...}` has no target sheet, but `{_rmx_type:"cell", index:..., sheet:"view-5"}` includes this piece of information). If the target sheet is omitted, it is usually implicitly known from the context which spreadsheet is meant. For references appearing on the top level, however, there is no such context, and here we use the sheet named by `$syncSwitch` as the target.

Example: `$syncSwitch = "view-5"`

When we pop back to older views, the closed spreadsheets can also be dropped on the client. `$syncDrop` communicated this.

Example: `$syncDrop = "view-5"`

New cell contents are transmitted with `$sync`. The format is
```
$sync = [ sheet, index1, value1, index2, value2, ... ]
```
i.e. this is an array, and the first element names the spreadsheet that is updated. It is followed by pairs of cell index and cell value. The cell index is a small integer. The cell value is an array of symbols - see below for details.

For practical reasons, several `$sync` messages are printed when many cells need to be updated.

## Compressed DOM

### The symbol table

The symbol table can be thought as an array which can be extended in the course of the session. At the beginning the array is empty. When new symbols are needed, amp sends messages like
```
$symbols = [ v1, v2, v3, ... ]
```
where the values v1, v2, v3, ... are added to the end of the array.

The following values can appear:
 - Scalars null, bool, number, string: These are not specially encoded and simply appear as themselves.
 - Arrays and maps with arbitrary contents: These values are wrapped into a wrapper object, like
   `{ literal: <array-or-map> }`, e.g. the array `[ 3, true ]` would appear as `{ literal: [ 3, true ]}`
   in the `$symbols` message.
 - Key/value lists: This is a special feature used for static properties of DOM nodes. Such properties can
   be put as a whole into the symbol table. They appear as arrays of ints in the `$symbols` message.
   These arrays are actually meant as arrays of symbols. The elements are in an alternating way the keys
   and values. For example, for `[ s1, s2, s3, s4 ]` the number `s1` is meant as a symbol of the first
   (string) key, and `s2` as the symbol of the corresponding value. `s3` is the next key, and `s4` the
   corresponding value.

Example:
```
$symbols = [ "hello", true, "foo", 1.5, {literal: [ 1000, 2000 ]}, [ 2048, 2049, 2050, 2052 ] ]
```
Symbols added to the symbol table have an offset of 2048. This means:
 - Symbol 2048 is "hello"
 - Symbol 2049 is `true`
 - Symbol 2050 is "foo"
 - Symbol 2051 is 1.5
 - Symbol 2052 is the **array** `[ 1000, 2000 ]`
 - Symbol 2053 is the key/value list `{ hello: true, foo: [ 1000, 2000 ] }`

### The other symbols

Symbols >= 2048 mean values taken from the symbol table.

The range 0 to 2047 is used for markers and for integer literals:
 - 0-15 is used for **control symbols**
 - 16-2016 is used for **integer literals** (i.e. the symbol 16 means 0, 17 means 1, until 2016 which means 2000)
 - 2017-2047 is reserved for extensions

The control symbols:

 - 0 = `emptyControlSymbol`: means the empty DOM node
 - 1 = `firstChildControlSymbol`: marks the beginning of a (non-empty) list of children
 - 2 = `nextChildControlSymbol`: marks that the next child follows now
 - 3 = `endChildControlSymbol`: marks that no further children follow
 - 4 = `dynamicControlSymbol`: marks that dynamic properties/styles/events follow
 - 5 = `singleCellRefControlSymbol`: means that a cell reference follows

### Encoding the empty DOM value

The value `dom.empty` is like a null in DOM context (e.g. can be used as replacement when a child is missing). 

The empty DOM value is encoded as:
```
empty := 0
```

### Encoding a cell reference

A cell reference (where the target `sheet` is an optional field) is encoded as:
```
cellRef    := 5 cellIndex optSheet
cellIndex  := sym(index)
optSheet   := 0 | sym(sheet)
```
Here, `sym(i)` is the symbol encoding the integer literal `index`, which is the index. `sym(sheet)` is the symbol encoding the string name of the target sheet. If the sheet is omitted, a 0 marks the omission.

Example: `[ 5, 33, 2101 ]` means a cell reference pointing to the cell with index 17 (= 33-16), and the sheet name is present and given by the symbol 2101 (which is in the symbol table).

### Encoding a tree with children

A tree with children is encoded as:
```
tree         := node children
children     := <empty> | 1 firstChild moreChildren 3
moreChildren := <empty> | 2 nextChild moreChildren
firstChild   := tree
nextChild    := tree
```
Here, `node` is the encoding of a node (see below). The node isn't followed by anything when there are no children. When there are children, however, the first child is marked with the control symbol 1, and any further child is marked with 2. The end of the children is marked with 3.

Examples:

Assumed, the `node` is encoded as `[2060, 2050, 2050]`:

 - If the node has no children: `[2060, 2050, 2050]`
 - If the node has one empty child: `[2060, 2050, 2050, 1, 0, 3]`
 - If the node has one empty child and one cell ref: `[2060, 2050, 2050, 1, 0, 5, 33, 2101, 3]`

### Encoding the `node`

A node consists of:
 - the `_rmx_type`
 - static properties which are put as key/value list into the symbol table
 - optionally, dynamic properties
 - static styles which are put as key/value list into the symbol table
 - optionally, dynamic styles
 - optionally, events

If there are no static properties or static styles, this is encoded as empty key/value list.

A node is encoded as:
```
node              := rmxType staticProps dynProps staticStyle dynStyleAndEvents
rmxType           := sym(rmxTypeString)
staticProps       := sym(staticPropsAsKVList)
dynProps          := <empty> | 4 length key1 val1 ... keyN valN
staticStyle       := sym(staticStyleAsKVList)
dynStyleAndEvents := <empty> | 4 length key1 val1 ... keyN valN events
events            := <empty> | 4 length key1 val1 ... keyN valN
length            := sym(n)
keyX              := sym(key)
valX              := sym(val)
```

Comments:
 - the `rmxType` is given as string symbol
 - the `staticProps` and `staticStyle` are symbols with key/value lists
 - `dynProps` and `dynStyle` are optional
 - `events` can only be expressed when there `dynStyle` is also present (the length can be 0)
 - the `length` is also a symbol to an int
 - the keys are symbolized strings
 - the values are any symbols

Example:

The DOM node `{ _rmx_type:"foo", props: { value: 8, style: { color: "black" }}}` is encoded as:
```
[ 2079, 2091, 2092 ]
```
if we assume that the properties and style are all static, and 2079 is "foo", and 2091 is a key/value list like `[2095, 24]` (where 2095 is "value"), and 2092 is a key/value list like `[2201, 2307]` (where 2201 is "color", and 2307 is "black").

If we assume that the properties and styles are dynamic, we get
```
[ 2079, 2050, 4, 17, 2095, 24, 2050, 4, 17, 2201, 2307 ]
```
where 2050 is the empty key/value list.