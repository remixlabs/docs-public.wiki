# Extra core library `driver` - `compilerBuild`

```
module compilerBuild
  // Types
  type mixcOptions =    // a subset of compilerDriver.options
    { lib_autoExpose: bool,
      lib_autoExport: bool,
      exe_ignoreOnDemandLibs: bool,
      lang_exposeInternals: bool,
      lang_warnings: string,
      lang_infos: bool,
      link_static: bool  // ignored for targetLibs
    }

  type buildRequest =
    { database: db.database,
      app: string,
      part: option(string),
      options: mixcOptions,
      variant: string,
      targetLibs: array(string),         // = make these libs
      targetExe: option(array(string)),  // = make main exe linked with these libs
      // (null = make no exe, some([]) = make an exe linked with all libs)
      targetSAExes: array(string),       // = make these standolone exes, each
      // linked with the lib of the same name
      extraLibs: array(compiler.libID),
      linkParts: array(string),          // other parts to link into dyn exes
      stopOnFirstError: bool
    }
  type buildProgress =
    { libs: map(compilerDriver.res(compiler.libraryInDB)),
      exes: map(compilerDriver.res(compiler.executableInDB))  // key is an exeKey
    }

  // Compiler options
  def options : null -> mixcOptions

  // Progress
  def emptyProgress : buildProgress

  // Build request
  def request : db.database -> string -> string -> buildRequest
  def setPart : string -> buildRequest -> buildRequest
  def setOptions : mixcOptions -> buildRequest -> buildRequest
  def setStopOnFirstError : bool -> buildRequest -> buildRequest
  def useExtraLibs : array(compiler.libID) -> buildRequest -> buildRequest
  def linkParts : array(string) -> buildRequest -> buildRequest
  def buildLibraries : array(string) -> buildRequest -> buildRequest
  def buildMainExe : buildRequest -> buildRequest
  def buildMainExeOnlyFrom : array(string) -> buildRequest -> buildRequest
  def buildStandaloneExes : array(string) -> buildRequest -> buildRequest

  // Execute
  def execOn : appstate -> buildRequest -> buildProgress -> [ buildProgress, bool ]
  def execute : appstate -> buildRequest -> [ buildProgress, bool ]
  def execEmbedImports : appstate -> buildRequest -> db.database -> [ buildProgress, bool ]
module end
```


## Types
```
  type mixcOptions =    // a subset of compilerDriver.options
    { lib_autoExpose: bool,
      lib_autoExport: bool,
      exe_ignoreOnDemandLibs: bool,
      lang_exposeInternals: bool,
      lang_warnings: string,
      lang_infos: bool,
      link_static: bool  // ignored for targetLibs
    }

  type buildRequest =
    { database: db.database,
      app: string,
      part: option(string),
      options: mixcOptions,
      variant: string,
      targetLibs: array(string),         // = make these libs
      targetExe: option(array(string)),  // = make main exe linked with these libs
      // (null = make no exe, some([]) = make an exe linked with all libs)
      targetSAExes: array(string),       // = make these standolone exes, each
      // linked with the lib of the same name
      extraLibs: array(compiler.libID),
      linkParts: array(string),          // other parts to link into dyn exes
      stopOnFirstError: bool
    }

  type buildProgress =
    { libs: map(compilerDriver.res(compiler.libraryInDB)),
      exes: map(compilerDriver.res(compiler.executableInDB))  // key is an exeKey
    }
```

The `mixcOptions` are a subset of the compiler options exposed by `compilerDriver`:
 - `lib_autoExpose`: whether to make screen, agents, and components globally visible
 - `lib_autoExport`: whether to add public defs and cells to the exported symbols
 - `exe_ignoreOnDemandLibs`: whether to ignore the `ondemand` headers of libraries when creating an executable. The `ondemand` header of the executable remains empty.
 - `lang_exposeInternals`: whether to make internal functions accessible
 - `lang_warnings`: the configuration string for warnings
 - `lang_infos`: whether to log info strings
 - `link_static`: whether to create static executables (this flag has no effect on creating libraries)

