# Standard library - `http`

```
module http
  // map with keys "status" and "body", or possibly "error"
  // If "error" is present it is the only key. See the section below.
  type response = data

  // text or binary mode, since PR1547:
  case textMode
  case binaryMode
  type mode = textMode | binaryMode

  // Basic HTTP verbs. First arg is URL, second is config map.
  def delete : string -> data -> response
  def get : string -> data -> response

  // These three add a body string as second arg.
  def patch : string -> string -> data -> response
  def post : string -> string -> data -> response
  def put : string -> string -> data -> response

  // These three add a binary body as second arg.
  def patchBinary : string -> binary -> data -> response  // since PR1440
  def postBinary : string -> binary -> data -> response   // since PR1440
  def putBinary : string -> binary -> data -> response    // since PR1440

  // Generic request; put "method", "url", and optionally "body" keys in the single config map arg.
  def doRequest : data -> data

  // the default setting for config.mediaTypes:
  def mediaTypes : map(mode)  // since PR1547

  // Escape/unescape *components* of URLs
  def urlComponentEscape : string -> string
  def urlComponentUnescape : string -> string

module end
```

All of the `http` methods take a `configMap` final argument; it is allowed to be empty, `null`, or `undefined` if there are no optional behaviors that need to be set. The method-specific functions are all implemented in terms of `doRequest`, which is just a renaming of the FFI function `$http_do`, implemented in the VM.

The URL must use the scheme `https`, and cannot point to a local network name. (This is chiefly to prevent backdoor access to the (unauthenticated) amp admin port, but also to avoid exposing internal Kubernetes endpoints that would normally be available from inside the cluster.) You can get around these restrictions by running amp with the `-dangerous-http-mode` flag.

Supported configuration options:

* `{"params" : {"query": "my search"}}`

Query parameters, passed as a string->string map. (Stringable types are allowed for values.) You can also put query params into the URL directly, but you must choose one or the other, and if you use the URL, you have to do the URL encoding yourself.

* `{"basicAuth": {"username": "bones", "password": "dammitjim"}}`

HTTP Basic Authentication: set username and password.

* `{"oauthToken": "abc123..."}`

OAuth/Bearer token. Sets the header `Authorization: Bearer ${oauthToken}`. Can be a plain string, or the opaque amp token returned by `get_env().token`.

* `{"clientTLS": {"key": "-----BEGIN RSA PRIVATE KEY-----\nabc123...", "certificate": "-----BEGIN CERTIFICATE-----\ndef456..."}}`

Client TLS certificate in PEM format. PKCS1, PKCS8, and SEC1 EC keys are supported.

This option is not supported in the GrooveBox (client) VM.

* `{"headers": {"content-type": "image/cat-gif", "accept": "lolz"}`

Set arbitrary headers.

* `{"timeout": 60}`

A timeout in seconds to wait for a response before failing. Floating-point values are allowed. A timed out request will return a response map with the `"error"` key set, and no `"status"` or `"body"`.

This option is not supported in the GrooveBox (client) VM.

* `{"sendFrom": "server"}` (since PR 1113)

This setting controls whether the HTTP request is sent from the client or the server. Remember that we can run Mix code inside amp, and we can run Mix on the client (WebAssembly VM). The "natural" way of doing HTTP is to send it from the side that also runs the Mix code, and this is also the default (selected when the `sendFrom` field is missing or set to `"auto"`), i.e. it is sent from the server for the amp-based VM and from the client for the client-based VM.

If the client-side VM is used, and if it is connected to amp, you can also set this to `"server"` to force that the HTTP request is coming from the server.

If the server-side VM is used, it is imaginable to run the HTTP request from the client by setting this to `"client"`. Note, however, that this mode is not yet implemented.

Generally, the client mode has the disadvantage that the HTTP requests are covered by CORS but also the advantage that cookies can be sent with the request.

 * `{"returnBinaryResponseBody": true}` (since PR 1440)

