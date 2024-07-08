# HTTP API for the Remix platform server

[TODO: some of the DB details should get moved to [database](database).]

Database endpoints all take the form `/<app_name>/*`, where `app_name` is
arbitrary but must be at least two characters long, and can't start or end in
whitespace. You must create an app before using it; see the documentation for
the `/<app_name>` endpoint below. The server manages an arbitrary number of
apps, each of which corresponds to its own database.

To any app-related URL you can add the query parameter `"inmem"`. If this is set
to `"true"`, instead of a persistent app, an in-memory one is accessed, with a
name given by the URL as usual. On-disk and in-memory apps have separate
namespaces, so you can use on-disk and in-memory apps with the same name, and
they are completely distinct. In-memory apps survive for the life of the server
process. Currently, this is typically a few days, so do not rely on in-memory
apps for anything non-ephemeral.

Basic CRUD operations on documents are available at `/<app>/documents`. Creating
a document is a POST to `/<app>/documents`, which returns a string ID on
success. The created document's URL is now `/<app>/documents/<id>`; you can
retrieve the document with a GET, update it with PUT, and delete it with DELETE.

All documents are represented as basic maps with string keys. They can be
retrieved in three encodings: JSON,
[MessagePack](https://github.com/msgpack/msgpack/blob/master/spec.md) binary, or
MessagePack plus Base64 encoding for plain ASCII. For all endpoints accepting or
returning structured data, JSON is the default format. You can select which you
want, for both input and output, with the `Accept` and `Content-Type` headers:
use `application/json`, `application/msgpack`, or `application/msgpack+base64`,
respectively. There is also legacy support for specifying both input and output
formats with a URL path suffix: `.json`, `.mp`, or `.mp64`.

You can also upload to any POST or PUT endpoint with HTTP form data, provided
your data consists only of an object with string keys and values. Indicate this
by using the `Content-Type: application/x-www-form-urlencoded` header.

*Warning:* `curl` by default sets `Content-Type` to
`application/x-www-form-urlencoded` if you pass body data and don't set this
header. So when making PUT and POST requests with `curl`, always set this header
explicitly, or the server will misinterpret it.

Finally, a few endpoints, like invoking an agent and selecting a specific field
value from the output, might return a value other than a JSON/MessagePack
object. In these cases you can also set the `Accept` header to `text/html`,
`text/javascript`, or `text/plain`. If you specify a text encoding, but the
response isn't a string or byte array, the server falls back to JSON.

All standard JSON data types are allowed (except for numbers that do not fit in
`float64`). To accommodate data types that do not exist in JSON, we use a system
of tags. Tagged custom types are expressed as tagged
maps:

```json
{
  "_rmx_type": "{tag}bin",
  "data": "AAQ="
}
```

### Standard special types

#### `bin`

```json
{
  "_rmx_type": "{tag}bin",
  "data": "AAQ="
}
```

is interpreted as a byte slice whose value is the base64 decoding of the data
after the tag. In MessagePack input/output, these values are simply represented
with the native byte array type so this tag is not used.

#### `case:db.ref`

```json
{
  "_rmx_type": "{tag}case:db.ref",
  "_rmx_value": "123"
}
```

is an internal reference to a document with ID `"123"`. A ref to a particular
document is the same value as that document's `_rmx_id` field.

The strange format comes from refs' (WIP) internal representation as a case type in
Mix.

#### `blob`

The `blob` tag is a special type for data upload: blob data is broken out and
saved as its own document. See [creating documents](#creating-documents) below.

#### `undefined`

```json
{"_rmx_type": "{tag}undefined}"}
```

represents the Mix value `undefined`, the result of accessing a missing field on
an object. In Mix, it cannot be saved as the value of a cell or put in an
object, but in the database you may need to refer to it, so the value exists.

#### `str`

```json
{
  "_rmx_type": "{str}{tag}bin",
  "data": "AAQ="
}
```

Escaping the `_rmx_type` field with `{str}` prevents special interpretatation of
the `{tag}`; this serialization represents the literal map `{_rmx_type:
"{tag}bin", data: "AAQ="}`, not a binary value.

#### Addendum: specifying JSON escaping

Many amp endpoints can handle input and output that might or might not represent
escaped Mix values; e.g., input might contain encoded JSON maps like the above.
This is assumed for database inputs, but for agents, e.g., there are
`inputEscEnabled` and `outputEscEnabled` flags that control whether we parse the
input as potentially having escaped values, and whether we format the output
with escaped values, respectively. Similarly, in the Mix standard library, there
are `string.formatJSON` and `string.formatEscJSON` as well as `string.parseJSON`
and `string.parseEscJSON`, which differ on whether escaping is
performed/accepted.

### Metadata

Once you add a document to the database, a number of metadata fields are
attached automatically, most of whose meaning should be clear. For example,
adding the object `{"foo": "bar"}` to the database and then retrieving it, you
should get something like:

```json
{
  "foo": "bar",
  "_rmx_id": {"_rmx_type": "{tag}case:db.ref", "_rmx_value": "LCp_smWyzwVncN_o_zUJiR_YGjwghi59",
  "_rmx_created_by": "user@example.com",
  "_rmx_last_modified_by": "user@example.com",
  "_rmx_last_modified_at": "2018-02-12T22:05:19Z",
  "_rmx_created_at": "2018-02-12T22:05:19Z",
  "_rmx_rev": {"_rmx_type": "{tag}case:db.ref", "_rmx_value": "sdg98p23qavi00asfdsk_asdf_2342nx",
  "_rmx_row": 42,
  "_rmx_deleted": false
}
```

The `"_rmx_id"` field is the document ID for use in updates, deletes, and
creating references. The created/modified by/at keys are creation/update
metadata. The username for created/modified by is the username stored in the
client's JWT auth token. If the document is an update to a previous version, a
`_rmx_previous` field will be present. Its value is the `_rmx_rev` of the
updated version. Note that none of these fields is user-editable. `_rmx_row` is
the integer row number of this revision in the DB, and can be used to manually
mark that revision superseded if necessary.

### Profiling

There are a couple of debugging tools to get performance data out of a running
server on a per-request basis. If you pass the `?trace=` flag to any request,
timing information will be printed in the server logs. (See the
[Deployment](#deployment) section below for how to see the server logs for any
given org.)

If you pass the `?profile=some_name` flag, a CPU profile will be generated for
that request's handler and saved in the special `_rmx_perf` app. You can then
pull that data out of the DB and use `go tool pprof` to analyze it. This is kind
of a pain, so a utility is included to automate the process: `bin/get-profile`.
Examples:

    bin/get-profile https://remix-dev.remixlabs.com myprofile -png > myprofile.png

Note that the output is always on stdout, so for image formats you definitely
want to redirect to a file. The final argument is any format style
that `go tool pprof` accepts; `-text` is the default. The first two arguments
are the DB endpoint (with org if not local) and the name of the profile (the
value of the
`profile` flag you passed).

### Managing apps (AppMetas in the builder)

    POST   /<app>
    GET    /<app>
    PUT    /<app>
    DELETE /<app>

Creates, describes, updates, or deletes an app. For the POST case, you can pass
a JSON object as the body, which becomes metadata associated with the app. GET
returns the metadata object if the named app exists.

Creating an app grants you builder access to that app; currently all users are
allowed to create apps, and delete access is implied by builder access.

    GET /

Returns a list of all apps that the requesting user has builder access to, as a
list of objects with metadata.

### Multi-app actions (copy, rename, export, import, etc.)

    POST /x/apps/import

Upload, as a multipart form, a ZIP or Msgpack file representing an app. A new
app is created, with a name taken from the `dest` form field if present, or the
name of the file in the form, with the suffix removed. The input file should be
the output from an export or package action (see below), and be passed as the
`file` form field. Example with curl:

```
    curl 'http://localhost:8001/x/apps?action=export&orig=myapp' -o myapp.zip
    curl -F dest=newapp -F file=@myapp.zip http://localhost:8001/x/apps/import
```

    GET|POST /x/apps

Executes an app action, with details specified by query parameters or a POST
form. The `action` parameter specifies the action and other parameters provide
options. The available actions and their options are below. For true/false
options, you can pass `"true"`, `"yes"`, or `"1"` as the string value. Options
are optional and strings unless otherwise noted.

#### `compact`

Creates a copy of an app, with no history or deleted records by default. This is
equivalent to `copy` but with different defaults.

* `orig`: [required] name of source app
* `dest`: [required] name of destination app
* `display-name`: [default=<dest>] display name of destination app
* `pred`: query string to apply
* `sup`: [bool, default=false] include superseded records (old versions)
* `del`: [bool, default=false] include deleted records

#### `copy`

Creates a copy of an app, with all history and deleted records by default.

* `orig`: [required] name of source app
* `dest`: [required] name of destination app
* `display-name`: [default=<dest>] display name of destination app
* `pred`: query string to apply
* `sup`: [bool, default=false] include superseded records (old versions)
* `del`: [bool, default=false] include deleted records

#### `export`

Export an app as a ZIP file, including a possible filter as in `compact` and
`copy`. Like `copy`, `export` includes all history by default.

* `orig`: [required] name of source app
* `pred`: query string to apply
* `sup`: [bool, default=false] include superseded records (old versions)
* `del`: [bool, default=false] include deleted records

#### `fix`

Attempt to apply some disk corruption fixes to a database's record file. Also,
optionally, performs a reindexing (reconstructing the index from the records on
disk). The output is a new app; the original app is not changed.

* `orig`: [required] name of source app
* `dest`: [required] name of destination app
* `index`: [bool, default=false] whether to reindex or not

#### `garbage-collect`

Prune, in-place, a database to remove superseded or deleted records.

* `orig`: [required] name of source app
* `cutoff`: if present, a cutoff time after which to keep history. Same format
  as DB timestamps: `2006-01-02T15:04:05.000Z`

#### `package`

Export only the metadata and binary executable assets of an app, as a binary
Msgpack file.

* `orig`: [required] name of source app
* `bare`: [bool, default=false] whether to only include the app metadata

#### `remote-export`

Same as `export`, but instead of returning a ZIP file we upload it to a
specified remote URL.

* `orig`: [required] name of source app
* `dest`: [required] URL to upload to
* `pred`: query string to apply
* `sup`: [bool, default=false] include superseded records (old versions)
* `del`: [bool, default=false] include deleted records

Any headers in the form `X-Remote-Foo` will be passed to the remote endpoint
with the `X-Remote-` prefix removed.

#### `remote-package`

Same as `package`, but instead of returning a Msgpack file we upload it to a
specified remote URL.

* `orig`: [required] name of source app
* `dest`: [required] URL to upload to
* `bare`: [bool, default=false] whether to only include the app metadata

Any headers in the form `X-Remote-Foo` will be passed to the remote endpoint
with the `X-Remote-` prefix removed.

#### `remote-import`

Same as the `/x/apps/import` endpoint, but instead of uploading a ZIP or Msgpack
file you specify a URL to retrieve it from.

* `orig`: [required] URL to download from
* `dest`: [required] name of destination app

Any headers in the form `X-Remote-Foo` will be passed to the remote endpoint
with the `X-Remote-` prefix removed.

#### `rename`

Rename an app.

* `orig`: [required] name of source app
* `dest`: [required] name of destination app
* `display-name`: [default=dest] display name of destination app

### `.remix` files

A `.remix` file is a zip file containing a manifest `manifest.json` file,
msgpack files containing executables and libraries for different apps and a
`records.mp` file with arbitrary records from different apps.

#### `/x/apps/export`

POST a manifest json body with the following fields, returns a `.remix` file.

* `apps`: [required] JSON object with app name keys and boolean value of whether
  the app should persist on install
* `records`: [required] JSON object with app name keys and array of
  string `_rmx_id`s
  and new record objects to be added upon import.
* `metadata`: [required] arbitrary json object to store in the manifest
* `setup`: Name of the app that contains a `_rmx_setup` agent that is invoked
  with
  the `records` and `metadata` in-param. This is useful for
  pre-and-post-processing the
  records after installation. If this field is empty, the `records` are
  automatically inserted into the apps directly.
* `bare`: List of app names to only include AppMeta and not the executables
* `builderAssets`: List of app names to include builder assets for.
* `databases`: List of app names to include the entire database for.
* `overrides`: JSON object with app name keys and JSON object values for their 
  overrides such as `constants`, `patches` etc.

Here's the overview of this workflow:

```
for app in apps:
  create app.mp
  include AppMeta
  if app not in bare:
    include executables and libraries
  if app in builderAssets:
    include builderAssets
  include resources for app
create records.mp
for app in records:
  for rmx_id in apprecords[app]:
    include record with rmx_id
```

Notice that `records` the other fields don't affect one another.

This endpoint also supports the GET method with the manifest json inside a
`manifest` param.

The name of the downloaded file can be overridden by providing a `filename` URL
param (defaults to `package`). The `.remix` extension will automatically be
appended.

By default, debug bytecode (location information for stack traces) is not
included; set the query param `includeDebug` to `true` to include it.

#### `/x/apps/upload`

POST the `.remix` package, returns the manifest with an additional `id` field

* `file`: [required] multipart file upload

#### `/x/apps/install`

POST the `id` field received from the upload endpoint to install the package.

Unless a `force` param is specified, the app libraries and executables are
only overwritten if their `last_published_at` appmeta is greater or equal to the
installed app. Records are inserted or passed to `_rmx_setup` regardless of this
param.

* `id`: [required] id returned from the upload endpoint
* `force`: whether to overwrite newer app libraries and executables

#### `/x/apps/remote-export`

Same as `/x/apps/export`, but instead of returning a .remix file we upload it to
a specified remote URL. Only `POST` requests with manifest in the body are
supported. The same `includeDebug` query parameter as for `/x/apps/export` is
supported.

* `url`: [required] URL to upload to

The uploaded file has the content type `application/octet-stream`. Any headers
in the form `X-Remote-Foo` will be passed to the remote endpoint with the
`X-Remote-` prefix removed.

#### `/x/apps/remote-fetch`

Same as the `/x/apps/upload` endpoint, but instead of uploading a `.remix`
file you specify a URL to retrieve it from.

* `url`: [required] URL to download from

Any headers in the form `X-Remote-Foo` will be passed to the remote endpoint
with the `X-Remote-` prefix removed.

#### `/x/apps/remote-install`

Same as invoking the `/x/apps/remote-fetch` endpoint followed by the
`/x/apps/install` endpoint.

* `url`: [required] URL to download from
* `force`: see `/x/apps/install`

Any headers in the form `X-Remote-Foo` will be passed to the remote endpoint
with the `X-Remote-` prefix removed.

### Files

The `file` standard lib functions provide a portable interface to store and download files
inside an app. Amp also serves these files publicly and they can be accessed by the `url` field.

The structure of a `file` data type is:
```
 {  app: string,
    path: string,
    kind: string,
    metadata: data,
    url: url,
 }
```

* `app`: name of the app the file belongs to
* `path`: UNIX-style absolute paths.
* `kind`: One of `persisted` or `client`. Persisted files are stored on the server and client files only exist in the client and can be uploaded to the server using `/x/uploadFile`.
* `metadata`: This is intended to store ephemeral data associated with a file. For example, amp adds a `_rmx_upload_url` to the metadata for the client files.
* `url`: the public URL for the file.

### GET `/<app>/files/*`

Serves files for `<app>`. This is the prefix in the `file.url` field.

### PUT `/x/uploadFile`

Creates a file with the supplied body. The entire body is treated as the file content. 
Returns the `file` with a 201 on success. This endpoint follows the S3 model and does not 
support multi-part upload.

* `_rmx_upload_token`: [required] the upload token is included in the query of `_rmx_upload_url` 
url inside the `metadata` field returned by the `file.register` stdlib function. 

### GET `/<app>/files`

List files in `path`. Returns a list of `file`s.

* `path`: path for the list of files to return, defaults to `/`

### POST `/<app>/files`

Creates new persisted file or copies existing one. The body should be a multi-part form.
Returns the `file` with a 201 on success.

`path`: [required] path of the new file
and one of the following
* `data`: multipart file: creates a new file 
* `src`: copies `app`’s src into `app`’s path
* `src` and `srcApp`: copies `srcApp`'s `src` file into `app`’s `path`

### PUT `/<app>/files`

Renames `src` to path. Returns a 200 with an empty body on success.

* `src`: [required] source path
* `path`: [required] new path

### DELETE `/<app>/files`

Deletes `path` from path. Returns a 200 with an empty body on success.

* `path`: path of file to delete

### Creating documents

    POST /<app>/documents

Create a new document with contents from the POST body. Returns status 201 and
the new document's ID if successful. In either format, you can also pass an
array of objects instead of a single object, in which case the return is a
newline-separated sequence of IDs.

The encoded object(s) can contain any valid JSON or MessagePack types (as
appropriate), although it must be valid JSON if you want to retrieve it as JSON
later. You can refer to existing objects either by including them directly:

```json
{
  "name": "chris",
  "boss:": {
    "name": "fred",
    "_rmx_id": {"_rmx_type": "{tag}case:db.ref", "_rmx_value": "123"},
    "...": "..."
  }
}
```

or by using a special reference type, which is encoded as a tagged map:

```json
{
  "name": "chris",
  "boss:": {"_rmx_type": "{tag}case:db.ref", "_rmx_value": "123"},
}
```

Note that the former case is actually just collapsed to the latter by the
server, and in particular, you can't update the nested document this way; only
the `"_rmx_id"` field of the nested map matters.

**Batch create with temp IDs**: if you pass multiple documents to the creation
endpoint, you can assign them temporary IDs and then use those for refs between
the documents. Just use a value like `{"_rmx_type": "{tag}case:db.ref",
"_rmx_value": "123"}` for both the `_rmx_id` of one record and the value of any
references to it, and the tempoary ID will be replaced with a real ID and
resolved in refs within the batch creation. Temp IDs are not available for refs
in later creation calls.

**Nested object expansion**: There is a special "blob" type that you can submit
to cause a nested map to be broken out into its own document:

```json
{
  "my_pic": {
    "_rmx_type": "{tag}blob",
    "data": "abc123"
  }
}
```

Namely, the result will look like

```json
{
  "my_pic": {"_rmx_type": "{tag}case:db.ref", "_rmx_value": "xyz"}
}
```

with another doc added with ID `"xyz"` and content

```json
{
  "_rmx_type": "blob",
  "data": "abc123"
}
```

You can add arbitrary annotations to custom type tags like `ref` and `blob`; in
particular if you add an annotation to a `blob` tag, that annotation is
interpreted as a Media Type (MIME type) when retrieving that blob via the `/raw`
endpoint (see below). You can add an annotation like: `{"_rmx_type":
"{tag}blob:image/png", "data": "abc123"}`. Internally, this is handled by using
the annotation to set the `"_rmx_content_type"` field.

### Other endpoints

    GET /<app>/documents/<id>

Retrieve a document by ID. Returns 200 and the encoded doc on success.

    PUT /<app>/documents/<id>

Update a document by ID, with contents given by the PUT body. The old document
is completely replaced by the new one, not merged. Returns 204 on success.

    PATCH /<app>/documents/<id>

Patch (upsert) a document by ID, with contents given by the PATCH body. The old
document is merged with the new one, with the new version's fields taking
precedence. Returns 204 on success.

    DELETE /<app>/documents/<id>

Delete a document. Returns 204 on success. After deletion GETing the ID will
return a 404. Deleting again returns 204.

    DELETE /<app>/documents?ids=<json list of ids>

Batch delete a list of IDs. The query param `ids` should be a percent encoded
list of ID strings. The return value is a map with keys `"deleted"`,
`"not_found"`, and `"error"`. `"deleted"` is a list of successfully deleted IDs,
and `"not_found"` is a list of IDs that were not found, which is not considered
an error. `"error"` will be non-empty for any other error, such as a
badly-formatted input list. Returns 201 on success.

    GET /<app>/query?query=<query_string>

Return the results of a query, given a query string. Omitting the query string
or passing an empty one returns all documents. Sorting isn't currently
supported; documents are returned in LIFO order. You can include projections in
the query string, eg, `_rmx_type == "person" | {name, title}` returns a list of
`"person"` records, with just the fields `"name"` and `"title"` included (plus
metadata fields like `"_rmx_id"`). The full query language is documented in the
[Mix wiki](https://github.com/remixlabs/docs-public/wiki/mix-queries). You can
pass the parameters `includeDeleted=true` and `includeHistory=true` to include
deleted and superseded records, respectively.

    GET /<app>/records

Return the entire contents of the database. Note that "records" are a lower
level of abstraction than documents, which are stored as a series of revisions
in an append-only data store.

    POST /<app>/records

Create a raw record or records; only used internally.

    DELETE /<app>/records/<key>

Mark a revision superseded; can specify either an `_rmx_rev` value or a row.
Also only for internal use.

    DELETE /<app>/records

Delete the contents of an app (but not its metadata, eg, who can access it).
Whereas deleting documents doesn't remove anything from the database (they're
just marked deleted in a new revision), this method actually deletes everything.

    GET /<app>/raw/<id>[?data=<field_name>]

Retrieve a field of a document as raw bytes. By default, the `"data"` field is
returned, but you can specify a different field as the `data` query param. If
an `_rmx_content_type` field is present in the doc, it is sent as the
`Content-Type` header.

    GET|POST /<app>/webhooks/<id>

Post data to an inbound webhook. This presumes a webhook record with the given
ID exists in the database. A webhook record looks like
`{_rmx_type: "inbound_webhook", mix: {"executable": <id>, "module": "foo"}`. The
mix executable defines a module to be run with the posted data as input.
If `"executable"` is empty, we search for the most recent. The `"mix"` object
can also take `"field"`, `"output"`, `"async"`, and `"timeout"` parameters.
`"field"` specifies a field to project out of the resulting object. `"output"`
specifies the name of the out cell to return (default is `"output"`). `"async"`,
if true, says not to wait for foreground but asynchronous routines to finish
before returning. `"timeout"` specifies how many seconds to wait for the module
load to run to completion before timing out and returning an error, or in async
mode, how long to run the session in the background waiting for foreground
routines to finish. `"inputEscEnabled"` and `"outputEscEnabled"` whether Mix
values are parsed in the input or escaped in the output, respectively. (Without
these options set, the default is to leave escaped Mix values as-is in the
input, and to fail if the output includes Mix values that do not have plain
JSON equivalents.) See the webhook tests for examples.

Some example webhook modules:

```
// Just echo the input back to the client
module echo(inp:data)
cell output = inp
module end
```

```
// Save and echo the saved version
module save(inp:data)
var cell i
cell output = i
def save = action(obj) { let r = db.saveOne(_, null, obj); i = r }
initializer { viewstack.scheduleFG(save, inp) }
module end
```

Both the input and output are of Mix type `data`, so in addition to objects,
lists, numbers, strings, bools, and `null` are allowed. A successful execution
will result in a 200 status code.

    GET|POST /<app>/agents/<module>

Similar to the webhooks endpoint, but you don't have to configure anything in
advance. Instead, the configuration goes in the URL path and query parameters.
The last component of the path is the module to load, and the rest of the
options in the `mix` field of a webhook can be specified here as query
parameters, eg, `/myapp/agents/echo?output=my_out&field=name`. If you pass the
`includeRawBody=true` parameter, then an environment variable `"requestBody"`
will be set with the raw (string) value of the POST body.

    GET|POST /<app>/lambda/<module>

Basically the same as the `agents` endpoint but a bit lighter-weight: only the
module you're invoking is loaded.

    POST /<app>/link?endpoint=<endpoint>

Create a shareable anonymous link to a particular endpoint in the same app. The
endpoint query parameter should be the part of an Amp URL that follows the app
name, eg `/webhooks/123.json`. An absolute URL string will be returned, which
can then be used just like the provided endpoint, but without authentication.
The shared endpoint can include query params. Query params can be passed to the
shared link as well, and the two sets of params will be combined when handling a
request to a shared link, with the params saved in the original endpoint taking
precedence.

    GET /<app>/entities

Helper method for the editor: returns a list of all values of the `"entity"`
field in the database.

    POST /<app>/track

Access the `track` messaging API. This endpoint accepts and returns JSON
strings. The API is documented in the [[track wiki|amp-track]].

    [Websockets] /<app>/track.ws

The same `track` API, but accessible as a Websockets connection. Note that while
the HTTP API is a one-to-one message model, the Websockets connection allows
asynchronous responses, so output is sent as it becomes available.

    GET|POST /<app>/track/repl

A browser-based REPL for `track` debugging.

    POST /<app>/resources

Upload a resource to be included inside the app. The supported fields are:

* `file`: (file) file to upload
* `name`: (string) name of the resource
* `public`: (bool) whether the resource is publicly accessible over the web
  server
* `bundled`: (bool) setting this to true expects the `file` to be a .zip file
  and `public` to be true. The .zip file is extracted to disk.
* `metadata`: (string) arbitrary string data used by the builder
* `src`: (string, optional) app to copy an existing `name`d resource from. All
  other fields are ignored if used.

Returns `name`, `bundled`, and `public`.

    GET /<app>/resources

Retrieve a list of all resources. The returned fields are `name`, `bundled`,
`public` and `metadata`.

    DELETE /<app>/resources/<name>

Deletes the `name`d resource. Returns `name`, `bundled`, `public` and
`metadata`.

    GET /<app>/public/<identifier>

Retrieve the public resource file. This should be retrieved by using
`resource.url` or `resource.bundleUrl` mix functions.

    GET /<app>/runtime.json

Retrieve the runtime metadata file. This is passed as `runtime_metadata` field
to the `msg_compile_build` track message during app "publish".

    GET /x/auth

Placeholder for a multi-provider auth splash screen; for now, redirects to the
default auth handler.

    GET /x/auth/google

Google auth page, directs you to a Google OAuth flow. On a successful callback
from Google the client gets an auth token and is redirected to a URL passed as a
`"redirect"` query parameter, defaulting to `"remix://oauth-login"`. More
[below](#Access-control)

    POST /x/token

Get an amp token, either renewing an existing one, or anonymously, getting an
"anonymous token". By authenticating the usual way, you can exchange an existing
amp token for one with a later expiration date. The default token lifetime is 30
days, but you can specify a shorter one with the `lifetime` query parameter (the
value is a number of seconds, eg, `/x/token?lifetime=3600` yields a one-hour
token). If you do not authenticate with an existing amp token, this endpoint
returns an anonymous token, which defaults to a lifetime of 24 hours. Such a
token can be used to maintain a persistent but anonymous identity across amp
requests. If this is the central auth server, the token is signed with the
central auth key and will work on any normal amp server.

    POST /x/mkLocalRootToken

Only available on the admin port. Returns an amp token for the root user, with a
one-hour lifetime. You can post a JSON body, which is parsed to set the custom
user claims in the token, like `email` or subscription info. (The standard JWT
claims like `exp` cannot be set this way.)

    GET /x/profile

Returns, as a JSON map, the user's profile information (stored in the auth
token). Currently, just the email address, plus name and subscription info if
available.

    GET /x/userID

Returns the user ID corresponding to the email given by the query parameter
`email`, or the authenticated user if no `email` parameter is passed. Except for
the current-user case, this is only available on the central auth server
(`auth.remixlabs.com`).

    GET /x/build

Returns the Circle CI build number, if this is a deployed build.

    GET /x/sha1

Returns the git SHA1 of the commit used to build the server (works locally,
too).

    GET /x/version

Returns the JSON version object for the server, which is of the form:

```json
{
  "abi_major": 0,
  "abi_minor": 1,
  "amp": "123",
  "compiler": "1.25",
  "compiler_available": true,
  "groovebox": "456",
  "mixswift": "789",
  "remix": "1.25.42",
  "stdlib_id": "stdlib-1@6ff58c5884adfdf361d5f2c2f77cdeab",
  "turntable": "1234"
}
```

    POST /x/builder-migrate?migration=M_019&persistent=false&db=db1&db=db2

Runs the latest builder migration script and stream the output back. Currently
available to any Remix user. You must specify `persistent=true` to save the
results to the DB. You can pass one or more database names to only migrate
specific apps, or if none are passed all apps will be migrated.

    GET /x/health/memory/{check}

Memory health checks. Accepted values of `check` are `alloc` (current heap
usage), `sys` (total memory taken from the OS, which generally does not
decrease), `total` (total system memory), as well as `free`, `used`, and
`cached`, which have their usual system-provided meaning. These return raw
numbers of bytes as text. You can also append a suffix `.mb` or `.gb` to the URL
and the result will be expressed in MB or GB. For each quantity other than
`total` you can also request `alloc_fraction`, e.g., and get it as a fraction of
`total`.

    GET /x/health/cpu?time=t

CPU health check: returns the fraction of available system CPU used by all
processes, averaged over `t` seconds (default is 1).

    GET /x/health/disk/{check}

Disk health check: returns information about the database disk. Accepted values
of `check` are `free`, `used`, `total`, and `used_fraction`. The result is
expressed in bytes unless you add a suffix `.mb` or `.gb` to the URL, which
specifies MB or GB instead.

    GET /x/debug/pprof/<profile>?debug=<flag>

Returns debugging profile information for the server, using the `pprof` module.
The output is the output of the call `pprof.Lookup(profile).WriteTo(w, debug)`;
`debug` defaults to 0. For example, `GET /x/debug/pprof/heap` returns
information about in-use heap allocations. For the specific case of the `heap`
profile, the
`gc` flag can be set to an integer greater than 0 to force garbage collection
before running the profile.

[Predefined profiles](https://golang.org/pkg/runtime/pprof/#Profile):

* `goroutine`    - stack traces of all current goroutines
* `heap`         - a sampling of all heap allocations
* `threadcreate` - stack traces that led to the creation of new OS threads
* `block`        - stack traces that led to blocking on synchronization
  primitives
* `mutex`        - stack traces of holders of contended mutexes

Other pprof-supplied [endpoints](https://golang.org/pkg/net/http/pprof/):

* `/x/debug/pprof/`        - an index HTML page linking to the profiles above
* `/x/debug/pprof/cmdline` - the command line used to start the server
* `/x/debug/pprof/symbol`  - a map of program counters to function names (need
  to specify counters in the request,
  see [source](https://golang.org/src/net/http/pprof/pprof.go?s=5467:5518#L162))
* `/x/debug/pprof/profile?seconds=N` - run an N-second CPU profile (N defaults
  to 30)
* `/x/debug/pprof/trace?seconds=N`   - trace execution for N seconds (N defaults
  to 1)

Locally, you can GET and process pprof data like:

`go tool pprof --pdf bin/amp http://localhost:8001/x/debug/pprof/heap > heap.pdf`

Remotely, you can download the data and then process with `go tool pprof`.

With zsh:

`go tool pprof -pdf =(curl --silent -H "Authorization: Bearer $AMP_PROD_TOKEN" https://staging.remixlabs.com/a/x/debug/pprof/heap) > heap.pdf`

With bash:

```
curl --silent -H "Authorization: Bearer $AMP_PROD_TOKEN" https://staging.remixlabs.com/a/x/debug/pprof/heap -o heap.prof
go tool pprof -pdf heap.prof > heap.pdf
```