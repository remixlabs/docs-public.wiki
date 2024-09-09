# Extra core library `driver` - `compilerRule`

```
module compilerRule
  // Types
  type rule =
    { name: string,         // library name
      modules: map(string), // map of module names to file record hash
      loadAlwaysModules: array(string),
      imports: array(string),
      requires: array(string),
      ruleType: string,    // "library" or "executable" (unused so far)
      notBuildable: bool,  // implies that the rule is not saved to db
      hash: string,
      part: option(string),
      _rmx_id: db.recordID
    }
  type ruleContent =
    { name: string,
      modules: map(string), // map of module names to file record hash
      loadAlwaysModules: array(string),
      imports: array(string),
      notBuildable: bool
    }

  // Modifications
  def setPart : string -> rule -> rule

  // Scanning
  type scanFilter =
    { part: option(string),
      name: option(string)
    }
  def emptyScanFilter : scanFilter
  def scan : db.database -> scanFilter -> stream(rule)

  // Load and Save
  def load : db.database -> db.recordID -> rule
  def save : appstate -> db.database -> rule -> rule
  def delete : appstate -> db.database -> rule -> null

  // Create rules for libraries
  def makeLibRule : string -> array(compilerFile.file) -> rule
  def saveLibRule : appstate -> db.database ->
                    option(string) -> string ->
                    array(compilerFile.file) -> [rule, bool]

  // Compute hash for a hypothetic rule for executables
  def getExeRuleHash : array(rule) -> string
module end
```

## Types
```
  type rule =
    { name: string,         // library name
      modules: map(string), // map of module names to file record hash
      loadAlwaysModules: array(string),
      imports: array(string),
      requires: array(string),
      ruleType: string,    // "library" or "executable" (unused so far)
      notBuildable: bool,  // implies that the rule is not saved to db
      hash: string,
      part: option(string),
      _rmx_id: db.recordID
    }
  type ruleContent =
    { name: string,
      modules: map(string), // map of module names to file record hash
      loadAlwaysModules: array(string),
      imports: array(string),
      notBuildable: bool
    }
```

## Modifications
```
  def setPart : string -> rule -> rule
```

## Scanning
```
  type scanFilter =
    { part: option(string),
      name: option(string)
    }
  def emptyScanFilter : scanFilter
  def scan : db.database -> scanFilter -> stream(rule)
```

## Load and Save
```
  def load : db.database -> db.recordID -> rule
  def save : appstate -> db.database -> rule -> rule
  def delete : appstate -> db.database -> rule -> null
````

## Create rules for libraries
```
  def makeLibRule : string -> array(compilerFile.file) -> rule
  def saveLibRule : appstate -> db.database ->
                    option(string) -> string ->
                    array(compilerFile.file) -> [rule, bool]
```

## Compute hash for a hypothetic rule for executables
```
  def getExeRuleHash : array(rule) -> string
```