If this setting is given and `true`, it is enforced that response bodies are returned as type `binary` (and never as strings). This also enables that response bodies are accepted that are not valid UTF-8 (or not convertible to UTF-8 if the VM supports this). Also see `mediaTypes` for a more fine-grained way to configure this aspect.

 * `{"mediaTypes": { "application/calendar+json": http.textMode, "*": http.binaryMode }` (since PR 1547)

This setting controls whether the response body is returned as `binary` or as `string`. This can be configured separately for each possible `Content-Type` of the response. You can use the wildcard `*` in the key, either in place of the minor type (e.g. `text/*`), or for the whole type, i.e. `*`. For example, `{ "text/*": http.textMode, "*": http.binaryMode }` would configure text mode for any "text" type, and binary mode for anything else.

If text mode is requested, the reponse will be parsed according to the character encoding described in the `charset` parameter (e.g. `text/plain;charset=UTF-8`). The decoder may run into issues - so far, however, the consequence is usually only that the Unicode replacement character is added to the result instead of the undecodable bytes.

If there is no `charset` given, it is first tried to decode the body as UTF-8, and if this is not possible without errors, the body will be decoded as ISO-8859-1 (which will never cause errors). 

If binary mode is requested, there is no decoding step needed, and the resulting body is represented as type `binary`.

If there is no `mediaTypes` option given, a reasonable default is used, which is also exported as `http.mediaTypes`.

## The response

The `response` is a map with these keys:

 - `error`: if present, a hard error occurred like a network error, and there is no response. In this case, all the other keys are missing in the response.
 - `status`: the response status code (e.g. 200)
 - `body`: the response body (a `string` unless `returnBinaryResponseBody` is enabled - see above). Note that `string` bodies are checked whether they are correctly encoded as UTF-8 (or, if possible, converted to UTF-8), and bad bodies are rejected (i.e. the `error` field is set instead).
 - `headers`: the response header map. The keys are canonicalized, i.e. the first letter after a hyphen is a capital letter, and the other letters are lowercase, e.g. `Content-Type`.
 - `requested_url`: the effective URL that was sent to the server (after dropping fragment identifiers, and after adding any query parameters)

## URL escaping

Following JavaScript's `encodeURIComponent`, our URL component escaper escapes everything except for RFC 3896 unreserved characters (`[-_.~A-Za-z0-9]`) plus `[*!()']`. Note that this includes escaping `+` as `%2B` and a space as `%20` -- the latter is generally fine in query parameters even though escaping spaces as `+` characters there is common.

This function should be used on _pieces_ of URLs, not full URLs, since it escapes URL delimiters like `/` and `:`. Note that reserved characters like `=` and `;` are allowed unescaped in URL paths and query parameters, to serve as custom application-specific delimiters -- clients may escape these or not, depending on the server's behavior. If you need _unescaped_ special characters, you should handle that aspect of URL construction yourself. Eg, instead of doing something like:

```
let foobar = "föo;bär";
let baz = "bäz;
let s = http.urlComponentEscape(foobar) + "/" + http.urlComponentEscape(baz);
...
```

do:

```
let foo = "föo";
let bar = "bär";
let baz = "bäz;
let foobar = http.urlComponentEscape(foo) + ";" + http.urlComponentEscape(bar);
let s = foobar + "/" + http.urlComponentEscape(baz);
...
```

Meanwhile, if you need to escape any of the characters `*!()'`, you'll either need to write your own escaping function, or escape them manually _after_ calling `http.urlComponentEscape`. (Escaping characters and then passing the result to `http.urlComponentEscape` will result in double escaping: `"%21"` would get escaped to `"%2521"`!)

For unescaping, the behavior is the reverse: percent-escaped characters are replaced by their values. Note that this includes percent escapes of characters that `http.urlComponentEscape` wouldn't bother escaping, eg, `%21` unescapes to `!`.