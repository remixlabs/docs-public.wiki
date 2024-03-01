# Standard library - `resource`

### Warning: Resources are now soft-deprecated and will be removed in the future. Please migrate to [file](stdlib-file) instead.

```
module resource
  def url : option(string) -> string -> result(url, string)
  def bundleUrl : option(string) -> string -> string -> result(url, string)

  def get : option(string) -> string -> result(binary, string)
module end
```

All of the `resource` functions take an optional DB name as their first argument. If this is `null`, the current DB is assumed. The second argument is the `name` of the resource. In a `bundled` resource, the `bundleURL` function takes in the path inside the bundle as the third argument. 

### Implementation details
Resources are stored in two different places. First inside the database as a `_rmx_type == "resource"`. This is to be used only during build time. When an app is compiled, a `resource.json` file is created inside the DB directory that is the snapshot of the aforementioned records.

When an app is running, the `resource` functions return only from the `resource.json` while during development they return from the DB records as well. Also, resources are stored with content-hash filenames on disk to make it easy for web serving.

The URLs are returned in the environment-specific format. On the web, they return `http(s)://` URLs while inside widgets they return `file://` URLs.