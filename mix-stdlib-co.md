# Standard library - `co`

```
module co
  // creation of coroutines:
  type routine = <"co.routine">
  def create : (routine -> null) -> routine   // background routine
  def createFG : (routine -> null) -> routine // foreground routine
  def exit : null -> null
  def yield : null -> null

  // channels:
  type channel(T) = <"co.channel">(T)
  def channelCreate : null -> channel(T)
  def channelWait : channel(T) -> null
  def channelEmit : channel(T) -> T -> null
  def channelEmitEnd : channel(T) -> null
  def channelToStream : channel(T) -> T*
  def channelFromStream : T* -> channel(T)
  def channelOwn : channel(T) -> null

  // Control flow inversion:
  def channelFrom : ((T -> null) -> null) -> channel(T)
  def channelFromEH : ((T -> null) -> null) -> channel(result(rawErrorObject,T))   // since PR1403

  // Simple error handling
  def onError : (string -> routine -> null) -> routine -> routine
  def apply : (S -> T) -> S -> result(T,string)
  def fail : string -> A

  // Advanced error handling
  type rawLocs = <"co.rawLocs">
  type goLocation =
    [ #function: string,
      #file: string,
      #line: number
    ]
  type mixLocation =
    [ #locFile: string,
      #locFrom: [number, number],    // [line, col]
      #locTo: [number, number],      // [line, col]
      #repeat: number
    ]
  type rawErrorObject =
    { message: string,
      errorType: errorType,
      rawLocation: rawLocs,      // only one location
      rawBacktrace: rawLocs,     // the call stack
      goStack: array(goLocation)
    }
  type debugErrorObject =
    { message: string,
      errorType: errorType,
      rawLocation: rawLocs,     // only one location
      rawBacktrace: rawLocs,    // the call stack
      location: string,         // either location is non-empty, or mixStack
      mixStack: array(mixLocation),
      goStack: array(goLocation)
    }
  def onErrorRaw : (errorType -> string -> rawErrorObject -> routine -> null) ->
                   routine -> routine                                      // since PR1403
  def onErrorDebug : (errorType -> string -> debugErrorObject -> routine -> null) ->
                     routine -> routine                                    // since PR1403
  def failAgain : string -> rawErrorObject -> A                            // since PR1403
  def applyRaw : (S -> T) -> S -> result([string,rawErrorObject], T)       // since PR1403
  def applyDebug : (S -> T) -> S -> result([string,debugErrorObject], T)   // since PR1403

  // Time
  case timeout
  case terminated     // since PR1595
  def sleep : number -> null
  def applyWithTimeout : number -> (S -> T) -> S -> (result(string, T) | timeout | terminated) // since PR 1160, modified by PR1595

  // mutexes
  type mutex = <"co.mutex">
  def mutexCreate : null -> mutex
  def mutexLock : mutex -> null
  def mutexUnlock : mutex -> null
  def critical : mutex -> (null -> T) -> T

  // connect channels with live cells:
  def consume : T* -> T

  // publish/subscribe
  type pubsub(T)
  type subscription(T)
  def pubsubCreate : T -> pubsub(T)
  def pubsubConnect : pubsub(data) -> string -> null              // since PR#761
  def pubsubSubscribe : pubsub(T) -> subscription(T)
  def pubsubUnsubscribe : subscription(T) -> null
  def pubsubSend : pubsub(T) -> T -> null                         // since PR#761
  // def pubsubStream : subscription(T) -> T*                     // until PR#761
  def pubsubRecvStream : subscription(T) -> T*                    // since PR#761
  def pubsubRecvLength : subscription(T) -> number                // since PR#761
  // def pubsubLength : subscription(T) -> number                 // until PR#761
  // def pubsubPublish : pubsub(T) -> T -> null                   // until PR#761
  def pubsubSet : pubsub(T) -> T -> null                          // since PR#761
  // def pubsubLastValueStream : subscription(T) -> T*            // until PR#761
  def pubsubGotUpdate : subscription(T) -> bool                   // since PR#761
  def pubsubGet : pubsub(T) -> T
  def pubsubClose : pubsub(T) -> null

  // sliders
  // TODO, see co.mix for the time being

module end
```

