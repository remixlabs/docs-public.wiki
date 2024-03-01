# Standard library - `testing`

This module was heavily modified in PR 1160!

```
module testing
  // record test data
  def startRecording : appstate -> string -> null
  def stopRecording : appstate -> null

  // configuring tests
  type configChecks =
    { enableText: bool,
      enableInput: bool,
      enableIcon: bool,
      enableImage: bool,
      enableStyle: bool,
      enableColor: bool
    }
  type createConfig =
    { root: array(word),
      checks: configChecks
    }
  def emptyConfigChecks : configChecks

  // test definitions
  def createTestSequence : appstate -> db.database -> string -> string -> appViewRequest -> createConfig -> null
  def listAll : db.database -> array(data)
  def listForScreen : db.database -> string -> array(data)
  def delete : appstate -> db.database -> string -> null

  // snapshots
  def snapshotCreate : appstate -> db.database -> string -> null
  def snapshotRestore : appstate -> db.database -> string -> null
  def snapshotTimestamp : db.database -> data -> string
  def snapshotList : db.database -> array(data)
  def snapshotDelete : appstate -> db.database -> string -> null

  // configure replay:
  type overrides =
    { snapshot: option(string),
      delay: number,
      breakAndResume: option(string),
      breakBeforeInvoke: bool
    }
  def emptyOverrides : overrides

  // batch testing:
  def replayTest : appstate -> string -> overrides -> co.channel(data) -> number -> data
  def replayTestVisually : appstate -> overrides -> string -> data
  def replayTestInSession : appstate -> overrides -> string -> string -> data
  def replayAllTests : appstate -> string -> array(data)

  // break-and-resume protocol
  case resume
  case abort
  case acceptChange
  type breakAndResumeCommand = resume | abort | acceptChange
  def brpPull : string -> data
  def brpInstruct : string -> breakAndResumeCommand -> null
module end
```

The `testing` module allows it to write app-level tests. This is done by recording user interactions together with the responses of the app, and then later by replaying the user interactions and then by comparing the new responses with the old ones.

The testing framework creates a number of db objects:
 - `rmx_type: "recording"`: a recorded session
 - `rmx_type: "testSequenceHead"` and `rmx_type: "testSequence"`: a postprocessed recording that defines a test
 - `rmx_type: "testSnapshotHead"` and `rmx_type: "testSnapshot"`: a snapshot of the database used for testing

## Record test data
```
  def startRecording : appstate -> string -> null
  def stopRecording : appstate -> null
```

By calling `startRecording(appstate, recordingID)` the currently running app is directed to store the sequence of interactions (invocations and resulting DOM) in the database under the key `recordingID`. The app can optionally also run in an embedded viewstack. The app can run slates (but the meshes already need to be registered).

`stopRecording(appstate)` stops the recording.

You can also force an app in an already running session to record test data so far this session has an open debug channel (see [debugger](../stdlib-debugger)). Just send the debugger commands `debugger.cmd_testing_startRecording` and `debugger.cmd_testing_stopRecording` to the session. In this case the recorded data is stored in the database of the app that is controlled via the debug channel.

## Configuring tests
```
  type configChecks =
    { enableText: bool,
      enableInput: bool,
      enableIcon: bool,
      enableImage: bool,
      enableStyle: bool,
      enableColor: bool
    }
  type createConfig =
    { root: array(word),
      checks: configChecks
    }
  def emptyConfigChecks : configChecks
```

`root`: the path to the root node in the DOM to analyze (pass `[]` if unused)

`checks`: which features are extracted from the DOM and checked whether they match to the values from test creation time

 - `enableText`: extracts text from text tiles
 - `enableInput`: extracts values from any input elements (text input, checkbox, etc.)
 - `enableIcon`: extracts the names of icons
 - `enableImage`: extracts the URL of images
 - `enableStyle`: extracts the complete style from the nodes
 - `enableColor` (only if not `enableStyle`): extracts only color style from the nodes

### `data-rmx-meta`

