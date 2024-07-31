# Extra core library `driver` - `compilerREPL`

```
module compilerREPL
  // Since PR1831

  def sendCodeFromCompilerRes : appstate -> vm.connector -> compilerDriver.session ->
                                option(string) -> bool -> compilerDriver.res(null)
  def sendCodeFromCompiler : appstate -> vm.connector -> compilerDriver.session ->
                             option(string) -> bool -> null
  def evalRes : appstate -> vm.connector -> compilerDriver.session ->
                option(string) -> array(string) -> compilerDriver.res(null)
  def eval : appstate -> vm.connector -> compilerDriver.session -> option(string) ->
             array(string) -> null
module end
```

`sendCodeFromCompiler(appstate, conn, s, echoOpt, doInit)`: send the compiled code from `s` to the VM reachable under `conn`, replacing any previous code. "Sending" involves publishing the code at a session-specific topic path. If the code needs further libraries, these are also published so that the VM can find these.

`eval(appstate, conn, s, echoOpt, phrases)`: compiles `phrases` and sends the code to the VM. Any required libs are also sent to the VM.

`echoOpt`: see `vm.sendCode`

`doInit`: see `vm.sendCode`
