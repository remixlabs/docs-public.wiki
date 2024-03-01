# Standard library - `slateDef`

Since PR 1020 (then called `symbolMesh`). Extended and modified in PR 1102 - the following describes the new version.

```
module slateDef

type node      // a node (tile) in the mesh
type nodeType  // the type of a node
type mesh   // the whole mesh
type screenParam =
  { name: string,
    vty: editorTypes.visualType,
    value: data
  }
type spot =
  { path: array(word),
    vty: editorTypes.visualType
  }
case mandatoryValue   // since PR1363

// Creating meshs and adding nodes
def createMesh : null -> mesh   // change in PR1102
def createScreenParams : mesh -> array(screenParam) -> node
def createOutputParams : mesh -> array(screenParam) -> node   // since PR1201
def createScreenCard : mesh -> node
def createComponentInstance : mesh -> string -> node
def createComponentInstanceV2 : mesh -> string -> option(string) -> node     // since PR1228
def findComponent : string -> string -> string
def createListConstructor : mesh -> editorTypes.visualType -> node
def createConstant : mesh -> editorTypes.visualType -> data -> node
def createValueWithPlaceholders : mesh -> editorTypes.visualType -> data -> map(spot) -> node  // since PR1032
def createForwarder : mesh -> editorTypes.visualType -> node  // since PR1102
def createOnLoadEmitter : mesh -> node
def createNode : mesh -> nodeType -> string -> node    // since PR1353

// Labels
def addLabel : mesh -> node -> string -> null      // since PR1102
def renameLabel : mesh -> string -> string -> null // PR1353
def lookup : mesh -> string -> node                        // since PR1102
def lookupMatch : mesh -> string -> array(node)            // since PR1126

// Wiring the nodes up
def connectInWithOut : mesh -> node -> string -> node -> string -> null
def connectInWithOutLabel : mesh -> string -> string -> string -> string -> null       // since PR1102
def connectMultiInWithOutLabel : mesh -> string -> string -> string -> string -> null  // since PR1126
def append : mesh -> node -> node -> string -> null                  // since PR1126
def appendLabel : mesh -> string -> string -> string -> null         // since PR1126
def appendMultiLabel : mesh -> string -> string -> string -> null    // since PR1126

// Unwiring the nodes
def disconnectInFromOut : mesh -> node -> string -> node -> string -> null           // since PR1102
def disconnectInFromOutLabel : mesh -> string -> string -> string -> string -> null  // since PR1102
def disconnectNodes : mesh -> node -> node -> null                                   // since PR1102
def disconnectNodesLabel : mesh -> string -> string -> null                          // since PR1102

// Mesh composition:
def addMesh : mesh -> string -> mesh -> null  // since PR1102

// Stripping:
def strip : mesh -> mesh  // since PR1102

// Import and export
def exportMesh : mesh -> data
def importMesh : map(data) -> mesh

// Transformations
def transformDelete : mesh -> node -> mesh                             // since PR1126
def transformDeleteLabel : mesh -> string -> mesh                      // since PR1126
def transformReplace : mesh -> node -> (mesh -> node) -> mesh          // since PR1126
def transformReplaceLabel : mesh -> string -> (mesh -> node) -> mesh   // since PR1126
def transformEliminateDeadNodes : mesh -> mesh                         // since PR1126

// Special merge
def mergeTemplateMeshWithInstanceMesh : mesh -> mesh -> mesh           // since PR1126

// Collections
def collections : mesh -> array(string)                 // since PR1228
def importCollections : map(data) -> array(string)      // since PR1228

module end
```

A slate is a live view of a screen that is built from only simple elements. Showing the slate doesn't require compilation of its definition (though there is also a way to generate static Mix code from it). The slate is defined in terms of a `mesh`.

A slate is composed from these elements:
 - Screen parameters (called "in params" of the screen in the builder)
 - On-load emitter (the "on load" pseudo parameter of the screen in the builder)
 - Constant values
 - Instances of symbol components
 - the "card concatenater": makes a list of cards from individual cards
 - the screen card with the final DOM
 - forwarders that just pass on the incoming value unmodified to the output