Additionally, you can also put configuration into the app itself. The `data-rmx-meta` strings are considered as list of config tokens (separated by whitespace). You can include these tokens:
 - `key:<k>` (where `<k>` is an arbitrary name): This key is used to identify the node when recording events
 - `check:literal`: the node is literally taken as feature to check. The children of the node are ignored.
 - `check:literalTree`: the node and its children are literally taken as feature to check.
 - `check:disable`: the node is ignored when extracting features.
 - `check:disableTree`: the node and the children are ignored when extracting features. The children can again enable checks.
 - `check:enable`: the node is considered when extracting features.
 - `check:enableTree`: the node and the children are considered when extracting features. The children can again disable checks.

When there is both `check:disable` and `check:enableTree`, the checks are disabled for the current node but again enabled for the children.

When there is both `check:enable` and `check:disableTree`, the checks are enabled for the current node but again disabled for the children.

### `data-rmx-id`

The builder will also put `data-rmx-id` keys into the DOM tree. These are used to identify events unless there there are more specific keys in `data-rmx-meta`.

## Extract a test from recorded test data
```
  def createTestSequence : appstate -> db.database -> string -> string -> appViewRequest -> createConfig -> null
```

Before a test can be replayed (i.e. executed in a new executable) it needs to be extracted from the raw recorded data. This call is doing this:
```
createTestSequence(appstate, database, recordingID, shotID, request, config)
```
The parameters are:
 - `database` is the database where the recorded data was stored, and where the test sequence will be stored
 - `recordingID` is the ID of the recorded data, and also the ID of the new test sequence
 - `shotID` is the ID of the database snopshot
 - `request` is the request for the screen to be run (remember you can use `viewstack.dynamicAppView` to create this value)
 - `config` is the configuration of the test (see above)

## Snapshots

```
  def snapshotCreate : appstate -> db.database -> string -> null
  def snapshotRestore : appstate -> db.database -> string -> null
  def snapshotTimestamp : db.database -> data -> string
  def snapshotList : db.database -> array(data)
  def snapshotDelete : appstate -> db.database -> string -> null
```

A snapshot stores the user-created records at a certain point in time away. For simplicity, we consider any record without an `_rmx_type` field as user-created record. In particular, this excludes executables, builder screens, and any test data including snapshots. Snapshots have a name.

At the moment, we need to iterate over the db in order to create snapshots. In other words, we cannot yet really focus on a single point in time (but implementing this feature is planned). For that reason, it is advised not to write to the db while creating a snapshot.

The function `snapshotCreate(appstate, database, name)` creates a snapshot.

The function `snapshotRestore(appstate, database, name)` restores the snapshot `name`. This involves
 - deleting any db records without `_rmx_type` field
 - copying the db records from the snapshot `name` to the head revision

The function `snapshotDelete(appstate, database, name)` deletes a snapshot.

The function `snapshotList(database)`  returns a list of snapshot records (with `_rmx_type: "testSnapshotHead"`).

The function `snapshotTimestamp(database, r)` extracts the timestamp associated with such a snapshot record. After restoring a snapshot, this is the time when the snapshot was restored last. Before, it is the time when the snapshot was created.

## Configure replay:
```
  type overrides =
    { snapshot: option(string),
      delay: number,
      breakAndResume: option(string),
      breakBeforeInvoke: bool
    }
  def emptyOverrides : overrides
```

The record `overrides` is used below:
 - `snapshot`: if set to `some(name)` the snapshot `name` is used to start the test instead of the recorded one. If the name is the empty string, the current db contents are taken
 - `delay`: The (possibly fractional) number of seconds to wait before an action of the test is invoked. This is meant to run the test at a certain speed. Set to zero to disable any such waiting.
 - `breakAndResume`: Setting this to `some(id)` for an arbitrary `id` string enables the break-and-resume protocol (see the section below). The immediate effect is that the `replayTest` function and its derivatives return immediately with a status message, just saying that the test has started, and that the test continues in a coroutine. You can use `brpPull` and `brpInstruct` to communicate with this coroutine.
 - `breakBeforeInvoke`: if enabled (only with `breakAndResume`) causes that the test is suspended before the invocation of actions, and only proceeds after sending the `resume` instruction.

## Batch testing

```
  def replayTest : appstate -> string -> overrides -> co.channel(data) -> data
  def replayTestVisually : appstate -> string -> overrides -> data
  def replayTestInSession : appstate -> string -> string -> overrides -> data
  def replayAllTests : appstate -> string -> array(data)
```

