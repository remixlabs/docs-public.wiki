# Extra core library `driver` - `compilerDriver`

```
module compilerDriver
  // Since PR1831

  // Types
  type options =
    { lib_create : bool,
      lib_name : string,
      lib_version : number,
      lib_autoExpose : bool,
      lib_autoExport : bool,
      exe_ignoreOnDemandLibs : bool,
      lang_exposeInternals : bool,
      lang_warnings : string,
      lang_infos : bool,
      link_static : bool
      // extra_core_libs: this is actually implemented in amp at the moment,
      // so doesn't make sense to add here
    }

  type config =
    { app : string,
      variant : string,
      options : options,
      database : db.database,
      libFilter: option([string, string]),
      sendAllLibVersions: bool
    }

  type session
  type res(T)

  // Constructors
  def options : null -> options
  def config : null -> config

  // Result combinators
  def success : string -> S -> res(S)
  def simpleError : string -> string -> res(S)
  def andThen : (S -> res(T)) -> res(S) -> res(T)
  def resMap : (S -> T) -> res(S) -> res(T)
  def resConcat : array(res(T)) -> res(array(T))
  def anyway : (null -> res(T)) -> res(S) -> res(S)
  def toResult : res(T) -> result(string, T)
  def getPayload : res(T) -> T

  // Stdlib
  def getStdlibId : appstate -> compiler.libID

  // Sessions
  def createSessionRes : appstate -> config -> res(session)
  def createSession : appstate -> config -> session
  def createSessionWithLibsRes : appstate -> config ->
                                 array(compiler.libraryInDB) -> res(session)
  def createSessionWithLibs : appstate -> config ->
                              array(compiler.libraryInDB) -> session
  def destroySessionRes : appstate -> session -> res(null)
  def destroySession : appstate -> session -> null
  def preferLibrary : appstate -> session -> compiler.libraryInDB -> null

  // Configuration for publishing
  def pubConfig : session -> compiler.pubMode -> compiler.pubMode -> compiler.pubConfig
  def getLibTopic : compiler.pubConfig -> string -> string -> [string, string]
  def getExeTopic : compiler.pubConfig -> string -> db.recordID -> [string, string]
  def getExeMetaTopic : compiler.pubConfig -> string -> string

  // Publish libs and exes
  def publishLibInDB : appstate -> compiler.pubConfig ->
                       compiler.libraryInDB ->
                       compiler.libraryAtTopic
  def publishExeInDB : appstate -> compiler.pubConfig ->
                       compiler.executableInDB ->
                       compiler.executableAtTopic
  def restoreSharedLibrary : appstate -> compiler.pubConfig -> string -> string ->
                             option(compiler.libraryAtTopic)
  def restoreSharedExecutable : appstate -> compiler.pubConfig -> string -> db.recordID ->
                                option(compiler.executableAtTopic)
  def publishRequiredLibsRes : appstate -> session -> compiler.pubConfig -> array(string) ->
                               res(array(compiler.libraryAtTopic))
  def publishRequiredLibs : appstate -> session -> compiler.pubConfig -> array(string) ->
                            array(compiler.libraryAtTopic)

  // Remove published libs and exes
  def removeLibrary : appstate -> compiler.pubConfig -> compiler.libraryAtTopic -> null
  def removeExecutable : appstate -> compiler.pubConfig -> compiler.executableAtTopic -> null
  def removeSharedLibsNoLongerRequired : appstate -> compiler.pubConfig ->
                                       array(compiler.executable) ->
                                       array(compiler.executable) -> null

  // Getting the standard library
  def getStdlibPropsRes : appstate -> session -> res(compiler.library)
  def getStdlibProps : appstate -> session -> compiler.library
  def publishStdlibRes : appstate -> session -> res(compiler.libraryAtTopic)
  def publishStdlib : appstate -> session -> compiler.libraryAtTopic
  def saveStdlibRes : appstate -> session -> res(compiler.libraryInDB)
  def saveStdlib : appstate -> session -> compiler.libraryInDB

  // Sending Mix code to the compiler
  def compilePhrasesRes : appstate -> session -> array(string) -> res(null)
  def compilePhrases : appstate -> session -> array(string) -> null
  def compileModulesRes : appstate -> session -> map(string) -> res(null)
  def compileModules : appstate -> session -> map(string) -> null

  // Analyze Mix source code to get the list of imports:
  def importsRes : appstate -> session -> map(string) -> res(map(array(string)))
  def imports : appstate -> session -> map(string) -> map(array(string))

  // Requesting compiled code
  type libAuxProps =
    { ruleHash: string,
      part: option(string)
    }
  def emptyLibAuxProps : libAuxProps
  type exeAuxProps =
    { ruleHash: string,
      part: option(string),
      name: compiler.exeName
    }
  def emptyExeAuxProps : exeAuxProps
  def publishLibraryRes : appstate -> session -> res(compiler.libraryAtTopic)
  def publishLibrary : appstate -> session -> compiler.libraryAtTopic
  def saveLibraryRes : appstate -> session -> libAuxProps -> res(compiler.libraryInDB)
  def saveLibrary : appstate -> session -> libAuxProps -> compiler.libraryInDB
  def publishExecutableRes : appstate -> session -> res(compiler.executableAtTopic)
  def publishExecutable : appstate -> session -> compiler.executableAtTopic
  def saveExecutableRes : appstate -> session -> exeAuxProps -> res(compiler.executableInDB)
  def saveExecutable : appstate -> session -> exeAuxProps -> compiler.executableInDB

module end
```

