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

## Compiler options
```
  def options : null -> mixcOptions
```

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

## Execute
```
  def execOn : appstate -> buildRequest -> buildProgress -> [ buildProgress, bool ]
  def execute : appstate -> buildRequest -> [ buildProgress, bool ]
  def execEmbedImports : appstate -> buildRequest -> db.database -> [ buildProgress, bool ]
```