The connections between the elements are limited to:
 - only values, but no events (with the special exception of the on-load events)
 - the input of a tile can only be connected to the output of a single other tile (no multi-inputs)

Also, there is no support for loop resolution.

## Flagging values as mandatory
```
case mandatoryValue   // since PR1363
```

The special `mandatoryValue` can be used to treat certain situations as errors, e.g. when an input remains unconnected. See the description below where it can be used.


## Creating the mesh
```
def createMesh : null -> mesh
```

(Before PR1102 this function took the screen name as string parameter.)

Example:
```
let m = slateDef.createMesh()
```

## Adding screen (in-)parameters
```
type screenParam =
  { name: string,
    vty: editorTypes.visualType,
    value: data
  }
def createScreenParams : mesh -> array(screenParam) -> node
```

A call of `createScreenParams` adds a "screen parameter tile" to the screen (the inparams in builder terms). There can only be one such tile. The parameter describes the parameters with name, type, and default value.

For each parameter there will be a binding with the same name.

You can set the `value` to `slateDef.mandatoryValue` to signal that there is no default, and that the parameter is mandatory.

Example:
```
let sp = slateDef.createScreenParams(m, [ {name:"p", vty:editorTypes.vty_string, value:""} ]);
slateDef.connectInWithOut(m, ..., ..., sp, "p")
```

## Adding output parameters (for agents and components, since PR1201)
```
type screenParam =
  { name: string,
    vty: editorTypes.visualType,
    value: data
  }
def createOutputParams : mesh -> array(screenParam) -> node   // since PR1201
```

Adds a node that provides output parameters - which is only useful when using the mesh as agent or as component. The parameters are given in the same format as the input parameters (name, type, and default value).

You can set the `value` to `slateDef.mandatoryValue` to signal that there is no default, and that the parameter is mandatory.

Example:
```
let sp = slateDef.createOutputParams(m, [ {name:"p", vty:editorTypes.vty_string, value:""} ]);
slateDef.connectInWithOut(m, sp, "p", ..., ...)
```

## Adding the screen card
```
def createScreenCard : mesh -> node
```

The screen card is the final card of the screen that outputs the DOM to the caller. The screen card can be used in these modes:
 - If the `single` binding is connected, the screen card just forwards the DOM coming in via that binding
 - If the `multi` binding is connected, a list of cards is expected to come in via this binding, and the screen card makes a `dom_group` from it without adding any styling
 - If no binding is actually connected, the screen card simply outputs a `null` value

Example:
```
let sc = slateDef.createScreenCard(m);
slateDef.connectInWithOut(m, sc, "single", ..., ...)
```

## Adding a component instance
```
def createComponentInstance : mesh -> string -> node
def findComponent : string -> string -> string  // since PR1094
```

The string parameter of `createComponentInstance` must be the module name of a component (since PR1094 - before, also the display name was directly accepted, but that name was often ambiguous).

After that, the input and output bindings of the symbol can be connected. The special output binding `_content_` means the DOM card produced by the symbol.

Example:
```
let si = slateDef.createComponentInstance(m, "comp_ugly_forms_out_10");
slateDef.connectInWithOut(m, si, "param1", ..., ...);
slateDef.connectInWithOut(m, ..., ..., si, "_content_");
```

In order to figure out the module name of the component, you can call `findComponent(screenName,displayName)`. Here, `screenName` references the screen defining the component, and `displayName` is the name as shown in the title bar of the component in the builder. The function returns the module name. The same example rewritten with this:

```
let si =
  slateDef.findComponent("ugly_forms", "awful buttons")
  |> slateDef.createComponentInstance(m);
slateDef.connectInWithOut(m, si, "param1", ..., ...);
slateDef.connectInWithOut(m, ..., ..., si, "_content_");
```

It is allowed not to connect an input of the component. In this case, a null value is passed.