## Creation of coroutines

```
  type routine = <"co.routine">
  def create : (routine -> null) -> routine
  def createFG : (routine -> null) -> routine
  def exit : null -> null
  def yield : null -> null
```

A coroutine is a concurrently running function. It is created with `co.create(f)` or `co.createFG(f)`. Only one coroutine can run at a time (no parallel execution). Also, a coroutine must deliberately pass control to another coroutine when it wants to allow other computations. A simple and unconditional way to do so is to call `co.yield()` (for other ways, see below).

A coroutine exits when
 - the function `f` returns, or
 - the coroutine calls `co.exit()`, or
 - the coroutine runs into a runtime error, or
 - the coroutine calls `fail(msg)` to artificially trigger a runtime error, or
 - the coroutine writes to a dead channel, or
 - the coroutine waits for data on a channel that is dead or owned by a different coroutine

When a coroutine exits, all owned channels die. See below for explanation when a channel is owned by a coroutine.

Coroutines are each marked with either "background" or "foreground" status. This has no bearing on how they execute, and does not change the fact that coroutines cannot run in parallel, but some track messages give you the option of waiting for all foreground routines to complete. The top-level coroutine initiated by an API call like `msg_view_invoke` is always foreground. You can explicitly create more foreground routines with `co.createFG` and `viewstack.scheduleFG`. `co.apply` and `viewstack.schedule` create coroutines that inherit their background-ness from their parent coroutine. Waiting for foreground routines to complete does _not_ wait for foreground routines that are blocked on a channel read, just foreground routines waiting on async FFI calls. (The former case would include a foreground push to another view, since the pushing coroutine uses a channel to wait until the view is popped. It wouldn't make sense to wait for this routine to finish since it is waiting on user action, not a computation/API call.)

## Channels

```
  type channel(T) = <"co.channel">(T)
  def channelCreate : null -> channel(T)
  def channelWait : channel(T) -> null
  def channelEmit : channel(T) -> T -> null
  def channelEmitEnd : channel(T) -> null
  def channelToStream : channel(T) -> T*
  def channelFromStream : T* -> channel(T)
  def channelOwn : channel(T) -> null
```

A channel is a fifo buffer that allows a coroutine to wait for more data when the buffer is empty. A channel is created with `co.channelCreate()` and is initially empty. You can append more data to the buffer with `co.channelEmit(ch,d)` or add an end marker with `co.channelEmitEnd(ch)`. Every coroutine is allowed to emit data to a channel.

Before PR#1539: Only one coroutine can wait for new data to appear in the buffer. This is done by either calling `channelWait(ch)`, or by getting a stream from the channel with `channelToStream(ch)` and then reading from the stream. When a second coroutine tries to wait for new data while the first one is still waiting, the first coroutine terminates, and the second coroutine is allowed to wait (this behavior is called "stealing a channel").

After PR#1539: Several coroutines can wait for new data to appear in the buffer. It is undefined which of the coroutines is woken up, however, when the data is eventually available.

There is a concept of ownership: A coroutine owns a channel while it is waiting for new data on the channel. Ownership connects the lifetime of the channel with the lifetime of the coroutine. This means that the channel dies when the coroutine exits. Also, ownership allows it to figure out when a channel is stolen.

Normally, the channel is only owned for the time of waiting for new data. Sometimes, it is advantageous to permanently connect a channel with a coroutine. In this case, `channelOwn` can be used to mark the channel as being permanently owned by the current coroutine.

### Automatic cleanup of channels and coroutines

When there is a pipeline of producers, transformers and consumers, the pipeline can be in some cases automatically cleaned up. The cleanup starts with the consumer. If the consumer coroutine exits, the channels it owns will die. These channels are fed with data by the next producer upstream. When this producer writes to the dead channel, the coroutine also automatically exits. By recursion, all upstream producers can terminate this way.

There is no automatic cleanup in the other direction. It is suggested to write end markers when a producer is about to exit, so the consumer can figure this out, and react on this.

## Control flow inversion

```
  def channelFrom : ((T -> null) -> null) -> channel(T)
  def channelFromEH : ((T -> null) -> null) -> channel(result(rawErrorObject,T))   // since PR1403
```

The function `co.channelFrom(emit -> <body>)` returns a channel with the data from the `emit(x)` calls in the function body. For example,
```
let ch = co.channelFrom(emit -> emit(1); emit(2));
co.channelToStream(ch) | stream.toArray
```

returns the array `[1, 2]`. 

The `(emit -> <body>)` function runs in a new coroutine. There are no provisions for catching and forwarding errors to the caller. However, there is another version `channelFromEH` that catches errors, and if it occurs, puts the error object into the channel.

## Simple error handling

```
  def onError : (string -> routine -> null) -> routine -> routine
  def apply : (S -> T) -> S -> result(T,string)
  def fail : string -> A
```

The `onError(f,r)` function adds the error handler `f` to the coroutine `r` and returns `r`. The error handler is invoked when a runtime error occurs. In this case, it is called as `f(msg,r)` where `msg` is the error message. 

`apply(f,arg)` runs `f(arg)` and returns `ok(result)` when the function `f` returns normally. On error, it returns `error(msg)`.

Note that `apply` creates a new coroutine for executing `f`. Since PR1475, this coroutine is placed into the same affinity group as the caller, which means that the scheduler tries hard to prevent that other coroutines can run when `f` is started or when `f` finishes. (Before this PR, this was not the case.) Since PR1595, the case is handled when the coroutine exits (e.g. it calls `co.exit()`). The reaction is that the calling coroutine terminates, too (i.e. termination propagates).

The function `fail(msg)` can be used to throw a runtime error (NB. this function is also available outside `co`, i.e. defined as global function).

## Advanced error handling
```
  type rawLocs = <"co.rawLocs">
  type goLocation =
    [ #function: string,
      #file: string,
      #line: number
    ]
  type mixLocation =
    [ #locFile: string,
      #locFrom: [number, number],    // [line, col]
      #locTo: [number, number],      // [line, col]
      #repeat: number
    ]
  type rawErrorObject =
    { message: string,
      errorType: errorType,
      rawLocation: rawLocs,      // only one location
      rawBacktrace: rawLocs,     // the call stack
      goStack: array(goLocation)
    }
  type debugErrorObject =
    { message: string,
      errorType: errorType,
      rawLocation: rawLocs,     // only one location
      rawBacktrace: rawLocs,    // the call stack
      location: string,         // either location is non-empty, or mixStack
      mixStack: array(mixLocation),
      goStack: array(goLocation)
    }
  def onErrorRaw : (errorType -> string -> rawErrorObject -> routine -> null) ->
                   routine -> routine                                      // since PR1403
  def onErrorDebug : (errorType -> string -> debugErrorObject -> routine -> null) ->
                     routine -> routine                                    // since PR1403
  def failAgain : string -> rawErrorObject -> A                            // since PR1403
  def applyRaw : (S -> T) -> S -> result([string,rawErrorObject], T)       // since PR1403
  def applyDebug : (S -> T) -> S -> result([string,debugErrorObject], T)   // since PR1403
```

The advanced error handlers receive more information where the error occurred, and not only the error message. There are two relevant types:
 - `rawErrorObject`: this record includes the location information only in the internal format of the VM (in `rawLocation` and `rawBacktrace`)
 - `debugErrorObject`: in addition to this, this record includes the decoded Mix stack with references to lines and columns in the source code

Note that constructing a `debugErrorObject` is very expensive.

`onErrorRaw` and `onErrorDebug` work very much like the simple `onError`, only that the callback function also receive a `rawErrorObject` or `debugErrorObject`, respectively.

`applyRaw` and `applyDebug` work very much like the simple `apply`, only that the result also contains `rawErrorObject` or `debugErrorObject`, respectively, besides the string message. One detail is a bit different, though. If the inner coroutine exits, this is not automatically propagated, and you can catch this case. It is indicated by setting the `errorType` field to `global.terminatedError`. 

You can use `failAgain` to throw another error after catching a first one, e.g.
```
co.applyRaw(f, arg)
|> ( ok(x) -> x
   | error([msg, errObj]) -> co.failAgain("caught this: " + msg, errObj)
   )
```
The effect is that the backtraces of both error paths are combined to a single one.

Note that `failAgain` terminates the current coroutine if the observed coroutine came to an end by termination.

## Time
```
  case timeout
  case terminated     // since PR1595
  def sleep : number -> null
  def applyWithTimeout : number -> (S -> T) -> S -> (result(string, T) | timeout | terminated) // since PR 1160, extended by PR1595
```

The function `sleep(n)` causes that the current coroutine stops for `n` seconds and then continues execution. The number `n` can be a fraction of a second (the precision depends on the type of VM).

`applyWithTimeout(tmo,f,arg)` runs `f(arg)` in a new coroutine and returns
 - `ok(result)` when the function `f` returns normally
 - `error(msg)` when the function ran into a run-time error
 - `timeout` when `n` seconds are over without returning or running into an error
 - `terminated` when the inner coroutine exits (new since PR1595)

In case of a timeout, the spawned coroutine isn't stopped. For reliable operation it is crucial that `f` does not include side effects as we cannot prevent them after returning from `applyWithTimeout`.

Also see `apply` for remarks what it means to run the function in a new coroutine.


## Mutexes

```
  type mutex = <"co.mutex">
  def mutexCreate : null -> mutex
  def mutexLock : mutex -> null
  def mutexUnlock : mutex -> null
  def critical : mutex -> (null -> T) -> T
```

A mutex is a lock that can only be hold by one coroutine at a time. The kind of mutexes provided here are simple, and neither provide recursive locking nor error-checking.

## Live cells

```
  def consume : T* -> T
```

Outside of a live cell, `co.consume(s)` simply returns the first element of the stream, or `undefined` at the end of the stream.

In a live cell, like
```
live cell c = co.consume(s)
```
sets the cell to the first element of the stream, and arranges that the expression is again evaluated when another element is available in the stream (which should be backed by a channel using `channelToStream`).

## Publish/subscribe
```
  type pubsub(T)
  type subscription(T)
  def pubsubCreate : T -> pubsub(T)
  def pubsubConnect : pubsub(data) -> string -> null              // since PR#761
  def pubsubSubscribe : pubsub(T) -> subscription(T)
  def pubsubUnsubscribe : subscription(T) -> null
  def pubsubSend : pubsub(T) -> T -> null                         // since PR#761
  // def pubsubStream : subscription(T) -> T*                     // until PR#761
  def pubsubRecvStream : subscription(T) -> T*                    // since PR#761
  def pubsubRecvLength : subscription(T) -> number                // since PR#761
  // def pubsubLength : subscription(T) -> number                 // until PR#761
  // def pubsubPublish : pubsub(T) -> T -> null                   // until PR#761
  def pubsubSet : pubsub(T) -> T -> null                          // since PR#761
  // def pubsubLastValueStream : subscription(T) -> T*            // until PR#761
  def pubsubGetStream : subscription(T) -> T*                     // since PR#761
  def pubsubGotUpdate : subscription(T) -> bool                   // since PR#761
  def pubsubGet : pubsub(T) -> T
  def pubsubClose : pubsub(T) -> null
```

### Types, and overall operation

The type `pubsub(T)` is a pubsub endpoint for messages with a payload of type `T`. You can directly publish to such an endpoint. For subscribing to it, you get a `subscription(T)` and open a stream of messages.

By default, a pubsub endpoint exists without name in the current session. You can, however, connect it with a named topic. The preferred way is to use the `messaging` module (see [messaging](stdlib-messaging)), which allows you to manage topic names in various scopes (view-local, session-local, and even routed via the broker). Internally, the `messaging` module calls `pubsubConnect(pubsub,topic)` to connect the endpoint with a topic in the broker (i.e. sending to the endpoint means to send to the broker, and subscribing means to subscribe at the broker).

Messages come in two flavors: retained messages and non-retained messages. The latter ones are simply forwarded to the current subscribers, and then forgotten. You can send these with `pubsubSend` and receive them with `pubsubRecvStream`.

If a message is retained, the last of these messages in the stream is stored. When a new subscriber is attached to the pubsub endpoint, the stored message is forwarded to the subscriber as first message, followed by any new versions of the retained message that are published.

More information: 
 - The [messaging](stdlib-messaging) module of the stdlib
 - [Interacting with the broker](interacting-with-broker): docs for accessing the broker outside Mix

### Creating and connecting

With `pubsubCreate(x)` a new internal pubsub endpoint is created. The value `x` is the initial last value.

With `pubsubConnect(pubsub,topic)` the endpoint is connected with the broker and the given `topic`. Topic paths must have a certain form (see the amp documentation). If the topic path starts with `/` it is taken as absolute topic path. You are then on your own to create a valid path. If the topic path starts with `$` a couple of automatic variables can be used (which expand to some prefix):
 - `"$workspace/<subtopic>"`: This topic can be connected by any authenticated user and by any app of the workspace
 - `"$wsUser/<subtopic>"`: This topic can be connected by the current user from any app of the workspace
 - `"$app/<subtopic>"`: This topic can be connected by any user that is allowed to open the current app
 - `"$user/<subtopic>"`: This topic can be connected by the current user from the current app
 - `"$session/<subtopic>"`: This topic can be connected by the current session. Also, the topic will be automatically deleted when the session is destroyed.

### Subscriptions

With `pubsubSubscribe(pubsub)` you get a handle of the subscription to `pubsub`. You can use the handle to open the stream of messages, e.g.
```
let sub = pubsubSubscribe(pubsub);
let str = pubsubGetStream(sub);
```

`pubsubUnsubscribe(sub)` ends the subscription. Any open streams are closed.

### Sending and receiving non-retained messages

The semantics is made for a communication channel: each message counts, and there is no storage on the server.

`pubsubSend(pubsub, msg)` sends the message to the current subscribers.

`pubsubRecvStream(sub)` opens the stream of non-retained messages. Reading from the stream blocks until messages get available. There is no guarantee that at least one message can be received.

`pubsubRecvLength(sub)` gives the number of unread non-retained messages for the subscription.

### Setting and getting retained (stored) messages

The semantics is made for mutable variables: We are only interested in the latest value. The server stores the contents of the variables.

`pubsubSet(pubsub, msg)` publishes the message with the "retained" flag so that it looks like as if a mutable variable is set to a value. Current and future subscribers will get it.

`pubsubGetStream(sub)` opens the stream of retained messages. Reading from the stream blocks until messages get available. Because there is always a last value, the first value of the stream will be available very soon.

`pubsubGotUpdate(sub)` whether there is another retained message for the subscription which could be read from the stream.

`pubsubGet(pubsub)` gets the last value (with the "retained" flag). Note that `pubsubGet` and `pubsubGetStream` use different mechanisms to get the value(s), and because of this there may be a delay between these two functions, i.e. one of them returns new values earlier than the other.


### Closing

`pubsubClose(pubsub)` ends all subscriptions and marks the endpoint as closed.


## Sliders

To be added