## Types
```
  type options =
    { lib_create : bool,
      lib_name : string,
      lib_version : number,
      lib_autoExpose : bool,
      lib_autoExport : bool,
      exe_ignoreOnDemandLibs : bool,
      lang_exposeInternals : bool,
      lang_warnings : string,
      lang_infos : bool,
      link_static : bool
      // extra_core_libs: this is actually implemented in amp at the moment,
      // so doesn't make sense to add here
    }

  type config =
    { app : string,
      variant : string,
      options : options,
      database : db.database,
      libFilter: option([string, string]),
      sendAllLibVersions: bool
    }

  type session
  type res(T)
```

The type `options` describes the compiler options:
 - `lib_create`: if true, the compiler session will be used to create a library. Otherwise, the product will be an executable.
 - `lib_name`, `lib_version`: the name and version of the library to create. If `lib_version == 0`, the version number is automatically picked.
 - `lib_autoExpose`: whether to expose any screens, agents, and components of the library. If true, the screens/agents/components of the library will be added to the list of visible modules (e.g. screens can be pushed to, agents can be called etc.). If false, this is not done, and it is the user's task to expose explicitly (e.g. via `loader.load`).
 - `lib_autoExport`: whether to export any defs and cells of the library. If true, all non-private defs and cells are visible and usable from outside. If false, none of the defs and cells are visible.
 - `exe_ignoreOnDemandLibs`: if false, executables include a meaningful `ondemand` header gathered up from the code. If true, the `ondemand` header is empty.
 - `lang_warnings`: which warnings to emit
 - `lang_infos`: whether to emit messages which defs and cells have been defined
 - `link_static`: whether the executable will be statically linked

The type `config` describes the session configuration:
 - `app`: which app is being compiled. This is mainly used for populating the `app` field of libraries and executables.
 - `variant`: the variant (e.g. "" for QCode)
 - `libFilter`: if set, only libraries in the db are visible to the current session when they fulfil this condition. The condition is `some([ name, value ])` meaning that only db records are visible where a field `name` has the passed `value`.
 - `sendAllLibVersions`: there are occasionally several versions of a particular lib, distinguished by a version number. If this setting is false, only the library with the highest version number is visible in the compiler session. If true, all libraries are visible.

The type `session` is used for instances of compiler sessions.

The type `res(T)` is a special `result`-like type wrapping values of type `T`. Error messages are available in structures form. Log messages accumulate.

## Constructors
```
  def options : null -> options
  def config : null -> config
```

`options()` and `config()` return the defaults for the `options` and `config` types, resp.

## Result combinators
```
  def success : string -> S -> res(S)
  def simpleError : string -> string -> res(S)
  def andThen : (S -> res(T)) -> res(S) -> res(T)
  def resMap : (S -> T) -> res(S) -> res(T)
  def resConcat : array(res(T)) -> res(array(T))
  def anyway : (null -> res(T)) -> res(S) -> res(S)
  def toResult : res(T) -> result(string, T)
  def getPayload : res(T) -> T
```

`success(lastRequest, v)`: wraps the value `v`. The `lastRequest` string can also be set.

`simpleError(lastRequest, msg)`: is an error message

`andThen(f, r)`: if `r` is successful, `f` is called with the wrapped value. If `r` is an error, `f` is NOT called.

