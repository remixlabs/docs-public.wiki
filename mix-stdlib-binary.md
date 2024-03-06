# Standard library - `binary`

```
module binary
  def empty : binary   // since PR 1657
  def length : binary -> number 
  def sub : number -> number -> binary -> binary
    // sub(startByte, endByte, b)
  def concat : binary -> array(binary) -> binary 
    // concat(separator, byteArrays)
  def indexOfLeft : binary -> binary -> number
    // indexOfLeft(toSearch, buffer)
  def ofString : string -> binary
  def toString : binary -> string
  def ofBase64 : string -> binary
  def toBase64 : binary -> string
  def ofToken : token -> binary
module end
```

Note that the `to/ofBase64` functions encode/decode to base64, while the `to/ofString` functions simply interpret the byte array as a string. The resulting string may not be printable, or indeed, correspond to any particular character encoding. Use with care!