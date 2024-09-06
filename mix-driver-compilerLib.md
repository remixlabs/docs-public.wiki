# Extra core library `driver` - `compilerLib`

```
module compilerLib
  // Since PR1831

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
  //     ruleHash : string,
  //     part : option(string)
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

  // Modifications
  def setPart : option(string) -> compiler.library -> compiler.library
  def setPartDB : option(string) -> compiler.libraryInDB -> compiler.libraryInDB
  def setRuleHash : string -> compiler.library -> compiler.library
  def setRuleHashDB : string -> compiler.libraryInDB -> compiler.libraryInDB

  // Scanning the db
  type scanFilter =
    { part: option(string),
      stdlibId: option(compiler.libID),
      name: option(string)
    }
  def emptyScanFilter : scanFilter
  def scanExt : db.database -> string -> string -> (db.query -> db.query) -> stream(compiler.libraryInDB)
  def scan : db.database -> string -> string -> scanFilter -> stream(compiler.libraryInDB)
  def scanMap : db.database -> string -> string -> scanFilter -> map(compiler.libraryInDB)
  def scanID : db.database -> string -> scanFilter -> stream(db.recordID)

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
  def deleteByFilter : appstate -> db.database -> string -> scanFilter -> null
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

## Modifications
```
  def setPart : option(string) -> compiler.library -> compiler.library
  def setPartDB : option(string) -> compiler.libraryInDB -> compiler.libraryInDB
  def setRuleHash : string -> compiler.library -> compiler.library
  def setRuleHashDB : string -> compiler.libraryInDB -> compiler.libraryInDB
```

## Scanning the db

```
  type scanFilter =
    { part: option(string),
      stdlibId: option(compiler.libID),
      name: option(string)
    }
  def emptyScanFilter : scanFilter
  def scanExt : db.database -> string -> string -> (db.query -> db.query) -> stream(compiler.libraryInDB)
  def scan : db.database -> string -> string -> scanFilter -> stream(compiler.libraryInDB)
  def scanMap : db.database -> string -> string -> scanFilter -> map(compiler.libraryInDB)
  def scanID : db.database -> string -> scanFilter -> stream(db.recordID)
```

The `scanFilter` allows it to restrict the returned results of the scan by additional filtering.

`scanExt(db, app, variant, filter)`: scans the libraries in the database `db` that have the passed `variant`. The argument `app` populates the `app` field in the returned stream (NB. this is usually just set to the name of the `db`). The `filter` can be a `db.filter` that reduces the result set.

`scan(db, app, variant, flt)`: like `scanExt` with `scanFilter`.

`scanMap(db, app, variant, flt)`: like `scanExt` but returns the libraries as a map. The keys are the library IDs.

`scanID(db, variant, flt)`: returns the IDs of the db rows that store libraries for `variant` and that satisfy `flt`. The rows of the code and debug blobs are also returned. There can be up to four elements in the returned stream.

## Load from db
```
  def load : db.database -> string -> string -> compiler.libID -> option(compiler.libraryInDB)
  def loadBlobs : compiler.libraryInDB -> [binary, option(binary)]
```

`load(db, app, variant, id)`: Loads the library with the libary ID `id` and the passed `variant`. If the library exists, `some(lib)` is returned, and `null` otherwise. The argument `app` populates the `app` field in the returned stream (NB. this is usually just set to the name of the `db`).

`loadBlobs(lib)`: loads the code blob, and if existing, also the debug blob of the library.

## Save to db
```
  def save : appstate -> db.database -> compiler.library ->
             [db.recordID, option(db.recordID)] -> compiler.libraryInDB
  def saveBlobs : appstate -> db.database -> [binary, option(binary)] ->
                  [db.recordID, option(db.recordID)]
```

`save(appstate, db, lib, [code, dbgOpt])`: Saves the library `lib` along with the code blob in record `code` and optionally with the debug blob `dbgOpt` into the library `db`.

`saveBlobs(appstate, db, [code, dbgOpt])`: Saves the actual binaries for `code` and `dbgOpt` and returns the record IDs.

## Delete from db
```
  def delete : appstate -> compiler.libraryInDB -> null
  def deleteBlobs : appstate -> db.database ->
                    [db.recordID, option(db.recordID)] -> null
  def deleteByFilter : appstate -> db.database -> string -> scanFilter -> null
  def deleteByNameExcept : appstate -> compiler.libraryInDB -> null
```

`delete(appstate, lib)`: deletes this library (including the blobs). Note that only exactly the records referenced by `lib` are deleted and e.g. other versions/variants of the library are unaffected.

`deleteBlobs(appstate, db, [code, dbgOpt])`: deletes only the given blobs.

`deleteByFilter(appstate, db, variant, flt)`: delete all libraries for `variant` from the db that also satisfy `flt`.

`deleteByNameExcept(appstate, lib)`: delete all libraries with name `lib.name` and variant `lib.variant` from the db, but leave the library `lib` out so that `lib` is the only surviving library.

## Create stripped library
```
  def strip : compiler.library -> compiler.library
```

Returns the library with shrunk `header`. After that, the library can still be loaded into the VM, but the compiler is unable to process it. Stripped libraries can be a lot smaller!

## Publish
```
  def publish : appstate -> compiler.library -> string ->
                [binary, option(binary)] -> compiler.libraryAtTopic
  def publishFromDB : appstate -> compiler.libraryInDB -> string -> compiler.libraryAtTopic
```

`publish(appstate, lib, topic, [code, dbgOpt])`: publishes `code` at `topic`, and if available, the debug blob at `topic + ".dbg"`.

`publishFromDB(appstate, lib, topic)`: loads the code of the library from the db and publishes it at `topic`, and optionally also the debug blob.

## Publish meta data
```
  def publishMeta : appstate -> compiler.libraryAtTopic -> string -> null
  def restoreMeta : appstate -> string -> option(compiler.libraryAtTopic)
```

The "meta data" are the fields of the library without the blobs.

`publishMeta(appstate, lib, topic)`: publishes the meta data of the library `lib` at `topic`.

`restoreMeta(appstate, topic)`: fetches the meta data from `topic` and returns it.

## Remove from topic
```
  def remove : appstate -> string -> bool -> null
  def removeMeta : appstate -> string -> null
```

`remove(appstate, topic, haveDbg)`: removes the code `topic`, and if `haveDbg`, also the debug `topic + ".dbg"`

`removeMeta(appstate, topic)`: removes the meta data at `topic`.

## Dependency analysis
```
  def closureFor : (L -> compiler.library) -> map(L) -> array(compiler.libID) -> result(string, array(compiler.libID))
  def closure : map(compiler.libraryInDB) -> array(compiler.libID) -> result(string, array(compiler.libID))
```

`closureFor(f, m, libs)`:
`closure(m, libs)`:

These functions put the `libs` into topological order so that if `lib1` is required by `lib2` the library `lib1` is positioned before `lib2` in the resulting array. Also, it is checked whether all required libraries are available in `libs`.

The function `closure` takes a map `m` where the keys are the library IDs and the values `libraryInDB`.

The function `closureFor` takes a map `m` with generalized values. It is sufficient when each element can be mapped to a `libraryInDB` by calling `f`.