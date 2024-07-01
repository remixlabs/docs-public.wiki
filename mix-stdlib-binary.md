# Standard library - `binary`

```
module binary
  def empty : binary                                     // since PR 1657
  def length : binary -> number 
  def sub : number -> number -> binary -> binary
    // sub(startByte, endByte, b)
  def concat : binary -> array(binary) -> binary 
    // concat(separator, byteArrays)
  def concatStream : binary -> stream(binary) -> binary  // since PR1817
  def indexOfLeft : binary -> binary -> number
    // indexOfLeft(toSearch, buffer)
  def byteAt : number -> binary -> number                // since PR1817
  def fromByte : number -> binary                        // since PR1817
  def ofString : string -> binary
  def toString : binary -> string
  def toStringResult : binary -> result(string,string)   // since PR1545
  def ofBase64 : string -> binary
  def ofBase64Result : string -> result(string,binary)   // since PR1545
  def toBase64 : binary -> string
  def ofHex : string -> binary                           // since PR1817
  def ofHexResult : string -> result(string,binary)      // since PR1817
  def toHex : binary -> string                           // since PR1817
  def ofToken : token -> binary
  def formatRmxCode : data -> result(string,binary)      // since PR1581
  def parseRmxCode : binary -> result(string,data)       // since PR1581
module end
```

Note that the `to/ofBase64` functions encode/decode to base64, while the `to/ofString` functions simply interpret the byte array as a string. The resulting string may not be printable, or indeed, correspond to any particular character encoding. Use with care!