# Standard library - `slateGen`

Since PR 1020 (originally called `symbolMeshGenCode`).

```
module slateGen
  def generateCode : string -> slateDef.mesh -> string               // changed in PR1102
  def saveCode : appstate -> string -> slateDef.mesh -> db.recordID  // changed in PR1102
  def getImports : slateDef.mesh -> array(string)
module end
```

## Generate Mix code

The `generateCode` call returns a Mix module for the screen passed as string, i.e. it looks like
```
module NAME(m_params:data, m_transition:data)
  ...
module end
```
where `NAME` is the screen name.

You can store this code in the db and compile it as a module (see below).

You can feed this Mix code to a REPL. Remember that modules are not automatically run and must be imported and called first. For this you should additionally send code like this to the REPL:
```
import NAME(param, transition)
alias view_alias = NAME.view
cell view = view_alias
```
Here, `param` is the object with the parameters, and `transition` describes the visual transition effect when the screen is shown (can e.g. be an empty object).

## Save the code to the db

By calling `saveCode(appstate, screen, mesh)` the Mix code is stored in the database (as record with `_rmx_type: "file"`).

## Get the imported symbols

`getImports(m)` returns the names of the imported modules (i.e. the symbols and any other utility modules).