# Standard library - `vm`

PR1831: A few functions were moved to `compilerREPL`.

```
// VM statistics
def memstats : null -> data

// VM preferences
type preferences =
  { agentVariant: string
  }
def defaultPreferences : preferences
def loadPreferences : db.database -> [preferences, db.recordID]
def savePreferences : appstate -> db.database -> [preferences, db.recordID] ->
                      null

// Additional VMs - Types
case syncFFI(appstate -> array(data) -> data)
case asyncFFI(appstate -> array(data) -> co.channel(result(string,data)))
type ffi = syncFFI | asyncFFI

type config =
  { app: string,
    variant: string,
    interceptFFI: map(ffi),
    interceptDynloadFFI: bool,
    subscribeToOutput : bool,
    extraEnv : map(data),
    session: string
  }
type connector
type cellMsg =
  { name: string,
    version: string,
    value: data
  }
type logMsg =
  { severity: string,
    text: string
  }
type output =
  { cellMessages: array(cellMsg),
    logMessages: array(logMsg),
    warnings: array(data),
    errors: data,
    session: string,
    machine: string,
    org: string,
    workspace: string
    // optionally: _rmx_echo
  }

// Additional VMs - Basics
def config : null -> config
def create : appstate -> config -> connector
def destroy : appstate -> connector -> null
def outputStream : connector -> stream(output)
def outputEcho : output -> option(string)
def outputError : output -> option(map(data))
def outputValue : string -> output -> result(map(data), option(cellMsg))
def outputFind : string -> option(string) -> stream(output) ->
                 result(map(data), option(cellMsg))
def forwardOutput : appstate -> connector -> null

// Additional VMs - send code
def sendCode : appstate -> connector -> array(compiler.libraryAtTopic) ->
               compiler.executableAtTopic -> option(string) -> bool -> null

// Additional VMs - interactions
def load : appstate -> connector -> string -> array(data) -> null
def invoke : appstate -> connector -> string -> data -> data ->
             array(data) -> map(data) -> null
def introspect_spreadsheet : appstate -> connector -> data -> null
def introspect_debug : appstate -> connector -> string -> array(data) -> null
```