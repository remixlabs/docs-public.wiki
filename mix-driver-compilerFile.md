# Extra core library `driver` - `compilerFile`

```
module compileFile
  // Types
  type file =
    { name: string,
      library: string,
      loadAlways: bool,
      code: string,
      hash: string,
      imports: array(string),
      part: option(string),
      _rmx_id: db.recordID
    }
  type fileContent =
    { name: string,
      library: string,
      loadAlways: bool,
      code: string
    }

  // Modifications
  def setPart : string -> file -> file

  // Scanning
  type scanFilter =
    { part: option(string),
      library: option(string),
      name: option(string)
    }
  def emptyScanFilter : scanFilter
  def scan : db.database -> scanFilter -> stream(file)

  // Load and Save
  def load : db.database -> db.recordID -> file
  def save : appstate -> db.database -> file -> file

  // Make a file
  def make : appstate -> compilerDriver.session -> fileContent -> result(string, file)

module end
```

## Types
```
  type file =
    { name: string,
      library: string,
      loadAlways: bool,
      code: string,
      hash: string,
      imports: array(string),
      part: option(string),
      _rmx_id: db.recordID
    }
  type fileContent =
    { name: string,
      library: string,
      loadAlways: bool,
      code: string
    }
```

The type `file` corresponds to what is stored in the database. In particular, it also includes derived fields like `imports`.

The type `fileContent` is the core content.

## Modifications
```
  def setPart : string -> file -> file
```

## Scanning
```
  type scanFilter =
    { part: option(string),
      library: option(string),
      name: option(string)
    }
  def emptyScanFilter : scanFilter
  def scan : db.database -> scanFilter -> stream(file)
```

## Load and Save
```
  def load : db.database -> db.recordID -> file
  def save : appstate -> db.database -> file -> file
```

## Make a file
```
  def make : appstate -> compilerDriver.session -> fileContent -> result(string, file)
```

`make(appstate, s, fc)` creates a full `file` from just `fileContent`. For computing `imports`, the function needs the compiler, which is made accessible via the passed session.