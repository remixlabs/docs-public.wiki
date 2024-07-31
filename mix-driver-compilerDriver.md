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
  def getPayload : res(T) -> T

  // Sessions
  def createSessionRes : appstate -> config -> res(session)
  def createSession : appstate -> config -> session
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

  // Requesting compiled code
  def publishLibraryRes : appstate -> session -> res(compiler.libraryAtTopic)
  def publishLibrary : appstate -> session -> compiler.libraryAtTopic
  def saveLibraryRes : appstate -> session -> res(compiler.libraryInDB)
  def saveLibrary : appstate -> session -> compiler.libraryInDB
  def publishExecutableRes : appstate -> session -> res(compiler.executableAtTopic)
  def publishExecutable : appstate -> session -> compiler.executableAtTopic
  def saveExecutableRes : appstate -> session -> res(compiler.executableInDB)
  def saveExecutable : appstate -> session -> compiler.executableInDB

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
 - `lang_warnings`: which warnings to emit
 - `lang_infos`: whether to emit messages which defs and cells have been defined
 - `link_static`: whether to executable will be statically linked