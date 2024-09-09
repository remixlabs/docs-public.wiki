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

The type `rule` corresponds to what is stored in the db. The type `ruleContent` is the net content, without derived and auxiiliary fields.

Currently, `ruleType` is always "library". However, rules for executable might be added in the future.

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

`makeLibRule(libName, files)` creates a rule for `files`, assuming that the files are all associated to the library `libName` (it is an error if not).

`saveLibRule(appstate, db, part, libName, files)` additionally also saves the rule into the database. Also, the rule can have a `part`. The function returns the new rule, and a boolean. The boolean is true if the rule is new or if the rule indicates that the corresponding library needs to be recompiled (out-of-date flag).

## Compute hash for a hypothetic rule for executables
```
  def getExeRuleHash : array(rule) -> string
```

`getExeRuleHash(rules)`: Returns the hash for an executable made from the libraries described by the passed rules.