# Standard library - `track`

```
module track
  // Types and cases
  type sid = string     // session ID

  case remoteClient(websocket.client)
  type client = remoteClient

  // client
  def createRemote : data -> client
  def close : client -> null
  def write : client -> data -> null
  def writeClose : client -> null
  def read : client -> option(data)

  // request messages
  def msgSessionCreate_empty : data -> data
  def msgSessionCreate_thisExe : string -> data -> data
  def msgSessionCreate_searchExe : data -> data
  def msgCompileCreate : data -> data
  def msgSessionShare : sid -> data
  def msgSessionDestroy : sid -> data
  def msgSessionExtend_thisExe : sid -> string -> data
  def msgSessionExtend_sendCode : sid -> string -> data
  def msgAbout : sid -> data
  def msgCompileModules : sid -> data -> data
  def msgCompileRunPhrases : sid -> data -> data
  def msgCompileStore : sid -> data
  def msgCompileStore_sessionless : data -> data -> data
  def msgViewLoad : sid -> string -> data -> data
  def msgViewPush : sid -> string -> data -> data
  def msgViewPop : sid -> data
  def msgViewReset : sid -> data
  def msgViewReload : sid -> data
  def msgViewInvoke : sid -> string -> data -> data -> data -> data
  def msgViewInput : sid -> string -> data -> data
  def msgIntrospectionSpreadsheet : sid -> data -> data
  def msgSessionPoll : sid -> data

  // response messages
  def sessionOfResponse : data -> sid
  def newSessionOfResponse : data -> sid   // after msg_session_share
  def executableOfResponse : data -> string  // after msg_compile_store
  def errorsOfResponse : data -> data
  def cellMessagesOfResponse : data -> data
  def logMessagesOfResponse : data -> data
module end
```

## Basics

The track protocol allows it to create and control application sessions of the amp server. At the moment, this module only supports the use of the track protocol via websockets ("remote track"). Other communication methods are imaginable, however, in particular a local method that can only reach the same amp server.

The same resource management as for websockets is in place. In particular, track endpoints are bound to views, and are automatically deleted when the view is deleted.

Track sessions time out automatically, but it is preferred to send a `msgSessionDestroy` message when possible because the timeout is quite long.

## Types and cases

```
  type sid = string     // session ID

  case remoteClient(websocket.client)
  type client = remoteClient
```

Track sessions are identified by an ASCII string, here typed as `sid`.

There is currently only one kind of `client`, namely the `remoteClient` that uses websockets.

## Client

```
  def createRemote : data -> client
  def close : client -> null
  def write : client -> data -> null
  def writeClose : client -> null
  def read : client -> option(data)
```

With `createRemote` a client is created. The parameter is an object like:
```
  { baseURL: <string>,
    app: <string>,
    token: <string or OAuthToken>
  }
```
where
 - `baseURL´  is the `http` or `https` URL of the amp workspace, e.g. "https://staging.remixlabs.com/staging/amp"
 - `app` is the internal (encoded) name of the application to contact
 - `token` is the security token

Note that `baseURL`, `app` and `token` of the currently running app can be found in the environment that is obtained by calling `get_env()`.

The `close` function closes the client immediately. **Note that this function does not delete the session! It just closes the connection that can be re-opened later to pick up the still-existing session again.**

The `write(client,msg)` function writes `msg` via `client`. The message must be an object with one of the supported `_rmx_type`s. See the `msg*` functions like `msgViewLoad` to create request messages.

The `writeClose(client)` function writes a close message via `client`. The other side will respond with another close message, and then the connection has been orderly closed. This is the preferred way of closing the client.

The `read(client)` function reads a response message via `client`. The message is an object with `_rmx_type: "msg_response"`. The function returns `some(msg)` while the client is still open, and `null` when the client has got a close message.

## Request messages

```
  def msg... : ... -> data
