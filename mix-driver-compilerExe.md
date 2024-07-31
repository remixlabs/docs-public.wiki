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

## Saving to db
```
  def save : appstate -> db.database -> compiler.executable ->
             [db.recordID, option(db.recordID)] -> compiler.executableInDB
  def saveBlobs : appstate -> db.database -> [binary, option(binary)] ->
                             [db.recordID, option(db.recordID)]
```

## Deleting from db
```
  def delete : appstate -> compiler.executableInDB -> null
  def deleteBlobs : appstate -> db.database ->
                                [db.recordID, option(db.recordID)] -> null
  def deleteAll : appstate -> db.database -> string -> null
  def deleteAllExcept : appstate -> compiler.executableInDB -> null
```

## Publish
```
  def publish : appstate -> compiler.executable -> string ->
                [binary, option(binary)] -> compiler.executableAtTopic
  def publishFromDB : appstate -> compiler.executableInDB -> string -> compiler.executableAtTopic
```

## Publish meta data
```
  def publishMeta : appstate -> compiler.executableAtTopic -> string -> null
  def restoreMeta : appstate -> string -> option(compiler.executableAtTopic)
```

## Remove topic
```
  def remove : appstate -> string -> bool -> null
  def removeMeta : appstate -> string -> null
```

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
