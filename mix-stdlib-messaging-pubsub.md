# Standard library - `messaging`

```
module messaging
  // types
  type topic
  def wsTopic : string -> topic      // since PR#761
  def wsUserTopic : string -> topic  // since PR#761
  def appTopic : string -> topic     // since PR#761
  def userTopic : string -> topic    // since PR#761
  def sessionTopic : string -> topic
  def viewTopic : string -> topic
  def mixEvTopic : string -> topic
  def topicByName: string -> string -> topic

  // sending and receiving
  def set : appstate -> topic -> data -> null         // since PR#761
  def get : topic -> data
  def send : appstate -> topic -> data -> null        // since PR#761
  def subscribe : topic -> data -> co.subscription(data)

  // live queries
  def subscribeToQuery : db.query -> data -> co.subscription(data)

  // remote topics (since PR1351):
  def remoteWsTopic : {org:string, ws:string, key:string} -> topic
  def remoteWsUserTopic : {org:string, ws:string, user:string, key:string} -> topic
  def remoteAppTopic : {org:string, ws:string, app:string, key:string} -> topic
  def remoteUserTopic : {org:string, ws:string, app:string, user:string, key:string} -> topic

  // cloud topics (since PR1860):
  def cloudAppUserTopic : string -> topic
  def cloudAppSharedTopic : string -> topic
  def cloudAppPublicTopic : string -> topic
  def remoteCloudAppSharedTopic : {host:string, ws:string, app:string, key:string} -> topic
  def remoteCloudAppPublicTopic : {host:string, ws:string, app:string, key:string} -> topic
  def remoteCloudAppUserTopic : {host:string, ws:string, app:string, user:string, key:string} -> topic

  // mounting remote orgs (since PR1351)
  def mountOrg : string -> map(data) -> null
module end
```

