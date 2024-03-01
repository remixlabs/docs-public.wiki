# Embedding viewstacks and applications

This is about:
 - creating secondary viewstacks and embedding them into the main one
 - embedding remote applications

## Basics

A viewstack is an array of views (i.e. instantiated screen modules), where a view with lower array index hides the views with higher index:

```
  +----------------------------+
  | 0: top view                |
  +----------------------------+
  | 1: hidden by view 0        |
  +----------------------------+
  |                            |
                ...
  |                            |
  +----------------------------+
  | n-1: hidden by view n-2    |
  +----------------------------+
```

When we "push" to a screen, we are actually pushing the new view (obtained by instantiating the screen) on top of the existing views of the stack, so that the new view gets index 0, and the indices of the existing views are incremented by 1. When we "pop" a screen, we are actually removing the view with index 0, and the indices of the hidden views are decremented by 1.

There is the main viewstack that is automatically created when the application is started. Besides this stack, there can be any number of further stacks that can be controlled independently of the main one.

Each view has a spreadsheet, and for this discussion it is important to remember that there are the following two ways of interacting with a spreadsheet:
 - the spreadsheet produces a DOM tree, and the DOM tree is updated whenever something in the view changes
 - it is possible to run actions that target the spreadsheet

We can regard the DOM message as the "output" of a view, and running actions as the "input" of the view.

## Creating another viewstack

The viewstack is created by this Mix code:
```
let vs = viewstack.embed(appView myScreen({p1: ...}))
```
Here, `appView myScreen(...)` designates the screen to load, here with a parameter `p1`. `myScreen` needs to be a module. Remember that you need to declare such screens, like
```
declare myScreen(param:data)
```

Note that `vs` has the type `embeddedView`. In this form, the viewstack provides some additional handles needed for controlling it. In particular, we can receive messages from it (see below).

You can also specify the screen name as a string:
```
let vs = viewstack.embed(viewstack.dynamicAppView("myScreen", {p1: ...}))
```

The new viewstack exists until explicitly destroyed. This is done with
```
viewstack.terminate(vs)
```
Termination frees up memory, and also prevents that the viewstack can receive further input (i.e. that actions can be executed).

## Embedding a viewstack: the output side

When we create a second viewstack, the first question is what to do with the DOM messages coming from it. The idea is now to take these messages, and to put them into a DOM container of the main viewstack. Whenever we get DOM from the second viewstack, the DOM container is updated. The visual effect of this is that of a frame that is fed by an external source.

After creating the viewstack, we can get the cell messages from it with
```
let msgStream = viewstack.cellMessages(vs)
```
Here, `msgStream` is a stream of objects `{cellname: <string>, cellvalue: <data>}`. The stream ends when the viewstack is terminated. The stream outputs the spreadsheet of the top-most view of the stack. After push/pop, the stream is adjusted so that it is connected with the new top-most view of the stack.

You can get messages whenever a non-private top-level cell emits something. Depending on the code, this is not only from the cells generating the DOM of the screen, but also from other cells. In addition to this, you may also get updates for a couple of "pseudo cells":
 - `$location`: when it is navigated to a new screen (push/pop/switch)
 - `$nextActions`: further actions that need to be executed as follow-ups (see below)

We are normally only interested in the single cell that generates the final DOM. Conventionally, this cell has the name "view", and because of this we normally filter the messages with
```
let domStream = msgStream |> stream.filter(msg -> string.endsWith(msg.cellname, ".view"))
```
Regarding `$nextActions`, it is currently not possible to get these messages from an embedded viewstack. It is, however, possible to get these messages from an embedded application (which is connected via the remote track protocol). In the latter case, we are actually interested also in `$nextActions`, and because of this the "recommended filter" is:
```
let domStream = msgStream |> stream.filter(msg -> msg.cellname === "$nextActions"
                                                  || string.endsWith(msg.cellname, ".view"))
```
The `msgStream` first emits messages when the new stack is fully initialized. In certain situations, this is not immediately done, but a little bit later. We want, however, usually not wait until that, but display something instantly. For this reason it is a good idea to prepend a message to `domStream` that serves as a placeholder:
```
let effStream = stream.singleton({ cellname:"dummy.view", cellvalue: <placeholder DOM>}) ++ domStream
```
Now, the question is how to embed the stream of messages into the main view, where the DOM shall appear. There is the special construction of a "live cell" that is very useful for this. Just use it like:
```
live cell msgToEmbed = co.consumeWithActions(effStream)
```
Whenever a new message appears in `effStream`, the cell `msgToEmbed` is set to this message, and the rest of the spreadsheet is evaluated.
 - `co.consumeWithActions` first exists since PR#490. Before, use `co.consume`. The difference is that the former function can interpret `$nextActions` messages whereas the latter cannot.
 - do not put anything else into the `live cell` line, in particular not the stream filter etc.

