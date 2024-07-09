# Standard library - `xml`

**This functionality is only available when the code is executed by amp. Otherwise runtimes are missing FFIs so far.**

```
module xml
  // Types and cases
  type attributeRec =
    { name : string,
      space : string,
      prefix : string,
      local : string,
      value : string
    }

  type elementRec =
    { name : string,
      space : string,
      prefix : string,
      local : string,
      props : map(attributeRec),
      children : array(data)    // actually, array(node)
    }

  case textNode(string)
  case elementNode(elementRec)
  type node = textNode | elementNode

  // Parsing and printing
  def parse : map(data) -> map(string) -> string -> node
  def format : map(data) -> node -> string

  // Convert to and from JSON
  def toJSON: node -> data
  def ofJSON: data -> node

  // Node types (since PR1248)
  def isElement : node -> bool
  def isText : node -> bool
  def keepElement : node -> elementNode(elementRec)
  def keepElement : node -> elementNode(elementRec)

  // Attributes (since PR1248)
  def hasAttribute : string -> node -> bool
  def getAttribute : string -> node -> attributeRec
  def getAttributeValue : string -> node -> string
  def findAttribute : (attributeRec -> bool) -> node -> attributeRec
  def getId : node -> string

  // Text (since PR1248)
  def getText : node -> string

  // Elements (since PR1248)
  def elementName : node -> string
  def children : node -> array(node)

  // Navigation (since PR1248)
  def descend : array(number) -> node -> node

  // Search (since PR1248)
  def shallowFind : (node -> bool) -> node -> node
  def shallowFindMapped : (node -> S) -> node -> S
  def shallowFindIndex : (node -> bool) -> node -> number
  def shallowFindByName : string -> node -> node
  def shallowFindIndexByName : string -> node -> number
  def shallowFilter : (node -> bool) -> node -> array(node)
  def deepFind : (node -> bool) -> node -> node
  def deepFindMapped : (node -> S) -> node -> S
  def deepFindPath : (node -> bool) -> node -> array(number)
  def deepFindByName : string -> node -> node
  def deepFindPathByName : string -> node -> array(number)
  def deepFilter : (node -> bool) -> node -> array(node)
  def deepIndexedFilter : (array(number) -> node -> bool) -> node -> array(node)

  // Find by ID (since PR1248)
  def shallowFindById : string -> node -> node
  def shallowFindIndexById : string -> node -> number
  def deepFindById : string -> node -> node
  def deepFindPathById : string -> node -> array(number)
  def getMappingIdToPath : node -> map(array(number))
  def getMappingIdToNode : node -> map(node)

  // Streaming (since PR1248)
  def getIndexedNodeStream : node -> stream([array(number),node])
  def getNodeStream : node -> stream(node)
  def getTextStream : node -> stream(string)
  def getChildrenStream : node -> stream(node)

  // Decode entities
  def decodeEntities : (null -> map(string)) -> string -> string  // since PR1247, changed in PR1554
  def xmlEntities : null -> map(string)                           // since PR1247, changed in PR1554
  def htmlEntities : null -> map(string)                          // since PR1554
module end
```

## Types and cases

```
  case textNode(string)
  case elementNode(elementRec)
  type node = textNode | elementNode
```

We only represent character data nodes as `textNode` and elements (with contained attributes) as `elementNode`. Other node types (comments, directives, processing instructions) are ignored.

A `textNode(s)` wraps the UTF-8 string `s`. Any XML entities have been decoded.

An `elementNode(arg)` is an element where `arg` looks like
```
  { name : string,
    space : string,
    prefix : string,
    local : string,
    props : map(attribute),
    children : array(node)
  }
```
and where
 - `name` is the normalized name of the element tag, of the form `"<prefix>:<local>"` for namespaced tags and just `"<local>"` for non-namespaced tags
 - `space` is the namespace URI for namespaced tags and "" for non-namespaced tags
 - `prefix` is the normalized prefix of the element tag for namespaced tags and "" for non-namespaced tags. "Normalized" means that it is not necessarily the same prefix as in the XML text, but mapped to a preferred prefix (see the `parse` function)
 - `local` is the local name of the element tag
 - `props` is a map of attributes which are assumed to have type `{ name : string, space : string, prefix : string, local : string, value : string }`. The `name`, `space`, `prefix` and `local` fields have the same meaning as for elements. The `value` is the value of the attribute (where any XML entities have been decoded). The keys of the map are usually set to `name` but can actually be arbitrary.
 - `children` is the array of child nodes