## Adding a component instance, with possible dynamic loading
```
def createComponentInstanceV2 : mesh -> string -> option(string) -> node    // since PR1228
```
This function also adds a component instance, but also flags it as dynamically loadable from a *collection*, e.g.
```
let n = slateDef.createComponentInstanceV2(m, "my_forms", some("my_collection"));
```
The collection can be loaded with `slateDyn.loadCollections`.


## Adding a list constructor
```
def createListConstructor : mesh -> editorTypes.visualType -> node
```

This tile puts any inputs into a list, and returns the list (which is then a list of the input values).

*Since PR1102:* When connecting the inputs to this tile, you can only use the symbolic binding `_append_` meaning to create a new binding that adds the new value at the end of the list.

The resulting list is available as an output binding called `_content_`.

Example:
```
let cc = slateDef.createListConstructor(m, editorTypes.vty_card);
slateDef.connectInWithOut(m, cc, "_append_", ..., ...);
slateDef.connectInWithOut(m, cc, "_append_", ..., ...);
slateDef.connectInWithOut(m, ..., ..., cc, "_content_");
```

## Adding a constant value
```
def createConstant : mesh -> editorTypes.visualType -> data -> node
```

The constant must be described by its type, and the constant value must be given. The constant tile has a single output binding called `_content_`.

Example:
```
let c = slateDef.createConstant(m, editorTypes.vty_string, "a string constant");
slateDef.connectInWithOut(m, ..., ..., c, "_content_");
```

It is possible to set the constant to `mandatoryValue` which means that the node always generates a runtime error.

## Adding a value with bindable placeholders (since PR 1032)
```
def createValueWithPlaceholders : mesh -> editorTypes.visualType -> data -> map(spot) -> node  // since PR1032
```
Spots in the value can be replaced by inputs. Example:
```
let card_value =
  { _rmx_type:"foo",
    children: [ { _rmx_type:"bar",
                  value: ""   // this string can be replaced by bartext
                }
              }
  };
let spots =
  { "bartext": { path:["children", 0, "value"], vty:editorTypes.vty_string } };
let c = slateDef.createValueWithPlaceholders(m, editorTypes.vty_card, card_value, spots);
slateDef.connectInWithOut(m, c, "bartext", ..., ...);
slateDef.connectInWithOut(m, ..., ..., c, "_content_");
```

If you define a spot but do not connect the binding associated with it, the value at the spot is left unchanged. Because of this, the value at the spot plays the role of the default value. If you set the default to `mandatoryValue` it is not allowed to leave the spot unbound.

Example:
```
let list_value =
  [ "abc", slateDef.mandatoryValue ];
let spots =
  { "x": { path: [0], vty: editorTypes.vty_string }.
    "y": { path: [1], vty: editorTypes.vty_number }
  };
let c = slateDef.createValueWithPlaceholders(m, editorTypes.vty_list(editorTypes.vty_data), list_value, spots);
slateDef.connectInWithOut(m, c, "x", ..., ...);  // if missing the value at this spot remains "abc"
slateDef.connectInWithOut(m, c, "y", ..., ...);  // it is not allowed to omit this connection
slateDef.connectInWithOut(m, ..., ..., c, "_content_");
```

## Adding a forwarder
```
def createForwarder : mesh -> editorTypes.visualType -> data -> node  // since PR1102, changed in PR1363
```

A forwarder has one in-binding with the fixed name `_input_` and one out-binding with the fixed name `_content_`.
Example:
```
let c = slateDef.createForwarder(m, editorTypes.vty_string, "default");
slateDef.connectInWithOut(m, ..., ..., c, "_content_");
```

If the input side of the forwarder is not connected, the default value is taken instead. If the default is set to `slateDef.mandatoryValue`, it is not allowed to leave the input of the forwarder unconnected.

## Adding the on-load emitter
```
def createOnLoadEmitter : mesh -> node
```

The on-load emitter fires an event when the screen is loaded. It has a single output `_trigger_` which can be connected to input event bindings of symbol instances. It is undefined in which order the events are emitted when several symbols are connected. There can be several on-load emitters if needed for some reason, but normally it is sufficient to only have one and connect it to as many symbols as needed.

