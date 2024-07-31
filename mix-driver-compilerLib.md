# Extra core library `driver` - `compilerLib`

```
module compilerLib
  // Types
  //
  // `library`, `libraryInDB` and `libraryAtTopic` are defined in the module `compiler`:
  //
  // type library =
  //   { name : string,
  //     version : number,
  //     hash : string,
  //     app : string,
  //     id : libID,
  //     requires : array(libID),
  //     stdlibId : libID,
  //     variant : string,
  //     header : string,
  //     modules : array(string),
  //     ruleHash : string
  //   }
  // 
  // type libraryAtTopic =
  //   { lib : library,
  //     topic : string,
  //     haveDbg : bool   // at topic + ".dbg"
  //   }
  // 
  // type libraryInDB =
  //   { lib : library,
  //     stored : storedBinary,
  //     storedDbg : option(storedBinary)
  //   }

  // Scanning the db
  def scanExt : db.database -> string -> string -> (db.query -> db.query) -> stream(compiler.libraryInDB)
  def scan : db.database -> string -> string -> stream(compiler.libraryInDB)
  def scanMap : db.database -> string -> string -> map(compiler.libraryInDB)
  def scanIDByName : db.database -> string -> string -> stream(db.recordID)

  // Load from db
  def load : db.database -> string -> string -> compiler.libID -> option(compiler.libraryInDB)
  def loadBlobs : compiler.libraryInDB -> [binary, option(binary)]

  // Save to db
  def save : appstate -> db.database -> compiler.library ->
             [db.recordID, option(db.recordID)] -> compiler.libraryInDB
  def saveBlobs : appstate -> db.database -> [binary, option(binary)] ->
                  [db.recordID, option(db.recordID)]

  // Delete from db
  def delete : appstate -> compiler.libraryInDB -> null
  def deleteBlobs : appstate -> db.database ->
                    [db.recordID, option(db.recordID)] -> null
  def deleteByName : appstate -> db.database -> string -> string -> null
  def deleteByNameExcept : appstate -> compiler.libraryInDB -> null

  // Create stripped library
  def strip : compiler.library -> compiler.library

  // Publish
  def publish : appstate -> compiler.library -> string ->
                [binary, option(binary)] -> compiler.libraryAtTopic
  def publishFromDB : appstate -> compiler.libraryInDB -> string -> compiler.libraryAtTopic

  // Publish meta data
  def publishMeta : appstate -> compiler.libraryAtTopic -> string -> null
  def restoreMeta : appstate -> string -> option(compiler.libraryAtTopic)

  // Remove from topic
  def remove : appstate -> string -> bool -> null
  def removeMeta : appstate -> string -> null

  // Dependency analysis
  def closureFor : (L -> compiler.library) -> map(L) -> array(compiler.libID) -> result(string, array(compiler.libID))
  def closure : map(compiler.libraryInDB) -> array(compiler.libID) -> result(string, array(compiler.libID))
module end
```

## Scanning the db

```
  def scanExt : db.database -> string -> string -> (db.query -> db.query) -> stream(compiler.libraryInDB)
  def scan : db.database -> string -> string -> stream(compiler.libraryInDB)
  def scanMap : db.database -> string -> string -> map(compiler.libraryInDB)
  def scanIDByName : db.database -> string -> string -> stream(db.recordID)
```

`scanExt(db, app, variant, filter)`: scans the libraries in the database `db` that have the passed `variant`. The argument `app` populates the `app` field in the returned stream (NB. this is usually just set to the name of the `db`). The `filter` can be a `db.filter` that reduces the result set.

`scan(db, app, variant)`: like `scanExt` without filter.

`scanMap(db, app, variant)`: like `scanExt` but returns the libraries as a map. The keys are the library IDs.

`scanIDByName(db, variant, name)`: returns the IDs of the db rows that store the library with `name` and `variant`. The rows of the code and debug blobs are also returned. There can be up to four elements in the returned stream.