# reflect

(Since protoquery PR#171.)

The `reflect` module has this interface (NB. using the type system that is still to be merged):

```
module reflect
  type info =      // since PR1201
    { name: string,
      libID: string,    // field since PR1213
      arity: number,
      params: array(string),
      meta: data,
      space: modSpace
    }

  type unitInfo =  // since PR1213
    { libID: string,
      requires: array(string)
    }

  def modules : null -> array(string)
  def moduleInfo : string -> option(info)          // since PR1201
  def moduleArity : string -> number               // deprecated since PR1201
  def moduleParams : string -> array(string)       // deprecated since PR1201
  def moduleMeta : string -> data                  // deprecated since PR1201
  def moduleQuery : null -> stream(info)
  def moduleCheck : A -> option(moduleDefinition)  // since PR 905
  def screens : null -> array(string)              // since PR1201
  def screenInfo : string -> option(info)          // since PR1201
  def screenQuery : null -> stream(info)           // since PR1201
  def agents : null -> array(string)               // since PR1201
  def agentInfo : string -> option(info)           // since PR1201
  def agentQuery : null -> stream(info)            // since PR1201
  def components : null -> array(string)           // since PR1201
  def componentInfo : string -> option(info)       // since PR1201
  def componentQuery : null -> stream(info)        // since PR1201
  def units : null -> array(string)                // since PR1213
  def unitQuery : null -> stream(unitInfo)         // since PR1213
  def push : string -> array(data) -> data
  def pushWithTransition : string -> string -> array(data) -> data  // since PR 989
  def spreadsheet : data -> data
  def enablePropagation : data -> data
  def disablePropagation : data -> data
  def decomposeCase : any -> option([string, option(any)])  // since PR 1160
  def decomposeCaseData : data -> option([string, option(data)])  // since PR 1312
module end
```

## Information about physical modules

### `reflect.modules`

This function can only be called with `null` as parameter. It returns the list of available modules. This list includes the predefined modules, the user-defined helper modules, and the user-defined view modules (i.e. everything).

Example:
```
[1] > import reflect
reflect : module reflect
[1] > module M(x:data) def y = x module end
M.y : data
[1] > reflect.modules(null)
[ "M", "reflect" ]
```

**Important change since PR1213:** This function returns now different names. Each module name is prefixed with the library it is part of, e.g. instead of `M` you'd find something like `foo-20221213040506@abcdef0123.M`

### `reflect.moduleInfo`

Returns the `info` record for a given module, e.g.
```
let info = reflect.moduleInfo("modName") |> option.get
```

This record includes:
 - `name`: the module name
 - `libID` (available since PR1213): the library ID, or "$executable-0@x" if the module is from the executable
 - `arity`: the number of module parameters
 - `params`: the types of the module parameters as strings
 - `meta`: the meta data of the module
 - `space`: always `modPhysical` for records returned by `reflect.moduleInfo`

Since PR1213 you need to pass the qualified module name to `moduleInfo` (i.e. the name returned by `modules()`).

### `reflect.moduleArity`

(Deprecated since PR1201 - use `moduleInfo` instead.)

Takes the name of the module as parameter, and returns the number of module parameters.

Continuing the example:
```
[1] > reflect.moduleArity("M")
1
```

### `reflect.moduleParams`

(Deprecated since PR1201 - use `moduleInfo` instead.)

Takes the name of the module as parameter, and returns an array describing the types of the module parameters.

Continuing the example:
```
[1] > reflect.moduleParams("M")
[ "data" ]
```

### `reflect.moduleMeta`

(Deprecated since PR1201 - use `moduleInfo` instead.)

It is now possible to set a meta tag for modules, e.g.
```
module Person(id:data) _meta_ { isView:true, toplevelMenu: true }
  out cell view = ...
module end
```
Here, `_meta_` is a new keyword which is followed by a JSON constant.

The function `reflect.ModuleMeta` returns the JSON data set this way for a given module name. E.g.
```
[1] > reflect.moduleMeta("Person")
{ isView:true, toplevelMenu: true }
```

### `reflect.moduleQuery`

Returns information about the modules as a stream. For example:

```
[1] > reflect.moduleQuery(null)
{ "params": [ "data" ], "name": "M", "meta": null, "arity": 1 }
{
  "params": [ "data" ],
  "name": "Person",
  "meta": { "toplevelMenu": true, "isView": true },
  "arity": 1,
  "space": global.modPhysical
}
{ "params": [], "name": "reflect", "meta": null, "arity": 0 }
```

The fields in the objects are:
 - `name`: the name of the module
 - `arity`: the number of parameters
 - `params`: the array with the parameter types
 - `meta`: the meta data (or `null` if not set)

This is useful for selecting modules like records from a db:

```
[1] > reflect.moduleQuery(null) |> select(.meta != null && .meta.isView) |> .name >> array
[ "Person" ]
```

Be aware that `meta` can be any JSON and that it is `null` for the built-in modules.

## Information about screens, agents, and components (since PR1201)

When `modules()` and the `module*` functions return information about Mix modules, the functions described in this section return information about screens, agents, and components:
 - a screen is either a module with `{modType:"screen"}` meta data, or a mesh registered as screen (see `slateDyn`)
 - an agent is either a module with `{modType:"agent"}` meta data, or a mesh registered as agent
 - a component is either a module with `{modType:"component"}` meta data, or a mesh registered as component

Get the names of screens/agents/components:
```
  def screens : null -> array(string)              // since PR1201
  def agents : null -> array(string)               // since PR1201
  def components : null -> array(string)           // since PR1201
```
These functions return the names of the modules implementing the screen/agent/component, or in case of a mesh, the registration name of the mesh.

Get information about screens/agents/components:
```
  def screenInfo : string -> option(info)          // since PR1201
  def agentInfo : string -> option(info)           // since PR1201
  def componentInfo : string -> option(info)       // since PR1201
```
These functions return the `info` record. 

The `space` field of the `info` record can be set to:
 - `modPhysical`: if the screen/agent/component is implemented by a real module and not by a mesh
 - `modScreen`: if the screen is implemented by a mesh
 - `modAgent`: if the agent is implemented by a mesh
 - `modComponent`: if the component is implemented by a mesh

There are also "query" functions that return the `info` record for all screens/agents/components:
```
  def screenQuery : null -> stream(info)           // since PR1201
  def agentQuery : null -> stream(info)            // since PR1201
  def componentQuery : null -> stream(info)        // since PR1201
```

## Information about libraries (since PR1213)

Use `reflect.units()` to get the currently loaded libraries.

Use `reflect.unitQuery()` to get information about these libraries.

## `reflect.moduleCheck` (since PR 905)

Figures out whether a value is a module instance, and if so, returns a descriptor. For instance:
```
module X def f = 10 module end
import X
import reflect
reflect.moduleCheck(X)
// outputs: some({ name: "X" })
```

If the value is not a module, `null` will be returned.

The descriptor contains so far only the name of the module.

## `reflect.push`

Pushes to a module whose name is given as string. Called like: `reflect.push(name, params)`. The `params` are passed in as array. The return value of `reflect.push` is the value returned from the new view when it is again popped from the stack.

Continuing the example:
```
[1] > module P out cell p = 55 module end
P.p : data
[1] > def act = action { reflect.push("P", []) }
action : data
[1] > act
{
  "name": "$closure_d9e9_0",
  "env": "$cloenv_1",
  "_rmx_version": "0.0",
  "_rmx_type": "msg_view_invoke"
}
[1] > #invoke $closure_d9e9_0 "$cloenv_1" 0
p = 55
```

Note that `reflect.push` may fail at runtime for a variety of reasons:
 - The name is unknown
 - The module is pushed with the wrong number of parameters
 - The module cannot be pushed because it takes non-serializable parameters
 - The module definition is so simple that the compiler did not create the helper functions for the instantiation as view (e.g. when the module does not even define a single cell)

## `reflect.spreadsheet`

Describes the spreadsheet. The single parameter can be either `null` (= describe the whole spreadsheet), or a filter. The details are described here: https://docs.google.com/document/d/1Q8DZsrVMceeDQ4hs2RNJP1FQoqlwDhz4kyhkwOVaDQc/edit#heading=h.c6yt1dgykdx8

Example:
```
[1] > import reflect
reflect : module reflect
[1] > var cell x = 55
x : data
[1] > cell y = x+1
y : data
y = 56
[1] > reflect.spreadsheet(null)
{
  "y": {
    "value": 56,
    "mode": "out",
    "mixName": "y",
    "meta": null,
    "fullName": "y",
    "frozen": false,
    "dependsOn": [ "x" ],
    "aliasOf": null
  },
  "x": {
    "value": 55,
    "mode": "in",
    "mixName": "x",
    "meta": null,
    "fullName": "x",
    "frozen": false,
    "dependsOn": [],
    "aliasOf": null
  },
  "head": {
    "value": null,
    "mode": "prop",
    "mixName": "head",
    "meta": null,
    "fullName": "head",
    "frozen": false,
    "dependsOn": [],
    "aliasOf": null
  },
  "all": {
    "value": null,
    "mode": "prop",
    "mixName": "all",
    "meta": null,
    "fullName": "all",
    "frozen": false,
    "dependsOn": [],
    "aliasOf": null
  }
}
```

This function plays well together with `cellName`. For example, when `x` is a cell, you can query further cell properties with `reflect.spreadsheet( { fullName: cellName(x) })`.


## `reflect.statistics`

Get some statistics about the spreadsheet, e.g.

```
> reflect.statistics()
$value = {
  "updates": 13,
  "undefCells": 0,
  "redefinitions": 13,
  "propCells": 31,
  "outputs": 1,
  "outCells": 1,
  "inversions": 1,
  "inCells": 4,
  "frozenCells": 0,
  "cells": 36,
  "aliases": 2,
  "actionClosures": 4
}
```

Fields:
 - `cells`: total number of cells. `st.cells = st.inCells + st.outCells + st.propCells + st.undefCells`
 - `inCells`: cells defined as `var`
 - `outCells`: public cells except `var`
 - `propCells`: cells that are neither `var` nor `out` but just privately propagating the value
 - `undefCells`: cells that have been declared and not yet defined
 - `frozenCells`: cells that have been taken out of the propagation flow
 - `redefinitions`: cells where the definition has been replaced by a different definition
 - `aliases`: number of aliases
 - `updates`: number of cells where the value was updated by evaluating the defining expression
 - `outputs`: number of messages that were emitted by `out` cells
 - `inversions`: number of (expensive) inversion operations
 - `actionClosures`: number of action closures

## `reflect.disablePropagation` and `reflect.enablePropagation`

Use like:
```
reflect.disablePropagation()
// now send code (re)defining cells, e.g.
cell foo = bar
reflect.enablePropagation()
```

These two functions allow it to temporarily disable the propagation of cell updates in the REPL. This may speed the extension of the spreadsheet up.

Note that the right-hand side of new cells is still evaluated. What is turned off is the following propagation of the new value to further cells.

`reflect.enablePropagation` effectively re-evaluates the whole spreadsheet.

## `reflect.decomposeCase`
```
  def decomposeCase : any -> option([string, option(any)])  // since PR 1160
  def decomposeCaseData : data -> option([string, option(data)])  // since PR 1312
```

If the arg is not a case type, the function return `null`.

If the arg is a case value with name `x` the function returns `some(["x", arg])`, and `arg` describes the argument of the case.

For example, `decomposeCase(some(123))` returns `some(["some", some(123)])`.

The function `decomposeCaseData` does the same but has a stricter type that might be easier to deal with.