```

See https://docs.google.com/document/d/1Q8DZsrVMceeDQ4hs2RNJP1FQoqlwDhz4kyhkwOVaDQc/ for the full documentation of the various track messages:

 - `msgSessionCreate_empty({actionPrefix})`: creates an empty session without code base, and optionally sets the `actionPrefix`. The code needs to be pushed into the session with one of the `msgSessionExtend` messages.
 - `msgSessionCreate_thisExe(id, {actionPrefix})`: creates a session that uses the executable with the given `_rmx_id` of `id` as code base. Optionally sets `actionPrefix`.
 - `msgSessionCreate_searchExe{actionPrefix})`: creates a session that searches the executable in the database. Optionally sets `actionPrefix`.
 - `msgCompileCreate(options)`: creates a compiler session where the code base initially only consists of the stdlib. The `options` are passed to the compiler.
 - `msgSessionShare(sid)`: shares the session by creating a second read-only session that watches the cell messages of the current session. In the response you can obtain the sid of the second session with `newSessionOfResponse`.
 - `msgSessionDestroy(sid)`: destroy the session
 - `msgSessionExtend_thisExe(sid, id)`: Sets the code base of the so-far empty session to the executable identified by the `_rmx_id` of `id`.
 - `msgSessionExtend_sendCode(sid, code)`: Sets the code base of the so-far empty session to the executable `code` (which must be a base64-encoding of the byte code)
 - `msgAbout(sid)`: requests information about the session and the compiler
 - `msgCompileModules(sid, modObj)`: compiles the modules in `modObj` which must look like `{mod1: { data: "module text" }, mod2: { data: "module text" }, ...}`.
 - `msgCompileRunPhrases(sid, phrases)`: compiles and runs the phrases in the array `phrases`, which is an array of strings.
 - `msgCompileStore(sid)`: stores the code base of the so-far compiled sources into the database. This creates an executable or library (depending on the compiler options). The `_rmx_id` of the created db object can be obtained with `executableOfResponse`.
 - `msgCompileStore_sessionless(options, modObj)`: creates a compiler session using `options`, compiles the modules in `modObj` like `msgCompileModules` would do, stores the code base like `msgCompileStore` would do, and finally destroys the session again. The `_rmx_id` of the created db object can be obtained with `executableOfResponse`.
 - `msgViewLoad(sid, moduleName, args)`: drops the current viewstack and initializes a fresh replacement by loading the screen `moduleName` with the given `args`.
 - `msgViewPush(sid, moduleName, args)`: pushes the screen `moduleName` with `args`
 - `msgViewPop(sid)`: pops the front view away
 - `msgViewReset(sid)`: drops the front view of the viewstack, and initializes a fresh front view by loading the screen again
 - `msgViewReload(sid)`: refreshes the spreadsheet in the front view of the viewstack
 - `msgViewInvoke(sid, name, env, arg, nextActions)`: invokes the action closure identified by `name` and  `env`, and passes the argument `arg` to it. Also, the list of next actions is set via `nextActions`
 - `msgViewInput(sid, name, value)`: sets the cell `name` to the given `value`
 - `msgIntrospectionSpreadsheet(filter)`: requests a description of the spreadsheet like `reflect.spreadsheet` returns it.
 - `msgSessionPoll(sid)`: actively polls for updates. This is normally not needed when used via websockets.

## Response messages

```
  def sessionOfResponse : data -> sid
  def newSessionOfResponse : data -> sid   // after msg_session_share
  def executableOfResponse : data -> string  // after msg_compile_store
  def errorsOfResponse : data -> data
  def cellMessagesOfResponse : data -> data
  def logMessagesOfResponse : data -> data
```

Also see https://docs.google.com/document/d/1Q8DZsrVMceeDQ4hs2RNJP1FQoqlwDhz4kyhkwOVaDQc/ for the full documentation of the responses.

A response message has various parts (which can be set together, e.g. an error with some cell messages):
 - the session ID, which can be obtained with `sessionOfResponse`
 - the most recent error, which can be obtained with `errorsOfResponse`. This is an object (or `undefined` if no error happened). The object has a field `message` with the textual error message.
 - the cell messages emitted, which can be obtained with `cellMessagesOfResponse`. This is an array of objects `{name: ..., value: ...}`.
 - The log messages emitted, which can be obtained with `logMessagesOfResponse`. This is an array of objects `{ severity: <string>, text: <string> }`. The `severity` is one of `"info", "warning", "error"`.

Only after `msgSessionShare`, there is a "new" session ID, which can be obtained via `newSessionOfResponse`.

Only after one of the `msgCompileStore` requests, there is the ID of the created executable or library, which can be obtained via `executableOfResponse`.