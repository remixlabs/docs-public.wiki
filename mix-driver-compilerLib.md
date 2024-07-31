# Extra core library `driver` - `compilerLib`

```
module compilerLib
def scanExt : db.database -> string -> string -> (db.query -> db.query) -> stream(compiler.libraryInDB)
def scan : db.database -> string -> string -> stream(compiler.libraryInDB)
def scanMap : db.database -> string -> string -> map(compiler.libraryInDB)
def load : db.database -> string -> string -> compiler.libID -> option(compiler.libraryInDB)
def loadBlobs : compiler.libraryInDB -> [binary, option(binary)]
def saveBlobs : appstate -> db.database -> [binary, option(binary)] ->
                [db.recordID, option(db.recordID)]
def deleteBlobs : appstate -> db.database ->
                  [db.recordID, option(db.recordID)] -> null
def delete : appstate -> compiler.libraryInDB -> null
def scanIDByName : db.database -> string -> string -> stream(db.recordID)
def strip : compiler.library -> compiler.library
def deleteByName : appstate -> db.database -> string -> string -> null
def deleteByNameExcept : appstate -> compiler.libraryInDB -> null
def save : appstate -> db.database -> compiler.library ->
          [db.recordID, option(db.recordID)] -> compiler.libraryInDB
def publish : appstate -> compiler.library -> string ->
              [binary, option(binary)] -> compiler.libraryAtTopic
def publishFromDB : appstate -> compiler.libraryInDB -> string -> compiler.libraryAtTopic
def publishMeta : appstate -> compiler.libraryAtTopic -> string -> null
def restoreMeta : appstate -> string -> option(compiler.libraryAtTopic)
def remove : appstate -> string -> bool -> null
def removeMeta : appstate -> string -> null
def closureFor : (L -> compiler.library) -> map(L) -> array(compiler.libID) -> result(string, array(compiler.libID))
def closure : map(compiler.libraryInDB) -> array(compiler.libID) -> result(string, array(compiler.libID))

module end
```