The function `replayTest(appstate, name, overrides, output)` starts the test `name` which involves:
 - it restores the snapshot the test is defined for
 - it runs the test and outputs any view messages to the `output` channel (for viewing the progress of the test while it is running). You can pass `undefined` as `output` if you are not interested in these messages.
 - the db is mutated while the testing is done, and it is not restored to the starting point after the test
 - after each user interaction the test is paused for `delay` seconds
 - the function returns a status object `{ good: bool, message: string }` where `good` is true when the test passes, and `message` is the human-readable status string (e.g. "good" or an error message).

Note that the [debugger module](../stdlib-debugger) features a command to invoke `replayTest` in a session with an open debug channel: `debugger.cmd_testing_replayTest`.

The function `replayTestVisually(appstate, name, overrides)` starts the test `name` so that the output of the test is sent to the current display of the session (i.e. you can watch the test progress).

Note that the [debugger module](../stdlib-debugger) features a command to invoke `replayTestVisually` in a session with an open debug channel: `debugger.cmd_testing_replayTestVisually`.

The function `replayTestInSession(appstate, app, name, overrides)` starts a new (headless) session of the application `app` and run the test `name` there (which must be stored in the database of that app).

The function `replayAllTests(appstate, app)` runs all enabled tests of the application `app` in fresh headless sessions. Returns a list of `testSequenceHead` records with additional test status of type `{ good: bool, message: string }`.

## The break-and-resume protocol (BRP)
```
  case resume
  case abort
  case acceptChange
  type breakAndResumeCommand = resume | abort | acceptChange
  def brpPull : string -> data
  def brpInstruct : string -> breakAndResumeCommand -> null
```
When you start a test with the override `breakAndResume: some(id)` this special protocol is enabled. The test runs concurrently in a coroutine, and you can communicate with `brpPull` (pull data from the coroutine) and `brpInstruct` (send commands to the coroutine).

Enabling BRP causes that `replayTest` returns quickly with the status message
`{ good:false, detail:{ code:"started" }}` as indicator that everything is set up, and the test is running.

The idea is that you repeatedly run `brpPull(id)` to get the next status message, followed by `brpInstruct` when needed, until the status indicates that the has finished. The status messages contain for this purpose the fields
 - `final`: if true, the test is over, and you must not call `brpPull` for another time
 - `resumable`: if true, the test is suspended until you call `brpInstruct(id, cmd)` with either `resume` or `abort` as commands
 - `acceptable`: if true, the test is suspended until you call `brpInstruct(id, cmd)` with `resume` (go on but do not change the test), `acceptChange` (change the test, and go on), or `abort`
 - `message`: a human-readable message
 - `good`: if true when `final`, the test passes. If false when `final` the test does not pass.
 - `detail.code`: the message type (see below for list)

## List of status messages

Codes:
 - `started`: the test has been started
 - `step`: informational message that the next action is to be executed (sets `detail.seq`)
 - `break`: the test is suspended and waiting for resumption (sets `detail.seq`)
 - `resumed`: informational message that the resumption has happened
 - `abort`: informational message that the test has been aborted
 - `acceptedChange`: informational message that the change has been accepted
 - `testError` or `error`: the test ran into a runtime error (sets the backtrace in `detail`, see below)
 - `mismatch`: the computed DOM differs from the recorded DOM (sets `detail.seq`, `detail.expected` and `detail.actually`)
 - `noSuchTest`: the test does not exist (sets `detail.recording`)
 - `outdatedFormat`: the test record uses a format that is not supported anymore  (sets `detail.recording`)
 - `good`: the test passes

In the `detail` subobject you can find these fields (but not for all messages):
 - `recording`: the name of the test
 - `location`: simple human-readable location of the error (string, only non-empty when `mixStack` is empty)
 - `mixStack`: the Mix backtrace as array of tuples (only non-empty when `location` is empty)
 - `goStack`: the Go backtrace as array of strings
 - `value`: ?
 - `seq`: the step of test this message relates to
 - `expected`: the expected DOM after extraction (string)
 - `actually`: the actual DOM after extraction (string)