The `props` map does not contain entries for `xmlns` and `xmlns:<prefix>` attributes.

Example:
```
xml.elementNode
  ( { name: "xmpp:stream",
      space: "http://etherx.jabber.org/streams",
      prefix: "xmpp",
      local: "stream",
      props: { "from": { name: "from", space: "", prefix: "", local: "from", value: "example.net" },
               "to":  { name: "from", space: "", prefix: "", local: "from", value: "example.com" },
               "id":  { name: "id", space: "", prefix: "", local: "id", value: "1234" }
             },
      children: []
    }
  )
```

Example code:
```
def concatText : data -> string
def concatText(node) {
  switch (node) {
    case xml.textNode(s): return s
    case xml.elementNode(e):
      return
        array.map(concatText, e.children)
        |> string.concat("")
    case _: fail("bad child")
  }
  return ""   // FIXME
}
```

## Parsing and printing

```
  def parse : data -> data -> string -> node
  def format : data -> node -> string
```

`parse(config, namespaces, text)` parses the XML `text` and returns the node tree. Here:
 - `config` is an object configuring the parser. So far unused, and pass `{}` as value.
 - `namespaces` is a map translating namespace URIs to preferred prefixes. For example, `{ "http://etherx.jabber.org/streams": "xmpp" }` would request to use the prefix `xmpp` for the XMPP streams namespace in the node tree. For namespaces not configured here the parser will pick a prefix automatically.


`format(config, tree)` formats the node `tree` as XML text. `config` is an object configuring the formatter - so far unused, pass `{}` as value. The formatter will use the namespace prefixes from the node tree also in the XML text and add `xmlns` attributes where needed.

## Convert to and from JSON

```
  def toJSON: node -> data
  def ofJSON: data -> node
```

The function `toJSON` converts the node tree into a simpler format where elements are objects and text nodes are strings. `ofJSON` is the reverse function (which also checks whether the JSON tree conforms to the requirements).

Example of the simplified format:
```
{ name: "xmpp:stream",
  space: "http://etherx.jabber.org/streams",
  prefix: "xmpp",
  local: "stream",
  props: { "from": { name: "from", space: "", prefix: "", local: "from", value: "example.net" },
           "to":  { name: "from", space: "", prefix: "", local: "from", value: "example.com" },
           "id":  { name: "id", space: "", prefix: "", local: "id", value: "1234" }
         },
  children: [ "this is a text element" ]
}
```

## Node types
```
  // (since PR1248)
  def isElement : node -> bool
  def isText : node -> bool
  def keepElement : node -> elementNode(elementRec)
  def keepText : node -> textNode(string)
```

 - `isElement(n)` returns true for an element, and false for text
 - `isText(n)` returns true for text, and false for an element
 - `keepElement(n)` returns `n` if it is an element, and `undefined` otherwise
 - `keepText(n)` returns `n` if it is text, and `undefined` otherwise

The `keepElement` and `keepText` functions are of course also useful for typing reasons, e.g.
```
let p = xml.deepFind(n -> ...) |> xml.keepElement
```
and now `p` has the type `elementNode` instead of just `node`.


## Attributes
```
  // (since PR1248)
  def hasAttribute : string -> node -> bool
  def getAttribute : string -> node -> attributeRec
  def getAttributeValue : string -> node -> string
  def findAttribute : (attributeRec -> bool) -> node -> attributeRec
  def getId : node -> string
```

 - `hasAttribute(name, n)` returns true whether there is an attribute `name` in `n` (which is only possible for elements). If you don't want to search by name but by another property of an attribute, see `findAttribute`.
 - `getAttribute(name, n)` returns the attribute called `name` of `n`, or `undefined` if it does not exist
 - `getAttributeValue(name, n)` returns the value of the attribute called `name` of `n`, or `undefined` if there is no such attribute
 - `findAttribute(f, n)` runs the function `f(attr)` on all attributes of `n` until `f` returns a non-undefined value, which is then the result of `findAttribute`. If there is no such attribute, the function returns `undefined`.
 - `getId(n)` returns the value of the `id` attribute, or `undefined` if there is none.