Example:
```
let ole = slateDef.createOnLoadEmitter(m);
slateDef.connectInWithOut(m, ..., ..., ole, "_trigger_");
```

## Adding a node with generic nodeType
```
def createNode : mesh -> nodeType -> string -> node    // since PR1353
```
The string is the comment string.

For example, in order to duplicate a node:
```
let n2 = createNode(m, n1[#nodeType], n1[#comment])
```

## Labels (since PR1102)
```
def addLabel : mesh -> node -> string -> null      // since PR1102
def renameLabel : mesh -> string -> string -> null // PR1353
def lookup : mesh -> string -> node                        // since PR1102
def lookupMatch : mesh -> string -> array(node)            // since PR1126
```

After creating a new node with one of the above "create" functions, the node has an automatically generated handle such as "0c85046ad325_b3". By adding a label, the node can be found under a second name picked by the user. `addLabel(m,c,label)` will assign the `label` to the node `c`. It is possible that a node has several labels. If a label is already associated with a node, adding it to another node will loose the association with the previous node.

With `renameLabel(mesh, oldLabel, newLabel)` the existing label `oldLabel` is renamed to `newLabel` while continuing to reference the same node.

`lookup(mesh, label)` returns the node for the passed `label`. It is an error if the label is not associated with a node.

`lookupMatch(mesh, pattern)` returns all nodes matching the passed `pattern`. The pattern can use the wildcard "*" to match characters (except the dot). For example: `lookupMatch("graph*.input")`. The matches are sorted by label before returned.

## Wiring
```
def connectInWithOut : mesh -> node -> string -> node -> string -> null
def connectInWithOutLabel : mesh -> string -> string -> string -> string -> null       // since PR1102
def connectMultiInWithOutLabel : mesh -> string -> string -> string -> string -> null  // since PR1126
def append : mesh -> node -> node -> string -> null                  // since PR1126
def appendLabel : mesh -> string -> string -> string -> null         // since PR1126
def appendMultiLabel : mesh -> string -> string -> string -> null    // since PR1126
```

This call adds a connection from an in-binding of a node to an out-binding of a node:
```
connectInWithOut(m, inNode, inBinding, outNode, outBinding)
```
The bindings can be referenced by internal names (e.g. `bd2`) or display names as shown in the builder.

Events are wired up in the logical direction of the event flow (and not in the real direction of the action invocation chain).

It is also possible to connect nodes identified by labels:
```
connectInWithOutLabel(m, inNodeLabel, inBinding, outNodeLabel, outBinding)
```

You can also connect the output of a node to multiple inputs with just one function call:
```
connectMultiInWithOutLabel(m, inNodePattern, inBinding, outNodeLabel, outBinding)
```
where `inNodePattern` is a label pattern (see `lookupMatch`) and can use the wildcard "*".

**Appending to lists:** For connecting nodes to the input of a list constructor, there are also append functions:
```
append(m, inNode, outNode, outBdname)
appendLabel(m, inLabel, outLabel, outBdName)
appendMultiLabel(m, inLabel, outPattern, outBdName)
```
Here, the input node must be the list constructor, and the `outNode` is fed to the list as new element. 

## Unwiring
```
def disconnectInFromOut : mesh -> node -> string -> node -> string -> null           // since PR1102
def disconnectInFromOutLabel : mesh -> string -> string -> string -> string -> null  // since PR1102
def disconnectNodes : mesh -> node -> node -> null                                   // since PR1102
def disconnectNodesLabel : mesh -> string -> string -> null                          // since PR1102
```

It is also possible to remove connections:

`disconnectInFromOut(m, inNode, inBinding, outNode, outBinding)` removes this particular connection.

`disconnectInFromOutLabel(m, inNodeLabel, inBinding, outNodeLabel, outBinding)` is the same using labels to identify nodes.

`disconnectNodes(m, node1, node2)` removes any direct connections between the passed nodes.