`resMap(f, r)`: maps the wrapped value of `r` with `f`

`resConcat(a)`: concatenates the results of an array `a`. If there is an error in `a`, only the error is returned. Otherwise, all elements of `a` are successful, and are returned as wrapped array. - Log messages are concatenated independently of the success status.

`anyway(f, r)`: calls `f()` no matter whether `r` is successful or erroneous, and returns `r`.

`toResult(r)`: converts `r` into a `result` value (essentially dropping all logs etc.)

`getPayload(r)`: return the wrapped value (or fail)

## Stdlib
```
  def getStdlibId : appstate -> compiler.libID
```

`getStdlibId(appstate)` returns the ID of the stdlib as produced by the connected compiler.

## Sessions
```
  def createSessionRes : appstate -> config -> res(session)
  def createSession : appstate -> config -> session
  def createSessionWithLibsRes : appstate -> config ->
                                 array(compiler.libraryInDB) -> res(session)
  def createSessionWithLibs : appstate -> config ->
                              array(compiler.libraryInDB) -> session
  def destroySessionRes : appstate -> session -> res(null)
  def destroySession : appstate -> session -> null
  def preferLibrary : appstate -> session -> compiler.libraryInDB -> null
```

`createSession(appstate, config)` creates a new session and returns it. This involves scanning the database for libraries that are made visible in the session.

`createSession(appstate, config, libs)` also creates a new session. However, this function doesn't scan the database for libraries, and just makes the libraries passed in `libs` visible to the session.

`destroySession(appstate, s)` destroys session `s`.

`preferLibrary(appstate, s, lib)`: Adds `lib` to the list of preferred libraries. If a library with the same ID as `lib` is needed, this version will be taken. Preferred libraries are only used by functions for which it is documented.

## Configuration for publishing
```
  def pubConfig : session -> compiler.pubMode -> compiler.pubMode -> compiler.pubConfig
  def getLibTopic : compiler.pubConfig -> string -> string -> [string, string]
  def getExeTopic : compiler.pubConfig -> string -> db.recordID -> [string, string]
  def getExeMetaTopic : compiler.pubConfig -> string -> string
```

`pubConfig(s, libMode, exeMode)`: creates a new configuration for session `s` where `libMode` is the mode for libraries, and `exeMode` is the mode for executables. The publish configuation is used for computing the topic path where libs and exes are published, as these paths are different for private and for shared binaries.

`getLibTopic(pc, variant, lib_id)`: get the topic paths for code and meta data (of libraries). The topic path for meta data can be the empty string if meaningless.

`getExeTopic(pc, variant, rmx_id)`: get the topic paths for code and meta data (of executables). The topic path for meta data can be the empty string if meaningless.

`getExeMetaTopic(pc, dataTopic)`: get the topic path for meta data of executables, given the topic path for code is available. The result can be the empty string if meaningless.

## Publish libs and exes
```
  def publishLibInDB : appstate -> compiler.pubConfig ->
                       compiler.libraryInDB ->
                       compiler.libraryAtTopic
  def publishExeInDB : appstate -> compiler.pubConfig ->
                       compiler.executableInDB ->
                       compiler.executableAtTopic
  def restoreSharedLibrary : appstate -> compiler.pubConfig -> string -> string ->
                             option(compiler.libraryAtTopic)
  def restoreSharedExecutable : appstate -> compiler.pubConfig -> string -> db.recordID ->
                                option(compiler.executableAtTopic)
  def publishRequiredLibsRes : appstate -> session -> compiler.pubConfig -> array(string) ->
                               res(array(compiler.libraryAtTopic))
  def publishRequiredLibs : appstate -> session -> compiler.pubConfig -> array(string) ->
                            array(compiler.libraryAtTopic)
```

`publishLibInDB(appstate, pc, lib)`: publishes the library `lib` according to the configuration `pc`. 

`publishExeInDB(appstate, pc, exe)`: publishes the executable `exe` according to the configuration `pc`. 

`restoreSharedLibrary(appstate, pc, variant, lib_id)`: if `pc` selects shared storage for libraries, and a library is available at a shared place, the library will be restored.

`restoreSharedExecutable(appstate, pc, variant, rmx_id)`: if `pc` selects shared storage for executable, and an executable is available at a shared place, the executable will be restored.

`publishRequiredLibs(appstate, s, pc, req_lib_ids)`: The libraries identified by the IDs in `lib_ids` are published according to `pc`. The libraries are looked up in this order:
 - first, it is checked whether the lib is a preferred library (see above)
 - second, it is checked whether the lib was found in the db at session creation time
 - third, the stdlib is, if needed, freshly obtained from the compiler