Note that it is also possible to use pattern matching for checking whether a node has an attribute with a certain property:
```
// get the text of the element where the attribute "class" has value "foo":
xml.deepFindMapped(node ->
  node
  |> ( xml.elementNode( e @ { props: { class: "foo" } }) -> xml.getText(e)
     | xml.textNode(_) -> undefined
     )
)
```
instead of
```
xml.deepFindMapped(node ->
  if (xml.getAttributeValue("class", node) === "foo")
    xml.getText(node)
  else
    undefined
)
```
The pattern-matching version is occasionally nicer when several conditions can be checked at once.


## Text

```
  // (since PR1248)
  def getText : node -> string
```

 - `getText(n)` returns the concatenated contents of the text node(s) in the XML tree `n`

## Elements
```
  // (since PR1248)
  def elementName : node -> string
  def children : node -> array(node)
```

 - `elementName(n)` returns the element name (or `undefined` if the node is not an element)
 - `children(n)` returns the direct children of node `n` (and note that text nodes don't have children, hence the empty array comes back)

## Navigation
```
  // (since PR1248)
  def descend : array(number) -> node -> node
```

 - `descend(path)` walks into the children along `path`. Returns `undefined` if the path refers to an element that does not exist.

## Search

```
  // (since PR1248)
  def shallowFind : (node -> bool) -> node -> node
  def shallowFindMapped : (node -> S) -> node -> S
  def shallowFindIndex : (node -> bool) -> node -> number
  def shallowFindByName : string -> node -> node
  def shallowFindIndexByName : string -> node -> number
  def shallowFilter : (node -> bool) -> node -> array(node)
  def deepFind : (node -> bool) -> node -> node
  def deepFindMapped : (node -> S) -> node -> S
  def deepFindPath : (node -> bool) -> node -> array(number)
  def deepFindByName : string -> node -> node
  def deepFindPathByName : string -> node -> array(number)
  def deepFilter : (node -> bool) -> node -> array(node)
  def deepIndexedFilter : (array(number) -> node -> bool) -> node -> array(node)
```

In the following, the "shallow" functions only search the direct children of a given node, whereas the "deep" functions check the given node followed by the direct and indirect children in textual order.

 - `shallowFind(f, n)` and `deepFind(f, n)` return the first node `x` where `f(x)` is true, and return `undefined` if no such node exists
 - `shallowFindMapped(f, n)` and `deepFindMapped(f, n)` return the first value `f(x)` for a node `x` where `f(x)` is defined. Return `undefined` if no such value exists.
 - `shallowFindIndex(f, n)` returns the array index of the child `x` where `f(x)` is true. Returns `undefined` if there is no such child.
 - `shallowFilter(f, n)` returns the array of all children `x` where `f(x)` is true.
 - `deepFindPath(f, n)` returns the path walking from `n` to a subnode `x` where `f(x)` is true. Returns `undefined` if there is no such subnode.
 - `shallowFindByName(name, n)` and `deepFindByName(name, n)` return the first node `x` that is an element with the passed `name` (or `undefined` if no such element exists)
 - `shallowFindIndexByName(name, n)` returns the array index of the child `x` that is an element with the passed `name` (or `undefined` if no such element exists)
 - `deepFindPathByName(name, n)` returns the path walking from `n` to a subnode `x` that is an element with the passed `name` (or `undefined` if no such element exists)
 - `deepFilter(f, n)` returns the array of all subnodes `x` (including `n` and the direct and indirect children of `n`) where `f(x)` is true.
 - `deepIndexedFilter(f, n)` returns the array of all subnodes `x` (including `n` and the direct and indirect children of `n`) where `f(p,x)` is true. Here, `p` is the path from `n` to `x`.


## Find by ID
```
  // (since PR1248)
  def shallowFindById : string -> node -> node
  def shallowFindIndexById : string -> node -> number
  def deepFindById : string -> node -> node
  def deepFindPathById : string -> node -> array(number)
  def getMappingIdToPath : node -> map(array(number))
  def getMappingIdToNode : node -> map(node)
```

The following functions **search** for a node, i.e. they walk along the XML tree until the desired node is found.

 - `shallowFindById(id, n)` and `deepFindById(id, n)` return the first node `x` with the given `id` attribute (or `undefined` if there is no such node)
 - `shallowFindIndexById(id, n)` returns the array index of the first child `x` with the given `id` attribute (or `undefined` if non-existing)
 - `deepFindPathById(id, n)` returns the path walking from `x` to a subnode `x` with the given `id` attribute. Returns `undefined` if there is no such subnode.

Alternatively, it is also possible to extract the `id` attributes of a node tree upfront, and use a map to quickly find nodes:

 - `getMappingIdToPath(n)`: returns a map from the `id` attributes to the paths of the nodes carrying them, in the subtree starting at `n` 
 - `getMappingIdToNode(n)`: returns a map from the `id` attributes to the nodex carrying them, in the subtree starting at `n`

Example:
```
let m = xml.getMappingIdToNode(n);
m.("xy")   // returns the node with attribute id:"xy"
```

## Streaming
```
  // (since PR1248)
  def getIndexedNodeStream : node -> stream([array(number),node])
  def getNodeStream : node -> stream(node)
  def getTextStream : node -> stream(string)
  def getChildrenStream : node -> stream(node)
```

The streams return the nodes of the tree in textual order:

 - `getIndexedNodeStream(n)`: return all nodes as pairs `[ path, node ]`
 - `getNodeStream(n)`: return all nodes
 - `getTextStream(n)`: return all text nodes
 - `getChildrenStream(n)`: return the direct children of a node

Streaming can be used to iterate over the ndoes, e.g.
```
xml.getNodeStream(n)
|> stream.iter(subnode -> ...)
```
or
```
for (var subnode in xml.getNodeStream(n)) {
  ...
}
```

### Stream-and-match example

Example: get the items of an RSS channel, and return `title`, `link` and `description`:
```
def parseRSSChannel(n_channel) =
  xml.getChildrenStream(n_channel)
  |> stream.flatMap
     ( n_item @ xml.elementNode( { name:"item" }:xml.elementRec ) ->
         let title = n_item |> xml.shallowFindByName("title") |> xml.getText;
         let linkVal = n_item |> xml.shallowFindByName("link") |> xml.getText;
         let descr = n_item |> xml.shallowFindByName("description") |> xml.getText;
         { "title": title,
           "link": linkVal,
           "description": descr
         } |> stream.singleton
     | _ ->
         stream.empty
     )
  |> stream.toArray

def parseRSS(n_rss) {
  if (xml.elementName(n_rss) != "rss") {
    fail("bad: this is not RSS")
  };
  let n_channel =
    n_rss |> xml.shallowFindName("channel");
  return parseRSSChannel(n_channel)
}
```

## Decode entities
```
  def decodeEntities : (null -> map(string)) -> string -> string  // since PR1247, changed in PR1554
  def xmlEntities : null -> map(string)                           // since PR1247, changed in PR1554
  def htmlEntities : null -> map(string)                          // since PR1554
```

The call
```
xml.decodeEntities(undefined, s)
```
will decode the entities in string `s`. The following formats are understood:
 - Numeric entity, e.g. `&#65;`
 - Hex numeric entity, e.g. `&#x42;`
 - Named entity, e.g. `&amp;`

Named entities must are by default restricted to XML entities. You can, however, make additional entities available, e.g.
```
let myEntities() =
  xml.xmlEntities() + { "smiley": "😀" };
xml.decodeEntities(myEntities, s)
```
and now `&smiley;` is also decodable.

The extended list `htmlEntities` defines all the entities that might occur in (X)HTML. It is taken from https://html.spec.whatwg.org/entities.json.


## See also

See [Parsing and printing XML](xml) for an introduction and more examples.