# Extra core library `driver` - `compilerExe`

```
module compilerExe
  // Since PR1831

  // Types
  //
  // The types `executable`, `executableInDB`, and `executableAtTopic` are defined in `compiler.mix`:
  //
  // type executable =
  //   { app : string,
  //     requires : array(libID),
  //     stdlibId : libID,
  //     variant : string,
  //     header : string,
  //     override : string,
  //     modules : array(string)
  //   }
  // 
  // type executableAtTopic =
  //   { exe : executable,
  //     topic : string,
  //     haveDbg : bool
  // }
  // 
  // type executableInDB =
  //   { exe : executable,
  //     stored : storedBinary,
  //     storedDbg : option(storedBinary)
  //   }

  // Scanning the db
  def scan :  db.database -> string -> string -> stream(compiler.executableInDB)
  def scanAll : db.database -> string -> stream(db.recordID)
  def exeStoredIDs : compiler.executableInDB -> array(db.recordID)

  // Loading from db
  def get : db.database -> string -> string -> db.recordID -> option(compiler.executableInDB)
  def load : db.database -> string -> string -> option(compiler.executableInDB)
  def loadBlobs : compiler.executableInDB -> [binary, option(binary)]

  // Saving to db
  def save : appstate -> db.database -> compiler.executable ->
             [db.recordID, option(db.recordID)] -> compiler.executableInDB
  def saveBlobs : appstate -> db.database -> [binary, option(binary)] ->
                             [db.recordID, option(db.recordID)]

  // Deleting from db
  def delete : appstate -> compiler.executableInDB -> null
  def deleteBlobs : appstate -> db.database ->
                                [db.recordID, option(db.recordID)] -> null
  def deleteAll : appstate -> db.database -> string -> null
  def deleteAllExcept : appstate -> compiler.executableInDB -> null

  // Publish
  def publish : appstate -> compiler.executable -> string ->
                [binary, option(binary)] -> compiler.executableAtTopic
  def publishFromDB : appstate -> compiler.executableInDB -> string -> compiler.executableAtTopic

  // Publish meta data
  def publishMeta : appstate -> compiler.executableAtTopic -> string -> null
  def restoreMeta : appstate -> string -> option(compiler.executableAtTopic)

  // Remove topic
  def remove : appstate -> string -> bool -> null
  def removeMeta : appstate -> string -> null

  // Create executable from just libraries (relink)
  type createExeFromLibsOpts =
    { deleteOtherExecutables: bool
    }
  def createExeFromLibs : appstate -> createExeFromLibsOpts -> db.database ->
                          string -> string ->
                          map(compiler.libraryInDB) -> array(compiler.libID) ->
                          result(string, compiler.executableInDB)
module end
```

## Scanning the db
```
  def scan :  db.database -> string -> string -> stream(compiler.executableInDB)
  def scanAll : db.database -> string -> stream(db.recordID)
  def exeStoredIDs : compiler.executableInDB -> array(db.recordID)
```

## Loading from db
```
  def get : db.database -> string -> string -> db.recordID -> option(compiler.executableInDB)
  def load : db.database -> string -> string -> option(compiler.executableInDB)
  def loadBlobs : compiler.executableInDB -> [binary, option(binary)]
```

`get(db, app, variant, id)`: loads the executable record `id` from the db and returns it. The load is only successful if the executable has the passed `variant`. The `app` field of the executable is populated from the `app` parameter (NB. usually this is just set to the name of the database). On success, returns `some(exe)`, and `null` otherwise.

`load(db, app, variant)`: loads the most recent executable record for `variant` from the db.

`loadBlobs(exe)`: returns the code blob, and optionally the debug blob.

## Saving to db
```
  def save : appstate -> db.database -> compiler.executable ->
             [db.recordID, option(db.recordID)] -> compiler.executableInDB
  def saveBlobs : appstate -> db.database -> [binary, option(binary)] ->
                             [db.recordID, option(db.recordID)]
```

`save(appstate, db, exe, [code, dbgOpt])`: Saves the executable `exe` in the `db`, accompanied with the `code` blob and optionally the passed debug blob (given as IDs).

`saveBlobs(appstate, db, [code, dbgOpt])`: Saves the code and debug blobs and returns the IDs.

## Deleting from db
```
  def delete : appstate -> compiler.executableInDB -> null
  def deleteBlobs : appstate -> db.database ->
                                [db.recordID, option(db.recordID)] -> null
  def deleteAll : appstate -> db.database -> string -> null
  def deleteAllExcept : appstate -> compiler.executableInDB -> null
```

`delete(appstate, exe)`: deletes exactly this executable from the db. This also includes the blobs.

`deleteBlobs(appstate, db, [code, dbgOpt])`: deletes the code, and optionally also the debug blob.

`deleteAll(appstate, db, variant)`: deletes all executables with the given `variant` from the db.

`deleteAllExcept(appstate, exe)`: deletes all executables with the same variant as `exe` from the db, and leaves `exe` as-is so that this is the only executable.

## Publish
```
  def publish : appstate -> compiler.executable -> string ->
                [binary, option(binary)] -> compiler.executableAtTopic
  def publishFromDB : appstate -> compiler.executableInDB -> string -> compiler.executableAtTopic
```

`publish(appstate, exe, topic, [code, dbgOpt])`: Publishes the `code` at `topic`, and optionally the debug blob at `topic + ".dbg"`.

`publishFromDB(appstate, exe, topic)`: Loads the blobs from the database, and publishes the code at `topic`, and if a debug blob is available, also at `topic + ".dbg"`.


## Publish meta data
```
  def publishMeta : appstate -> compiler.executableAtTopic -> string -> null
  def restoreMeta : appstate -> string -> option(compiler.executableAtTopic)
```

`publishMeta(appstate, exe, topic)`

`restoreMeta(appstate, topic)`

## Remove topic
```
  def remove : appstate -> string -> bool -> null
  def removeMeta : appstate -> string -> null
```

`remove(appstate, topic, haveDbg)`

`removeMeta(appstate, topic)`

## Create executable from just libraries (relink)
```
  type createExeFromLibsOpts =
    { deleteOtherExecutables: bool
    }

  def createExeFromLibs : appstate -> createExeFromLibsOpts -> db.database ->
                          string -> string ->
                          map(compiler.libraryInDB) -> array(compiler.libID) ->
                          result(string, compiler.executableInDB)
```

`createExeFromLibs(appstate, options, database, app, variant, m, libs)`: This function creates a new executable in the database so that the libraries `libs` are included plus any required libraries. The executable is created as dynamically linked object which means that the libraries are only referenced from but not copied into the executable.

`options`:
 - `deleteOtherExecutables`: if set to true, any other executables are deleted after the new executable could be created

On success, the reference to the newly created executable is returned.

**This function so far requires an FFI that is only implemented by amp, but not by other environments, in particular not in the browser. The compiler, however, is not needed.**

Availability:
 - builder: yes
 - web, backed by amp: yes
 - web, without amp: no
 - mobile, with flutter app: yes
 - mobile, without flutter app (e.g. appclip, widget): no

Example:
```
> let m = compilerLib.scanMap(db.mainDB, "myapp", "");
  compilerExe.createExeFromLibs(appstate,
      {deleteOtherExecutables:true}, db.mainDB, "myapp", "", m,
      [ "gradient-20220413145804@7935e0d9626f83760806589a0403ce72" ])
  |> result.get
```