The value found in `msgToEmbed` is an object `{cellname:..., cellvalue:...}`. In order to actually embed it into a container, another function is needed:
```
private cell domToEmbed = [ msgToEmbed.cellvalue ]
```
i.e. we need to project `cellvalue` and make an array of it. `domToEmbed` can now be connected with a container tile.

## Embedding a viewstack: the input side

The question is what to do when an action closure of the second viewstack is invoked. Fortunately, this is automatic in case the embedded view is really a local viewstack:
 - it is ensured that the action closures have distinguishable IDs
 - when such a closure is invoked, it is automatically figured out that it is connected with a different view, and it is executed in this context

However, if the embedded view is a remote application, things are a bit different (see below).

## Putting it all together

Create a custom action tile "embed screen". This tile, when executed, will create a new viewstack for a screen "myScreen".

You need input parameters:
 - "param": this is an object with the parameters to pass to "myScreen"

You need helper definitions:
```
import co
import stream
import string
import viewstack

declare myScreen(param:data)

var cell lastStack : option(embeddedView) = null
var cell effStream =
  stream.singleton({cellname:"dummy.view", cellvalue:null})
live cell msgToEmbed =
  co.consumeWithActions(effStream)
```

You need this action code:
```
do {
  switch (lastStack) {
    case some(vs): viewstack.terminate(vs)
    case null:
  }
  let vs = viewstack.embed(appView myScreen(param));      // LINE X
  lastStack = some(vs);
  let msgStream = viewstack.cellMessages(vs);
  let domStream =
    msgStream
    |> stream.filter(msg -> msg.cellname === "$nextActions"
                            || string.endsWith(msg.cellname, ".view"));
  effStream =
    stream.singleton({cellname:"dummy.view", cellvalue:null}) ++ domStream
}
```

Then, create a custom function "dom of embedded screen":

Input parameters:
 - "placeholder": type card. This is the DOM to show until the embedded screen is ready.

Output type: card

```
if (msgToEmbed.cellvalue === null)
  [ placeholder ]
else
  [ msgToEmbed.cellvalue ]
```

Connect the output of the custom function with the input of a container card where the embedded view shall appear.

## Remote applications

The whole setup is quite similar when a remote application is embedded. The application is, however, running in its own session and is thus completely isolated (it has its own database, and you cannot send/receive pubsub messages, for instance). At present, it is only possible to send parameters to the application when the remote session is established, but not later, and it is not possible to receive any result values (except the DOM messages). (NB. We probably have to add something here, because this is a big hole in the system.)

The remote application also has a viewstack, but it is - because of the isolation - not accessible in any way.

## Connect to a remote application

Run the following code instead of `viewstack.embed`:

```
let config = { baseURL: <string>, app: <string>, token: <string or OAuthToken> };
let vs = viewstack.embedRemote(appView myScreen({p1: ...}), config);
```

This creates a connection to the remote amp, starts a session there, searches for an executable to run, and executes it. The screen "myScreen" is loaded into the initial view, with the given parameter `p1`.

The `baseURL` is the usual "http" or "https" URL of the amp server. The `app` is the (encoded) name of the application. The `token` is the OAuth token granting access.

Tip: often the same OAuth token can be used as for the embedding app. In this case, use `get_env().token` to get it.

Termination is also done with `viewstack.terminate`.

## Embedding a remote application: the output side

The method is the same: we receive DOM messages, and put them into the spreadsheet of the embedding app. The code is practically also the same:

```
let msgStream = viewstack.cellMessages(vs);
let domStream = msgStream |> stream.filter(msg -> msg.cellname === "$nextActions"
                                                  || string.endsWith(msg.cellname, ".view"));
let effStream = stream.singleton({ cellname:"dummy.view", cellvalue: <placeholder DOM>}) ++ domStream
...
live cell msgToEmbed = co.consumeWithActions(effStream)
```

Note that:
 - we now really get messages with a name `$nextActions` and we need to let them through
 - we now really need to call `co.consumeWithActions` and not just `co.consume`

## Embedding a remote application: the input side

Quick summary: it's automatic. But the long version is also interesting to know:

The question is how the names of the action closures are made unique across amp sessions. We assign now an "action prefix", which is a random number, to a particular amp session. That way the embedding and the embedded sessions get distinct prefixes.

Now, when an action closure from the embedded session arrives at the embedding session, it is required that the latter forwards the closure invocation to the former session. This is done by maintaining a routing table in the embedding session.

Another tricky aspect are the `$nextActions` messages we get from the embedded session in the embedding session. These are essentially forwarded to the runtime, but the question is when to do this. It turns out that it is best to integrate this into `co.consumeWithActions` because we output the `$nextActions` at the right moment then.

## Putting it all together for a remote application

Well, it's almost the same code. The only required change is for the line marked as `LINE X` in the above code section. Replace it with:
```
let config = { baseURL: <string>, app: <string>, token: <string or OAuthToken> };
let vs = viewstack.embedRemote(appView myScreen(param), config);
```
