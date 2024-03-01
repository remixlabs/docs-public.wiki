# Standard library - `slateDyn`

Since PR 1026 (called `symbolMeshDyn` originally).

```
module slateDyn
  def register : appstate -> string -> slate.mesh -> null              // changed in PR1102
  def registerWithUpdate : appstate -> string -> slateDef.mesh -> messaging.topic -> null  // since PR1102
  def registerAgent : appstate -> string -> slateDef.mesh -> null      // since PR1201
  def registerComponent : appstate -> string -> slateDef.mesh -> null  // since PR1201
  def loadCollections : appstate -> map(data) -> array(string) -> null // since PR1228
module end
```

Registrations are not persistent and only in effect the lifetime of the current session.  It is recommended to do registrations from the `_rmx_init` screen which is loaded at app startup.

## Screens

Calling `slateDyn.register(appstate, screen, m)` makes that the mesh `m` is used to serve the screen passed in the `screen` parameter. No compilation is needed. The registry is, however, not permanent, and is only in effect until the end of the current session.

Serving means that the screen can be loaded, and that it is possible to push to it. The screen also appears in the module registry exposed by the `reflect` module.

When `register(m2)` is called, and `m2` defines the same screen as `m`, the new definition overrides the old one for any new pushes. It is allowed that a screen re-registers itself with a newer version.

The execution of such registered screens is slower than compiled screens.

The call `slateDyn.registerWithUpdate(appstate, screen, m, topic)` additionally also arranges that updated versions of the mesh can be made live by publishing a message on the given `topic`. The `topic` string is normally a session topic as returned by `messaging.sessionTopic`. The message contains the exported new version of the mesh. Important: the updated mesh should be directly derived from the original mesh by adding further tiles, by connecting or disconnecting them. It should be avoided to create a new mesh because the updater can then not recognize the difference correctly.

## Agents

Meshes can also be used as agents. In this case, the mesh should include a node for output parameters. Use `registerAgent(appstate, agentName, mesh)` to do the registration which must be done in an `_rmx_init` screen.

## Components

Meshes can be registered as components: `registerComponent(appstate, compName, mesh)`. The mesh should include a screen node to return the DOM, and a node for the output parameters.

After that, the mesh is used when a component for `compName` is instantiated by another mesh.

## Loading collections dynamically
```
  def loadCollections : appstate -> map(data) -> array(string) -> null // since PR1228
```

The function is called like `loadCollections(appstate, sources, collections)` and loads the `collections` from `sources`. After the load the components in the collections can be instantiated by the mesh (see `slateDef.createComponentInstanceV2` for how to specify the collection).

The `sources` map associates each collection with a source as understood by `loader.load`, e.g.
```
{ "foo": { "type": "rmx", "scope": "global", "db": "bar" }}
```
means that collection `foo` can be found in database `bar`. By default, the code for `foo` is expected in the library `Symbols`. If the code is to be loaded from a different library, this can be set in the `library` field, e.g.
```
{ "foo": { "type": "rmx", "scope": "global", "db":"bar", "library":"Specials" }}
```

Since PR1430, you can also name the collections like `<dbname>/<libname>` (i.e. database name and library name are separated with a slash character), and in this case the collection is taken from this library found in this database (unless overridden in the `sources` map, which takes precedence).

### Example

This shows the 3 ways of loading next to each other

```
def collsInfo = {
    // loads the Symbols
    "col1": { "type": "rmx", "scope": "global", "db": "slate-demo" }
    // loads a named screen from a db
    "col2": { "type": "rmx", "scope": "global", "db": "slate-demo", "library": "mylib" }
}

do {
  let _ = slateDyn.loadCollections(appstate, collsInfo, [
    "col1", 
    "col2", 
    "otherdb/formcontrols"      // loads db/lib without further specification 
  ]);
  
  let comp1 = "coll_col1__comp_Symbols_myscreen";
  let comp2 = "coll_col2__comp_mylib_myscreen";
  let comp3 = "coll_otherdb/formcontrols__comp_formcontrols_myscreen";
  
  let slate1 = slateDef.createComponentInstance(mesh, comp1);
  ...
}
```
### Deriving Collections information automatically

The collections used in an exported mesh can be derived automatically using `slateDef.importCollections`.

For example, for an exported mesh, this code snippet should be used:

```
do {
    slateDef.importCollections(m) 
        |> slateDyn.loadCollections(appstate, {});
        
    let mesh = slateDef.importMesh(m);
    // then e.g.:
    slateDyn.register(appstate, "page", mesh);
}
```
