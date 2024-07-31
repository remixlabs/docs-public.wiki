# Special agent `_rmx_sessionAgent`

This is an agent available at the amp endpoint `/x/rcm/lib/wasm32-unknown-unknown/static-agents.mixexe`. Its purpose is to drive the compiler and to feed the virtual machine with the resulting binaries, so that you get something like a session.

The idea is that this agent is run in a VM as a long-running server that accepts requests via MQTT and passes results back via MQTT. In order to allow that sessions can execute code, the VM of the agent will spawn a second VM, the "target" VM, which is designated for any user code to be run.

Currently, this agent can only be executed client-side. There is nothing that makes it fundamentally impossible to also run it server-side, it is just that some interfaces are missing in amp.

## Parameters

 - `app`: the name of the target app that will run in the target VM
 - `compilerEnabled`: whether to enable the compiler (true or false)
    * if enabled, the agent can respond to `msg_compile_runPhrases`
    * if disabled, the `executable` parameter must be specified
 - `compilerOptions`: a map with compiler options, including
    * `lib_create` (bool): whether to create a library with the compiler (if false, an executable is created)
    * `lib_name` (string): if a lib is created: the name of the lib
    * `lib_version` (number): if a lib is created: the numeric version of the lib. Defaults to the current timestamp if omitted.
    * `lang_exposeInternals` (bool): whether to expose internal features of the compiler
    * `lang_warnings` (string): configures which warnings are printer
    * `lang_infos` (bool): whether to print info messages
    * `link_static` (bool): whether the created executable will be static
 - `database`: the database where to load binaries of the target app, and where to store new binaries. Basically two formats:
    * `{ "type": "rmx_remote", url: "<baseURL of amp>", db: "name of amp db" }`: accesses a db on the given amp server via HTTP. You'll need builder privileges on this amp server for this!
    * `{ "type": "rmx", scope: "global", db: "name of amp db" }`: access this local db (currently not possible when done client-side)
 - `variant`: the type of code to generate, either the empty string for QCode, or "WASM" for Wasm
 - `fwdOutput`: a bool whether to forward all output of the target VM so that it also appears as output of the agent VM. This flag is mainly for easier debugging.
 - `extraEnv`: a map of additional environment variables to pass to the target VM. By default, the target VM inherits the environment of the agent with a few necessary updates (e.g. `isAgent` is set to false).
 - `executable`: if there is no compiler, you can still run an executable. This param specifies which:
    * "" or omitted: do not run an executable
    * `AUTO`: the executable is searched in the db
    * the `_rmx_id` of the executable record
 - `localAgentsConfig`: whether to use the agentAgent for executing agents on demand in sub VMs. Possible values:
    * false: no agentAgent
    * true: start a new agentAgent
    * a string: the topic path where to find a running agentAgent
 - `onInitEcho`: the `_rmx_echo` string to include in responses when the payload VM is initialized
 - `noIntercept`: see Mix source code

## Output
 - `stdlibId` (string): the ID of the stdlib the compiler uses (only if the compiler is enabled)
 - `session` (string): the session ID
 - `sessionTopic` (string): the MQTT topic where messages for this session will be exchanged
 - `machine` (string): the ID of the target VM
 - `machineTopic` (string): the MQTT topic where messages for the target VM wil be exchanged

## Agent lifetime

When calling it, the agent will respond with the output object after 2-3 seconds. At this point, the session is created, but is not yet responsive, and the target VM has been started and is fully operational. The agent will also print a message
```
$idle_actions = [ { _rmx_type:"msg_view_invoke", name:"...", env:"..." } ]
```
This action needs to be invoked in order to make the agent fully responsive (NB. this is the same mechanism we use for "postponed actions".)

The agent VM now continues running, and will serve requests. It will do so until explicitly terminated.

The target VM also continues running with whatever code it is instructed to execute. The target VM is automatically stopped when the agent VM is terminated.

## Sending requests to the agent

The agent exepects non-retained messages on `<sessionTopic>/control`:
 - `msg_compile_runPhrases`

(Other messages types are a to-do.)


### `msg_compile_runPhrases`

```
{ _rmx_type: "msg_compile_runPhrases",
  phrases: [ "phrase1", "phrase2", ... ]
}
```


## Receiving responses from the VM / agent

For simplicity, any responses of the agent are published on the output topic of the target VM, i.e. `<machineTopic>/output`. If coming from the compiler, the responses carry more fields than usual:
```
{ _rmx_type: "msg_response",
  _rmx_echo: "echo string",     // if requested
  cellMessages: [ { name: "name", version: <v>, value: ... }, ... ]
  logMessages: [ { severity: "info", text: "the message" }, ... ]
  machine: ...,
  session: ...,
  org: ...,
  workspace: ...,
  responseTo: "name of last request",
  warnings: [ warning1, ... ]    // can be omitted
  errors: error                  // if an error occurred
}
```

Warnings and errors have the common format
```
{ code: "string code",
  class: "string class",
  message: "error/warning messahe",
  params: { ... },
  location: [ "file", start_line, start_col, end_line, end_col ]
}
```
