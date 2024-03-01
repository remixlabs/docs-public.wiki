# Standard library - `mime`

Since PR 1440.

```
module mime
  // Headers
  def formatHeaders : map(array(string)) -> bool -> string
  def parseHeaders : string -> map(array(string))
  def formatMediaType : string -> map(string) -> option(string)
  def parseMediaType : string -> option([string, map(string)])

  // The form-data message format
  type formElement =
    { value: binary,
      contentType: option(string),
      filename: option(string)
    }
  type formData = map(array(formElement))
  def formatFormData : formData -> bool -> [binary, string]
  def parseFormData : binary -> string -> option(formData)
module end
```

This module contains parsers and printers that cover aspects of the MIME standard (RFC 2045 and others), which are not only used for formatting email messages but also slipped into other protocols. In particular, there is the `form-data` media type which is a possible format for sending HTML forms (including file uploads).

## Headers
```
  def formatHeaders : map(array(string)) -> bool -> string
  def parseHeaders : string -> map(array(string))
  def formatMediaType : string -> map(string) -> option(string)
  def parseMediaType : string -> option([string, map(string)])
```

Standard-compliant headers use the character sequence CR/LF (codes 13 and 10) for marking line endings. However, this is not always followed, and you also find just LF (code 10) as line terminator in the wild. In the following, formatters accept a `bool` parameter `crlf` whether CR/LF is to be used (true) or just LF (false). Parsers can deal with both conventions automatically.

`formatHeaders(hdr, crlf)` outputs the header fields in `hdr` as string - each header is put into a new line, and a final empty line is also added. Every field can occur multiple times, and so the map `hdr` contains arrays of values (and not a single value only). Field names are canonicalized.

`parseHeaders(s)` parses the header in `s` in an error-tolerant way. Unparseable input is just ignored. Field names are canonicalized. This parser also supports continuation lines (rarely used nowadays).

`formatMediaType(mainType, params)` formats a media type as it is used for the `Content-Type` and `Content-Disposition` headers. Here, `mainType` is either just the major type (e.g. `text`) or the combination of major and minor type (e.g. `text/plain`). The main type is formatted with lower-case characters. The `params` are appended to the main type after a separating semicolon. The formatter knows about three encodings for parameters, and selects the simplest one automatically:
 - the parameter value follows without encoding - only possible if it is restricted to certain characters
 - the parameter value is enclosed in double quotes - only possible if the value is restricted to ASCII
 - the parameter value is encoded using the method in RFC2231 - covers all Unicode

Note that the encoding of parameters is in particular important for sending file names that contain space or Unicode characters.

The function returns `null` when there is no valid formatting for the input values, or `some(s)` when the string `s` is such a formatting.

Example: `formatMediaType("text/plain", {charset:"UTF-8"})` returns `text/plain; charset=UTF-8`.

`parseMediaType(s)` parses the media type in string `s` and returns the main type along with the map of parameters. This function can parse all forms the above formatter can produce, plus all of RFC2231 (like e.g. split parameters). If not parseable the function returns `null`, and `some([mainType, params])` otherwise. The main type and the names of the parameters are returned in lower case.

## The `multipart/form-data` message format
```
  type formElement =
    { value: binary,
      contentType: option(string),
      filename: option(string)
    }
  type formData = map(array(formElement))
  def formatFormData : formData -> bool -> [binary, string]
  def parseFormData : binary -> string -> option(formData)
```

Forms are represented as maps of `formElement`. The key in the map is the name of the form field. The associated value is an array of objects (should there be several elements with the same name) with three members:
 - `value` is the binary value of the field (remember that you can use the functions `binary.ofString` and `binary.toString` to convert strings to binaries and vice versa)
 - `contentType` is the media type of the field. Typically this is `null` for text fields and `some(mediaType)` for uploaded files.
 - `filename` is the file name of the field if it is an upload (usually only the base name is sent w/o any folder names). Set to `some(name)` if present, and `null` otherwise

Keep in mind that there is no complete specification of form data, as this is a feature from the "old days" of the web, and that the early browsers just defined somehow what is done in edge cases. In particular:
 - There is no convention what to do when a field occurs twice.
 - Text fields used to be sent without content type and character encoding, so it is unclear what the effective encoding is.
 - Unicode file names are sent with various methods (though current browsers seem to prefer the encoding of RFC2231).
 - There is no real standard for uploading several files at once - RFC2388 suggests to use a nested encoding with multipart/mixed, but in practice it is more common to add JS code to the client so that multiple files are added to a non-nested form.

For these reasons it is best to be as clear as possible when sending forms, and as tolerant as possible when receiving them.

The following two functions assume that you can process the `boundary` parameter. This is coming from the media type of the whole message, which is `multipart/form-data; boundary=<boundaryString>`.

`formatFormData(form, crlf)`: picks a boundary parameter and encodes the form as `multipart/form-data`. Returns a pair `[body, boundary]`. The bool `crlf` determines whether CR/LF is used as line terminator (true and recommended), or just LF (false).

This function doesn't set the `Content-Transfer-Encoding` header for the form elements, which means that the binary encoding is used.

`parseFormData(body, boundary)`: parses the `body` with the `boundary` parameter. Erroneous parts of the body are ignored. If at least one part can be decoded, `some(form)` is returned, and `null` otherwise.

This function doesn't interpret the `Content-Transfer-Encoding` header of the form elements, and always assumes that the binary encoding is used.