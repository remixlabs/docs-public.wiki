# Standard library - `logging`

(Available since PR#577.)

```
module logging
  def info : string -> null
  def warning : string -> null
  def error : string -> null
module end
```

These functions write log messages:
 - `logging.info(s)` with "info" severity
 - `logging.warning(s)` with "warning" severity
 - `logging.error(s)` with "error" severity

At present the messages are just forwarded to the client, where they are expected to end up in the console.