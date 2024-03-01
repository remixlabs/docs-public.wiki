# Standard library - `compiler`

Since PR 1306.

Note that so far all of the functions are available, even if the full Mix compiler is not part of the deployment (like on the mobile device). That's because these functions have been (re-)implemented in amp.

```
module compiler
  type libID = string
  // <name>-<version>@<hash>

  type library =
    { _rmx_id : db.recordID,
      id : libID,
      name : string,
      requires : array(libID),
      stdlib : libID,
      modules : array(string)
    }

  def libraryScan : db.database -> stream(library)
  def libraryMap : db.database -> map(library)
  def libraryClosure : map(library) -> array(libID) -> result(string, array(libID))

  type createExeFromLibsOpts =
    { deleteOtherExecutables: bool
    }

  def createExeFromLibs : appstate -> createExeFromLibsOpts -> db.database ->
                          map(library) -> array(libID) ->
                          result(string, db.recordID)
module end
```

## Scanning databases for libraries

By calling `libraryScan(db)` or `libraryMap(db)` the referenced database is scanned for Mix libraries, and the available libraries are returned as stream or map, respectively. The map is keyed by the `id`.

Example:
```
> compiler.libraryMap()
$value : map(compiler.library)
$value = 
{ Constants-20220413145804@3da08a2f15c8260825148e9761912c8c: 
    { _rmx_id: db.makeRef("PTO0hoijcdJO8rR1aE7Th358N2pb778f"),
      id: "Constants-20220413145804@3da08a2f15c8260825148e9761912c8c",
      modules: [ "Constants" ],
      name: "Constants",
      requires: [ "stdlib-1@5c46f02b5fe2b8a3571e643e908eb0be" ],
      stdlib: "stdlib-1@5c46f02b5fe2b8a3571e643e908eb0be" },
  Symbols-20220413145804@386430ba0eed3a5439d8e4ad5fabca68: 
    { _rmx_id: db.makeRef("soXZ7lbXvXgk9WudB4zmTzxzxb6Hvegu"),
      id: "Symbols-20220413145804@386430ba0eed3a5439d8e4ad5fabca68",
      modules: [ "comp_Symbols_testcomp" ],
      name: "Symbols",
      requires: [ "Constants-20220413145804@3da08a2f15c8260825148e9761912c8c",
                  "stdlib-1@5c46f02b5fe2b8a3571e643e908eb0be" ],
      stdlib: "stdlib-1@5c46f02b5fe2b8a3571e643e908eb0be" },
  gradient-20220413145804@7935e0d9626f83760806589a0403ce72: 
    { _rmx_id: db.makeRef("kw0FOl9b8lQmLQcijRxeVxlnfjQccQv2"),
      id: "gradient-20220413145804@7935e0d9626f83760806589a0403ce72",
      modules: [ "gradient" ],
      name: "gradient",
      requires: [ "Constants-20220413145804@3da08a2f15c8260825148e9761912c8c",
                  "stdlib-1@5c46f02b5fe2b8a3571e643e908eb0be" ],
      stdlib: "stdlib-1@5c46f02b5fe2b8a3571e643e908eb0be" },
  stdlib-1@5c46f02b5fe2b8a3571e643e908eb0be: 
    { _rmx_id: db.makeRef("oAqYbCgoeOCd3P1aTOjN3QWK6hmMNUFg"),
      id: "stdlib-1@5c46f02b5fe2b8a3571e643e908eb0be",
      modules: [ "$GLOBAL", "_rmx_debugShell", "agent", "array", "auth",
                 "binary", "bool", "builder", "calendar", "cells",
                 "circuitarray", "co", "color", "compiler", "container",
                 "crypto", "currency", "db", "debugger", "dom", "domSym",
                 "domUtil", "editorNode", "editorScreen", "editorTypes", "embed",
                 "env", "http", "loader", "logging", "macro", "map", "memo",
                 "messaging", "metrics", "number", "option", "passThrough",
                 "passThroughDOM", "query", "random", "reflect",
                 "reflectComponent", "regex", "registry", "result", "secrets",
                 "set", "slateComponent", "slateDef", "slateDyn", "slateDynRun",
                 "slateGen", "stream", "string", "testing", "track", "uniqArray",
                 "upgrade", "util", "viewstack", "vm", "wasm", "websocket", "xml" ],
      name: "stdlib",
      requires: [  ],
      stdlib: "stdlib-1@5c46f02b5fe2b8a3571e643e908eb0be" }
  }
```

Keep in mind that there can be several versions of each library in the db.

## Analyzing which libraries are required

The function `libraryClosure(m, libs)` expands `libs` to the full list of libraries that need to be available to run `libs`. Of course, this full list also includes `libs`, but in addition to these any required libraries are also returned. The returned array is sorted so that upstream libraries come first.

## Creating executables from libraries

`createExeFromLibs(appstate, options, database, m, libs)`: This function creates a new executable in the database so that the libraries `libs` are included plus any required libraries. The executable is created as dynamically linked object which means that the libraries are only referenced from but not copied into the executable.

`options`:
 - `deleteOtherExecutables`: if set to true, any other executables are deleted after the new executable could be created

On success, the reference to the newly created executable is returned.

Example:
```
> let m = compiler.libraryMap();
  compiler.createExeFromLibs(appstate,
      {deleteOtherExecutables:true}, null, m,
      [ "gradient-20220413145804@7935e0d9626f83760806589a0403ce72" ])
  |> result.get
$value : db.recordID
$value = db.makeRef("xTbVNtGQhjPZc67zAcWdByyeWR49uWlj")
```
