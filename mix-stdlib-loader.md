# Standard library - `loader`

(Available since PR#1213.)

```
module loader
  case exposeAs(string)
  case exposeWithDifferentPrefix([string,string])
  type exposeOption = null | exposeAs | exposeWithDifferentPrefix

  def load : appstate ->
             array(data) -> array(string) -> array([modUsage,string,exposeOption]) ->
             map(data) -> result(string, null)
module end
```

## Loading

The (dynamic) loader provides functions for loading additional libraries into a running app. It is used as follows:
```
loader.load(appstate, sources, libraries, exposedObjects, options)
```

**The `appstate` parameter was introduced in PR1228.**

Example:
```
loader.load(appstate, [{"type":"rmx", "scope":"global", "db":"loadedapp"}], ["fancy"], [[modScreen, "fancy", null]], undefined)
|> result.get
```

### Sources

The `sources` are so far a list of database names in the same format as used by the `db` module. For example,
```
[ { "type": "rmx", "scope": "global", "db": "foo" } ]
```
means to look into the database `foo` for libraries. If you specify several databases, the sources are searched for libraries in sequence.

**Currently, you can only load from regular global databases (no in-mem databases or special db's).**

The special source `{ "type": "loaded" }` symbolically refers to the already loaded libraries (see below).


### Libraries

The `libraries` is the list of libraries to load, given either by name or by full library ID. For example,
```
[ "person", "list-20220405@abcd" ]
```
means to load any version of the `person` library, and exactly the specified version of the `list` library.

You don't need to pass any dependencies - these are automatically figured out, and added to the list of libraries to load.

Even without exposing any object, the modules of the loaded libraries are entered into the list returned by `reflect.modules()` (prefixed by the library ID).

### Exposed objects

By default, any definitions contained in the loaded libraries are hidden and unavailable (and also won't override definitions of the same name that are already present). You can change this by exposing objects - screens, agents, and components that shall be made accessible under their name.

The list of exposed objects is a list of triples `[ type, name, option ]`. The `type` is one of
 - `global.modScreen`
 - `global.modAgent`
 - `global.modComponent`

The `name` is the plain name of the object, or the string `"*"` to expose all objects of that type.

For example,
```
[ [ global.modScreen, "person", null ],
  [ global.modAgent, "*", null]
]
```
exposes the screen `person` and all agents. None of the components are exposed.

The `option` allows it to change the exposed name:
 - `null`: do not change the name
 - `exposeAs(newName)`: change the name of the screen/agent/component to `newName` (NB. this doesn't make much sense with `"*"`.)
 - `exposeWithDifferentPrefix([oldPrefix,newPrefix])`: change the name of the screen/agent/component so that if the name starts with `oldPrefix` this prefix is changed to `newPrefix`. Other names remain unmodified.

The effect depends on the type of object:
 - for **screens**, the exposed screen can be navigated to. It also appears in the `reflect.screens()` list.
 - for **agents**, the exposed agent can be invoked with the usual URL from the loading app. It also appears in the `reflect.agents()` list.
 - for **components**, the exposed component can be used by name from meshes, and also via the `reflectComponent` module. It also appears in the `reflect.components()` list.

If an object of the same name and type already exists, it is overridden.


### Options

So far, no options are defined, and you can pass `undefined`.


### Library search

Generally, a particular version of a library can only be loaded once. It is possible, however, that several versions of the same library are all loaded (with the exception of `stdlib` where only the version linked with the executable can be loaded). Read on to understand how a particular version is picked.

If you provide the full version string (e.g. `foo-1234@abcd`) the first instance of the library in the list of sources is loaded.

If you only provide the name (e.g. `foo`) the sources are searched in sequence, and the first source containing the library is picked. If the source contains several versions of the library, the newest library is chosen. If the version selected by the foregoing is not yet loaded, it is loaded as a second version of the same library.

For example, if there are two sources "A" and "B", searched in turn, and

 - "A" provides foo-2
 - "B" provides foo-3

and version foo-1 is already loaded, the loader will pick foo-2 and load it.

If you change the search path, and put the `{"type":"loaded"}` source in front, the loader will not load any newer versions of the library.


### Scoping

It is possible that several Mix modules of the same name are loaded into the same app. They won't have any effects on each other. For example, if you start an app that uses a version of the `Constants` module you can still load a library from another database that uses a different version of `Constants`. The code of the loading app and the code of the loaded library will each use the version of `Constants` they were linked to at compile time.

Besides Mix modules we also have screens, agents, and components - and we need to make a fine difference here: although a screen like `person` is normally backed by a Mix module `person` of the same name, both are distinct entities and live in different name spaces. For screens/agents/components there is a flat name space, and there can only be one instance called in a particular way (whereas we can have several Mix modules with the same name coming from different libraries). This is the primary reason why the `exposedObjects` list specifies exactly which screens/agents/components to allow to be entered into the respective name space.

### Restrictions

You cannot load libraries that use a different version of the standard library than the loading app.

### Debugging aids

The `reflect` module includes a number of functions that are helpful:
 - `reflect.units`: the list of loaded libraries
 - `reflect.modules`: the list of Mix modules (name, prefixed with the library ID)
 - `reflect.screens`: the list of screens
 - `reflect.agents`: the list of agents
 - `reflect.components`: the list of components

## Declaring components to load in the meta data of screens

(Since PR1406.)

A screen can also declare modules to be loaded in the `_meta_` line.
 - **This is limited to screens only. In particular, components cannot declare further components in this way. This means that the screen needs to declare all loaded components in its meta data, even when these components are not top-level but first used inside other components of the screen.**
 - **Currently, only components can be loaded.** (You cannot load an agent a screen needs.)

The syntax is similar to `loader.load` but not exactly identical:

```
module screen
  _meta_
    { modType: "screen",
      loadComponents:
        [ [ <sources>,
            <libraries>,
            <exposedObjectsMeta>,
            <options>
          ],
          ...
        ]
    }
  ...
module end
```
Here, `<sources>` and `<libraries>` are the same lists as above, and `<options>` is also as above. The `<exposedObjectsMeta>` are simplified, though: This is just a list of:
 - either strings, in which case these are the modules to import
 - or objects `{ name: "moduleName", exposeAs: "exposeName" }` when the library defines a component with name "moduleName" but that module is to be exposed under a different name

Full example:
```
module screen
  _meta_
    { modType: "screen",
      loadComponents:
        [ [ [ {"type":"rmx", "scope":"global", "db":"designlib"} ],
                                                     // could be several DBs, used as search path
            [ "formfields", "buttons" ],             // the Mix libraries in these DBs to be loaded
            [ "comp_textField", "comp_OKbutton" ].   // the components to expose (under their original name)
            {}                                       // no options
          ],
          [ [ {"type":"rmx", "scope":"global", "db":"customerspecific"} ],
            [ "logos" ],
            [ { name: "comp_companyLogo", exposeAs: "comp_foo_companyLogo" } ],
                                                     // expose module with a different name
            {}
          ]
        ]
    }
  ...
module end
```

## Importing

Since PR1386 there is an advanced way to use loaded modules than just exposing them - you can now also *import* them. Exposing just enters the modules into registries, e.g. the registry of screens, and then operations working on the registered objects like screens can find the modules there. However, you cannot use the modules directly in your code. This disadvantage is avoided with a dynamic import.

Before you can import a module, you need to export it (which generates additional wrapper code), e.g.
```
module M
  _dynamicExport_
  ...
module end
```
Modules lacking this export directive cannot be imported. The `_dynamicExport_` directive can be placed anywhere between the toplevel phrases.

There are two import functions:
 - `_dynamicImport_`: this function works on *any* module, but you have to provide the type of the module
 - `_dynamicComponentImport_`: this function works only on component modules as the builder generates them. Such a module must provide meta data about the component (`_meta_` line). You need to pass the names of the component in-params.

### Dynamic import

The function is called like
```
_dynamicImport_(modSpace, name, type(T))
```
where
 - `modSpace` is either `global.modPhysical` or `global.modComponent` (note that you can also pass `global.modScreen` and `global.modAgent` but there is so far no application for this), and this is where the module to import is searched
 - `name` is the name in the form `<libID>-<modName>` for `modPhysical` (no exposing needed), or the exposed module name of the component for `modComponent` (i.e. you can only import modules that were exposed as components at load time, and if the module was renamed then, the import is done for the new name)
 - `type(T)` specifies the type of the module. Here,
     * `type` is a keyword, and
     * `T` has the form `P1 -> P2 -> ... -> PN -> O` where `P1` to `PN` are the types of the module parameters in the right order, and
     * `O` has the form of a record type `{ ..., x : X, ...}` where `x` is the `def` or `cell` to access, and `X` is the type of the `def` or the type of the link to the cell

Example: Let's assume we loaded a module `M` from library `mylib-123@daf3`:
```
module M(p : number, q : string)
  def description = "this is " + p + " and " + q
  cell double = 2 * p
module end
```
Now, you can import it with
```
def imp = _dynamicImport_(global.modPhysical,
                          "mylib-123@daf3.M",
                          type(number -> string -> { description:string, double:link(number) })
                         )
```
Now, `imp` has the passed type `number -> string -> { description:string, double:link(number) }`. Instantiate the module by calling `imp`:
```
def m = imp(13, "some example")
def descr = m.description
alias dbl = m.double
```

Hint: if you don't know the library ID (i.e. "mylib-123@daf3" in this example), and if there is no ambiguity regarding the module name because it is only defined by one library, you can use this piece of code to figure the ID out:
```
let libID =
  reflect.moduleQuery()
  |> stream.filter(info -> info.name == "M")
  |> stream.map(info -> info.libID)
  |> stream.first
```

### Dynamic component import

The function is called like
```
_dynamicComponentImport_(name, { inputs: [ "p1", "p2", ... ], outputs: [ "q1", "q2", ... ] })
```
(syntax since PR1639) where
 - `name` is the exposed name of the component
 - `[ "p1", "p2", ... ]` is the list of input parameter names, which must be constants. Note that these names must be given as *display names*
 - `[ "q1", "q2", ... ]` is the list of output parameter names, which must be constants. These names are the names of the output cells in the module `name`.

(The old syntax is still understood:
```
_dynamicComponentImport_(name, [ "p1", "p2", ... ])
```
The outputs are not declared, and must be available as a single cell `output`. For the view there must be a single cell `view`.)

It is required that the component module has the right `_meta_` line.

Example:
```
module C(alink:link(data), a:data)
  _meta_ {modType:"component",inParams:[{name:"a", displayName:"A", "type":"string"}],outParams:[{name:"b", displayName:"B", "type": "string"]}
  _dynamicExport_
  alias aalias = alink
  cell aparam = if (a?) a else aalias
  cell b = "the input is " + aparam
  cell _content_ : data = aparam
module end
```
Now, you can import it with
```
def imp = _dynamicComponentImport_("C", { inputs: [ "A" ], { outputs: [ "b" ] })
```
where "A" is the `displayName` in the `inParams` specification, and "b" the cell name of the output. Then, `imp` is a function
```
imp : link(data) -> data -> { b: link(data), _content_: link(data) }
```

Call `imp` to instantiate the component:
```
cell p = 10
def c = imp(link(p), undefined)
alias output = c.output
```