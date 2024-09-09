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