## Other docs

 - The [co](stdlib-co#publishsubscribe) module of the stdlib
 - [Interacting with the broker](interacting-with-broker): docs for accessing the broker outside Mix

## Topics

There is a central messaging system in Mix. Messages are categorized by topics (nad referred to in the builder using these constants):
 - A *view topic* is visible in the current screen
 - `"sessionTopic"`: A *session topic* is visible in the current session
 - An *app topic* is visible in any session of the current app
 - A *user topic* is visible by the sessions of the current user and the current app
 - A *workspace-user topic* is visible by the current user in all apps of the workspace
 - A *workspace topic* is visible by all authenticated users in all apps of the workspace
 - `"cloudAppUserTopic"`
 - `"cloudAppSharedTopic"`
 - `"cloudAppPublicTopic"`
 
Most of the topics are managed by the broker, which can be contacted by any session of any app in the current workspace. There is an access control system inside the broker, so that e.g. if a topic is limited to the current user only sessions owned by this user can access the topic. Only view topics are managed locally outside the broker.

For example, a topic `userTopic("foo")` cannot only be accessed by the current session, but also by any other session of the user of the same app. Also, `userTopic("foo")` is different from e.g. `sessionTopic("foo")`, i.e. the session topic does not only have different access control rules, but it also means a different thing.

The string argument of the topics (like "foo") cannot only be a plain name. It is actually a `/`-separated path. Note that certain rules are enforced:
 - The paths must not start and must not end with a slash character.
 - The paths must not contain two or more adjacent slash characters.
 - The paths must not contain the characters `+` and `#` which are special for MQTT.

If the topic is actually managed by the broker, it is translated to an MQTT path. For example, `userTopic(foo)` could be translated to `/org/staging/ws/staging/app/sample/user/gerd/application/foo`.

## Retained and non-retained messages

MQTT defines the "retained" flag for messages. If set, the last such message for a topic is stored in the broker, and is sent to any new subscriber. When all messages for a topic have the "retained" flag set, the topic behaves a lot like a global variable that can be observed by subscribing to it. Because it is like a variable, we call the function to mutate it `set` and the function to read it `get`.

If the "retained" flag is not set, the broker doesn't store messages, and future subscribers will not get these messages. This type of message is ideal for protocols. We use the metaphor of "sending" and "receiving" in this case. Note, however, that although there is a function called `send` (corresponding to `set` in the retaining case) there is no function `receive`, because there is no way to receive messages of the past like it you can "get" messages in the retaining case, and always a subscription needs to be made before reception is possible.

## Types

```
  type topic
  def wsTopic : string -> topic      // since PR#761
  def wsUserTopic : string -> topic  // since PR#761
  def appTopic : string -> topic     // since PR#761
  def userTopic : string -> topic    // since PR#761
  def sessionTopic : string -> topic
  def viewTopic : string -> topic
  def mixEvTopic : string -> topic   // since protoquery 691
```

The `sessionTopic(name)` function creates a session topic for a given name, and `viewTopic(name)` a view topic.

Example: `let t = sessionTopic("interactions")`

The `mixEvTopic(facility)` means Mix events, i.e. certain stdlib-internal events. The facility identifies a certain generator of the events. So far:
 - "db": the database

Mix events are always session-wide.

## Setting and getting

```
  def set : appstate -> topic -> data -> null         // since PR#761
  // def publish : appstate -> topic -> data -> null  // old name until PR#761
  def get : topic -> data
  def subscribe : topic -> data -> co.subscription(data)
```

With `set(appstate, topic, msg)` the message `msg` is published as the newest content for the passed `topic`, and the "retained" flag of the message is set. The message can be any data. The function `get(topic)` reads the newest content for the passed `topic` (or returns `undefined` if nothing has been published so far).

Example:
 - first publish something: `messaging.set(appstate, messaging.sessionTopic("xy"), "test")`
 - now get the last published message: `let m = messaging.get(messaging.sessionTopic("xy"))` (returns `"test"`)

The call `let sub = subscribe(topic, defaultVal)` subscribes to the topic, and arranges that the value is set to `defaultVal` if nothing else has been published so far. The return value `sub` is a subscription handle. You can call a few additional functions (you need `import co`):

 - `co.pubsubUnsubscribe(sub)`: stop the subscription - no messages will be received anymore
 - `let s = co.pubsubGetStream(sub)`: get the updates of the retained messages as stream `s`.

Note that `pubsubGet` and `pubsubGetStream` use different mechanisms for obtaining the messages. For this reason they do not see updates at exactly the same time (usually `pubsubGet` is ahead`). It is recommended not to use both functions together on the same screen.

## Sending and receiving
```
  def send : appstate -> topic -> data -> null        // since PR#761
  def subscribe : topic -> data -> co.subscription(data)
```

The call `send(appstate, topic, msg)` the message is sent to the topic, and the "retained" flag is not set.

After subscribing with `let sub = subscribe(topic, defaultVal)`, valid functions for the subscription handle are:
 - `co.pubsubUnsubscribe(sub)`: stop the subscription - no messages will be received anymore
 - `let s = co.pubsubRecvStream(sub)`: get the sent non-retained messages as stream `s`.

## pubsub examples

Example 1: Receive in a coroutine

```
let topic = messaging.sessionTopic("xy");
let sub = messaging.subscribe(topic, null);
co.create(_ -> do {
  let s = co.pubsubRecvStream(sub);
  stream.iter(x -> do {
    if (x != null) {
      debug("next value: " + x)
    }},
    s
  )
});
messaging.send(appstate, topic, "A");
messaging.send(appstate, topic, "B");
```

Example 2: Use a live cell

```
module sample
  import messaging
  def topic = messaging.sessionTopic("xy")
  private cell sub = messaging.subscribe(topic, "init")
  private cell substream = co.pubsubRecvStream(sub)
  live cell msg = co.consume(substream)
    // important: co.consume must stand alone. Do not pull substream/sub into this expression!
  cell view = "the next message: " + msg
  cell a = action { messaging.send(appstate, topic, "A") }
  cell b = action { messaging.send(appstate, topic, "B") }
module end
```

## Live queries
```
  def subscribeToQuery : db.query -> data -> co.subscription(data)
```

`subscribeToQuery(q,options)` subscribes to the result of the query `q`. The initial value seen by the suscriber is `false` - meaning that the query just ran for the first time, and no update has been detected yet. A new message `true` is published whenever the result set of the query changes.

The `options` parameter is a map
```
{ watchOtherSessions: <bool>,
  sessionScope: <bool>
}
```
If `watchOtherSessions` is false or omitted, the subscription only detects changes that are caused by saves in the current sessions, but not by saves of other concurrent sessions. If the bool is true, such changes are detected.

If `sessionScope` is false or omitted, the subscription is only valid in the current view, and is automatically terminated when the view is left. If the bool is true, the subscription is valid throughout the current session, and is first terminated when the session ends.

### Example of a live query

```
private cell lq2_query =
  db.head()
  |> db.filter(r -> (r.entity == "line"))

private cell lq2_sub =
  let _ = if (lq2_sub'?) co.pubsubUnsubscribe(lq2_sub') else null;
  messaging.subscribeToQuery(lq2_query, {})

private cell lq2_stream =
  co.pubsubGetStream(lq2_sub)

live cell lq2_msg =
  co.consume(lq2_stream)
```

Now, `lq2_msg` is initially `false`, and is (again) set to true when the result set of the query changes.

## Remote orgs
```
  // remote topics (since PR1351):
  def remoteWsTopic : {org:string, ws:string, key:string} -> topic
  def remoteWsUserTopic : {org:string, ws:string, user:string, key:string} -> topic
  def remoteAppTopic : {org:string, ws:string, app:string, key:string} -> topic
  def remoteUserTopic : {org:string, ws:string, app:string, user:string, key:string} -> topic

  // mounting remote orgs (since PR1351)
  def mountOrg : string -> map(data) -> null
```

You can mount the topics of a remote server:
```
messaging.mountOrg(org_name, {url: ..., user: ..., password: ..., token: ...})
```

The `url` must be the `broker.ws` URL, e.g. `wss://remix-dev.remixlabs.com/a/x/broker.ws`.
The `user` is the user for authentication (it *must* be set even when a token is given because the MQTT protocol requires a user). It can be accompanied either with a `password` or an oauth `token`.

The effect of mounting is that requests for topics `/org/<org_name>/...` are sent to this server.

Mounting is in effect for the remaining lifetime of the current session.

The functions
 - `remoteWsTopic`
 - `remoteWsUserTopic`
 - `remoteAppTopic` and
 - `remoteUserTopic`
can be used to construct topic paths for remote servers.

## Cloud topics

Cloud topics can only be published from cloud agents, and subscribed to by normal apps (running on Amp or groovebox). Cloud topics are identified either by a short topic path or an absolute topic path. Either path type can be used for publication, and only absolute cloud topic paths can be used for subscription. For example, a cloud agent can publish to short path `$cloudAppUser/mytopic` and a client can receive the messages at absolute path `/cloud/<host>/ws/<ws>/app/<app>/user/<user>/mytopic`. The subscription is described in the [documentation of the Agent Server](https://www.notion.so/Cloud-Agent-Server-mixer-56920bbe1b4447a8b174c789f8dd0d20?pvs=4#53d735c1e039409a882aa3f4075c9825).

The following cloud topics are supported:

| Topic type | Topic scope | Authentification | topicByName argument | Absolute path | Short path |
|--|--|--|--|--|--|
| App user topic | workspace/app/user | token must authenticate the given user | `"cloudAppUserTopic"` | `/cloud/<host>/ws/<ws>/app/<app>/user/<user>/<path>` | `$cloudAppUser/<path>` |
| App topic | workspace/app | token must authenticate some user | `"cloudAppSharedTopic"` |  `/cloud/<host>/ws/<ws>/app/<app>/shared/application/<path>` | `$cloudAppShared/<path>` |
| Public app topic | workspace/app | no authentication required | `"cloudAppPublicTopic"` | `/cloud/<host>/ws/<ws>/app/<app>/public/application/<path>` | `$cloudAppPublic/<path>` |

The stdlib module `messaging` provides the following functions to construct short topic paths (for publishing, but you can also use `topicByname`):

- `messaging.cloudAppUserTopic(topic)`
- `messaging.cloudAppSharedTopic(topic)`
- `messaging.cloudAppPublicTopic(topic)`

and for subscribing use absolute topic paths:

- `messaging.remoteCloudAppUserTopic`
- `messaging.remoteCloudAppSharedTopic`
- `messaging.remoteCloudAppPublicTopic`