`disconnectNodesLabel(m, node1Label, node2Label)` is the same using labels to identify nodes.

The removal of the connections is logged in the mesh, i.e. the mesh memorizes which connections have been removed that once existed. This information even survives an export followed by an import. Because of this, it is possible to send an exported mesh to a receiver which then applies the disconnects to its local representation. (You can eliminate this log with the `strip` function.)

Remember that we cannot remove connections from a running spreadsheet. Live instances of the mesh can only emulate the removals to some degree, in particular by redefining cells.

## Mesh composition
```
def addMesh : mesh -> string -> mesh -> null  // since PR1102
```

The call `addMesh(m1, labelPrefix, m2)` adds the nodes and connections of `m2` as a copy to `m1`. Also, if `labelPrefix` is not the empty string, and labels of `m2` are copied to `m1` with the name prefixed by `labelPrefix` and a dot.

For example, if `m2` contains the labels `A` and `B`, the call `addMesh(m1, "p", m2)` ensures that the copies of the nodes labeled `A` and `B` in `m2` have labels `p.A` and `p.B` in `m1`, respectively.

Initially, the newly added nodes in `m1` are not connected with the nodes that already existed. You need to connect them explicitly. Because you don't know the handles of the new nodes, the only way to refer to the new nodes is by label.


## Stripping
```
def strip : mesh -> mesh  // since PR1102
```

`strip(m)` returns a cleaned-up version of the mesh. In particular, removed connections are completely eliminated.

## Import and export
```
def exportMesh : mesh -> data
def importMesh : map(data) -> mesh
```

`exportMesh` outputs the mesh in a portable way that can be used for storing in the db, and for direct manipulation.

`importMesh` imports the mesh back.

The naming of the tiles can be arbitrary, and will be fixed up to the names preferred by the generator on import.


## Transformations
```
def transformDelete : mesh -> node -> mesh                             // since PR1126
def transformDeleteLabel : mesh -> string -> mesh                      // since PR1126
def transformReplace : mesh -> node -> (mesh -> node) -> mesh          // since PR1126
def transformReplaceLabel : mesh -> string -> (mesh -> node) -> mesh   // since PR1126
def transformEliminateDeadNodes : mesh -> mesh                         // since PR1126
```

A transformation does not mutate a mesh, but instead creates a modified copy of the mesh. We support two transformations so far:
 - delete: a node is deleted, and all connections to/from this node are removed
 - replace: a node is replaced by a new version, and all connections to/from this node are kept, at least so far the new version of the node provides the same bindings

Example: transform the node identified by label "foo":
```
let new_mesh = slateDef.transformReplaceLabel(mesh, "foo", (new_mesh ->
  slateDef.createConstant(new_mesh, editorTypes.vty_string, "new value")))
```

Also, `transformEliminateDeadNodes` deletes any node from the mesh that
 - is not a component, and
 - does not contribute to the screen card

## Special merge
```
def mergeTemplateMeshWithInstanceMesh : mesh -> mesh -> mesh           // since PR1126
```

This function is also a transformation, i.e. it creates a new mesh from its two inputs. The first input is called the *template*, and the second mesh is the *instance*. The idea is that the instance modifies the template in a certain way. When both the template and the instance contain a node labeled X, the transformed mesh contains the node from the template, but the connections to and from X are taken from the instance.

In detail:
 - the transformed mesh contains all nodes from the template, plus the nodes from the instance that don't have a label, or that only have a label not occurring in the template
 - if the transformed mesh contains a node copied from the template, and if there is a node with the same label in the instance, the inbound connections from the instance are replicated in the transformed mesh
 - otherwise, the connections of both the template and the instance meshes are copied over to the transformed mesh

## Collections
```
def collections : mesh -> array(string)                 // since PR1228
def importCollections : map(data) -> array(string)      // since PR1228
```

The `collections` function returns the collections referenced by the mesh.

The `importCollections` function returns the collections referenced by an exported mesh.

In both cases, each collection only occurs at most once in the returned array even if the collection is referenced several times.