## Compiler options
```
  def options : null -> mixcOptions
```

The default options:
 - `lib_autoExpose` and `lib_autoExport`: true
 - other options: false, or empty

## Progress
```
  def emptyProgress : buildProgress
```

## Build request
```
  def request : db.database -> string -> string -> buildRequest
  def setPart : string -> buildRequest -> buildRequest
  def setOptions : mixcOptions -> buildRequest -> buildRequest
  def setStopOnFirstError : bool -> buildRequest -> buildRequest
  def useExtraLibs : array(compiler.libID) -> buildRequest -> buildRequest
  def linkParts : array(string) -> buildRequest -> buildRequest
  def buildLibraries : array(string) -> buildRequest -> buildRequest
  def buildMainExe : buildRequest -> buildRequest
  def buildMainExeOnlyFrom : array(string) -> buildRequest -> buildRequest
  def buildStandaloneExes : array(string) -> buildRequest -> buildRequest
```

These functions allow it make a complex build request. The functions are meant to be put into a pipeline, e.g.
```
let req =
  compilerBuild.request(database, app, variant)
  |> compilerBuild.setStopOnFirstError(true)
  |> compilerBuild.buildMainExe
```

`request(database, app, variant)`: creates the minimal request where the source and binary codes are in the passed `database`, and the build is for the passed `app` and the passed `variant`.

`setPart(p, req)`: set the part to `p`. The build is isolated from the other parts in the database except where configured.

`setOptions(opts, req)`: set the compiler options to `opts`.

`setStopOnFirstError(flag, req)`: sets whether to stop the build on first error. If this is not set, it is tried to go on with the build as much as possible.

`useExtraLibs(libs, req)`: the Mix code has access to the extra libraries `libs`. Also, the `libs` are linked into the executable.

`linkParts(parts, req)`: configures an exception from the isolation to the other parts. The given `parts` are linked into the executable. Note that the Mix code of the current parts **does not have access** to the code provided by the other `parts`, i.e. functions defined in these parts cannot be called. The given `parts` can, however, define screens and agents, which are globally exposed.

`buildLibraries(libs, req)`: requests to build the libraries `libs`, plus any required libraries.

`buildMainExe(req)`: requests to build the main executable from all libraries.

`buildMainExeOnlyFrom(libs, req)`: requests to build the main executable just from the libraries `libs`.

`buildStandaloneExes(targets, req)`: requests to build standalone executables for the given `targets`.


## Execute
```
  def execOn : appstate -> buildRequest -> buildProgress -> [ buildProgress, bool ]
  def execute : appstate -> buildRequest -> [ buildProgress, bool ]
  def execEmbedImports : appstate -> buildRequest -> db.database -> [ buildProgress, bool ]
```

`execOn(appstate, req, prog)`: continues the request for `req`. The so-far available results are in `prog`, which is extended by any newly available results and returned. The `bool` flag says whether the execution was completely successful.

In any way the `buildProgress` output describes which parts of the build were successful, and which ran into errors. If successful, the newly created libraries and executables replace the older binaries, if any, in the database, i.e. the older binaries are deleted. If not completely successful, any new libraries and executables in the database are deleted, so that the older versions of these are kept in place.

`execute(appstate, req)`: same as `exeOn(appstate, req, emptyProgress)`.

`execEmbedImports(appstate, req, searchBase)`: This is a special build function that can link dynamically imported libraries into the executable. The imported libraries are searched in the database `searchBase` plus its siblings (i.e. databases of the same kind with different names). The generated code is put, however, into `req.database` as usual.

Embedding works only if:
 - the request must be for a `part` - this is needed because each import is represented as another part in the database
 - the request must be to build a non-static main executable
   * support for static executables might be added later
   * if standalone executables are also requested, dynamic imports are **not** resolved for these

The import libraries are freshly compiled, so that any incompatibilities regarding the stdlib do not matter.