## Remove published libs and exes
```
  def removeLibrary : appstate -> compiler.pubConfig -> compiler.libraryAtTopic -> null
  def removeExecutable : appstate -> compiler.pubConfig -> compiler.executableAtTopic -> null
  def removeSharedLibsNoLongerRequired : appstate -> compiler.pubConfig ->
                                       array(compiler.executable) ->
                                       array(compiler.executable) -> null
```

`removeLibrary` and `removeExecutable` compute the right topic path for the lib or exe, and remove it from there.

`removeSharedLibsNoLongerRequired(appstate, pc, keepExes, delExes)`: removes libraries that are required by `delExes` except that libraries required by `keepExes` are kept as-is.

## Getting the standard library
```
  def getStdlibPropsRes : appstate -> session -> res(compiler.library)
  def getStdlibProps : appstate -> session -> compiler.library
  def publishStdlibRes : appstate -> session -> res(compiler.libraryAtTopic)
  def publishStdlib : appstate -> session -> compiler.libraryAtTopic
  def saveStdlibRes : appstate -> session -> res(compiler.libraryInDB)
  def saveStdlib : appstate -> session -> compiler.libraryInDB
```

`getStdlibProps(appstate, s)`: get the stdlib without code from the compiler.

`publishStdlib(appstate, s)`: publish the code of the stdlib at a session-specific topic. NB. It is currently not possible to pass a `pubConfig`. As a workaround, you can save the library to the db, and publish from there (`publishLibInDB`).

`saveStdlib(appstate, s)`: save the lib including code into the db.

## Sending Mix code to the compiler
```
  def compilePhrasesRes : appstate -> session -> array(string) -> res(null)
  def compilePhrases : appstate -> session -> array(string) -> null
  def compileModulesRes : appstate -> session -> map(string) -> res(null)
  def compileModules : appstate -> session -> map(string) -> null
```

`compilePhrases(appstate, s, phrases)`: sends an array of Mix `phrases` to the session `s`.

`compileModules(appstate, s, modules)`: sends a map of Mix `modules` to the session `s`.

## Analyze Mix source code to get the list of imports
```
  def importsRes : appstate -> session -> map(string) -> res(map(array(string)))
  def imports : appstate -> session -> map(string) -> map(array(string))
```

`imports(appstate, s, { mod1: text1, mod2: text2, ... }` parses the modules given by source code. Returns a map
`{ mod1: [ import1, import2, ... ], mod2: [ import1, import2, ... ] }`.

## Requesting compiled code
```
  type libAuxProps =
    { ruleHash: string,
      part: option(string)
    }
  def emptyLibAuxProps : libAuxProps
  type exeAuxProps =
    { ruleHash: string,
      part: option(string),
      name: compiler.exeName
    }
  def emptyExeAuxProps : exeAuxProps
  def publishLibraryRes : appstate -> session -> res(compiler.libraryAtTopic)
  def publishLibrary : appstate -> session -> compiler.libraryAtTopic
  def saveLibraryRes : appstate -> session -> libAuxProps -> res(compiler.libraryInDB)
  def saveLibrary : appstate -> session -> libAuxProps -> compiler.libraryInDB
  def publishExecutableRes : appstate -> session -> res(compiler.executableAtTopic)
  def publishExecutable : appstate -> session -> compiler.executableAtTopic
  def saveExecutableRes : appstate -> session -> exeAuxProps -> res(compiler.executableInDB)
  def saveExecutable : appstate -> session -> exeAuxProps -> compiler.executableInDB
```

The type `libAuxProps` describes additional properties to set in libraries when saving to the db. Similarly, `exeAuxProps` are additional properties for executables.

`publishLibrary(appstate, s)`: publish the compiled code at a session-specific topic as library. NB. It is currently not possible to pass a `pubConfig`. As a workaround, you can save the library to the db, and publish from there (`publishLibInDB`).

`saveLibrary(appstate, s, aux)`: save the compiled code to the db as library.

`publishExecutable(appstate, s)`: publish the compiled code at a session-specific topic as executable. NB. It is currently not possible to pass a `pubConfig`. As a workaround, you can save the executable to the db, and publish from there (`publishExeInDB`).

`saveExecutable(appstate, s, aux)`: save the compiled code to the db as executable.