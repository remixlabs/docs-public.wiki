# Standard library - `env`

```
module env
  // Type for platform_version
  type version_t = { remix:string, abi_major:number, abi_minor:number, compiler:string, amp:string, turntable:string, groovebox:string, mixswift:string, compiler_available:bool, stdlib_id:string }

  // Type for hostEnvironment (defined in stdlib.mix)
  case builderEnvironment          // Amp/builder REPL
  case serverEnvironment           // Amp/not builder REPL
  case webEnvironment              // client VM/groovebox JS
  case widgetEnvironment           // mixrun/libmixrun
  case agentServerEnvironment      // mixrun/mixer for agent server
  case unsetEnvironment            // environment didn't pass a value
  case unhandledEnvironment(string) // environment passed a value we don't understand (a newer runtime, possibly)
  type hostEnvironment_t =
    builderEnvironment | serverEnvironment | webEnvironment | widgetEnvironment | agentServerEnvironment | unsetEnvironment | unhandledEnvironment(string)

  // Variables
  def platform_version : version_t
  def hostEnvironment : hostEnvironment_t
  def org : string
  def workspace : string
  def user : string
  def userIsVerified : bool
  def userPseudonym : string
  def app : string
  def isBuilder : bool

  def token : null -> data
  def get : string -> data
  def getWithDefault : data -> string -> data
  def getNumber : string -> number
  def getNumberWithDefault : number -> string -> number
  def defined : string -> bool
  def keys : null -> array(string)
  def initial : map(data)
  def current : null -> map(data)

  // URLs
  def backendBaseURL : string
  def localBackendBaseURL : string
  def frontendBaseURL : string
  def agentBaseURL : string
  def localAgentBaseURL : string

  // URL construction
  def runtimeURL : string -> string -> string -> data -> string
  def previewURL : string -> string -> string -> data -> string
  def builderURL : string -> string -> string -> string
  def agentURL : string -> string -> string -> string
  def persistentAgentURL : string -> string -> string -> string
  def authRedirectURL : string -> string -> string -> string
  def cloudAgentBaseURLFor : string -> string -> string

  // Client properties
  def clientVars : null -> map(data)
  def client_height : null -> number
  def client_heightWithDefault : number -> number
  def client_width : null -> number
  def client_widthWithDefault : number -> number
  def client_locale : null -> string
  def client_localeWithDefault : string -> string
  def client_timezone : null -> string
  def client_timezoneWithDefault : string -> string
  def client_platform : null -> string
module end
```

The `env` module gives you easy access to a couple of environment variables, and allows construction of URLs.

## Variables
```
  def platform_version : version_t
  def hostEnvironment : hostEnvironment_t
  def org : string
  def workspace : string
  def user : string
  def userIsVerified : bool
  def userPseudonym : string
  def app : string
  def isBuilder : bool
  def token : null -> data
  def get : string -> data
  def getWithDefault : data -> string -> data
  def defined : string -> bool
  def keys : null -> array(string)
  def initial : map(data)
  def current : null -> map(data)
```

`platform_version` provides version information about where the Mix code being executed _is running_. Note that the runtime platform may not be the same as the _compilation_ platform.

`hostEnvironment` describes the current runtime, e.g., `builderEnvironment`, `widgetEnvironment`, etc.

`get(name)` returns the value of the variable `name` and fails if this variable does not exist.

`getWithDefault(dfl, name)` returns the value of the variable `name` and returns `dfl` if this variable does not exist.

`getNumber(name)` and `getNumberWithDefault(dfl, name)` are similar but return a `number` and fail if the value is not a number.

`defined(name)` returns whether the variable `name` exists.

`keys()` returns the names of all environment variables as array.

`initial` is the full environment from the time of the session start.

`current()` is the full environment as it is now.

## URLs
```
  def backendBaseURL : string
  def localBackendBaseURL : string
  def frontendBaseURL : string
  def agentBaseURL : string
  def localAgentBaseURL : string

  def runtimeURL : string -> string -> string -> data -> string
  def previewURL : string -> string -> string -> data -> string
  def builderURL : string -> string -> string -> string
  def agentURL : string -> string -> string -> string
  def persistentAgentURL : string -> string -> string -> string
  def authRedirectURL : string -> string -> string -> string
  def cloudAgentBaseURLFor : string -> string -> string

```

The `backendBaseURL` is the URL prefix for all backend URLs, eg, `https://remix-dev.remixlabs.com/a`. The `frontendBaseURL` is the base for builder and runtime URLs, eg, `https://remix-dev.remixlabs.com`.  The URL-generating functions take both base URLs as their first two arguments: to generate URLs for the current environment, call them like `env.builderURL(env.backendBaseURL, env.frontendLocalURL, "myapp", "")`. `agentBaseURL` is the base for agent URLs. This is different for amp backends and the [[cloud agent server|https://github.com/remixlabs/docs-internal/wiki/mixer]], but in each case, agent URLs look like `agentBaseURL + "/{app}/agents/{agent}"`.

There is also `localBackendBaseURL` which gives you the HTTP URL of the backend in terms of `localhost`. Note that it is usually not possible to access this port (except in a development environment). There is also a corresponding `localAgentBaseURL`.

`runtimeURL(backendBase, frontendBase, app, screen, params)` constructs the URL for running the given `app` and show the `screen` with `params`. There are a couple of special behaviors:
 - if the backend base URL is non-empty and not the current one, a `base` parameter is added to the URL
 - if `params` is non-empty, its key/value pairs are appended as query params (with escaping)
 - if the function is called in builder context, the preview URL is returned instead of the runtime URL

Example:
```
env.runtimeURL(env.backendBaseURL, env.frontendBaseURL, "otherApp", "main", {})
```

`previewURL(b, f, app, screen, params)` always constructs the preview URL for the given parameters.

`builderURL(b, f, app, suffix)` constructs the URL for the entry page to the builder for the given `app`. The `suffix` is an extra path that is inserted into the URL (can be the empty string).

`agentURL(b, app, agent)` constructs the agent URL for the given agent; `persistentAgentURL` does likewise but attaches `?persistent=true` to the URL to get the persistent version. Both append the URL path with `.json` to specify JSON output; to get other output either strip that off or construct the agent URL yourself (`env.backendBaseURL + "/" + app + "/agents/" + agent + ".txt"` for text output, eg).

`cloudAgentBaseURLFor(env, ws)` constructs the cloud agent base URL for a given environment and workspace; e.g., `cloudAgentBaseURLFor("agt-dev", "remix")` returns `"https://agt-dev.remixlabs.com/run-agent/remix"`.

To trigger an auth flow for an auth plugin `myplugin`, where the user is redirected back to some URL `redirect`, you can simply have them open the link `env.authRedirectURL(env.backendBaseURL, "myplugin", redirect)`. A typical redirect might be the current screen with different parameters: `let rd = env.runtimeURL(env.backendBaseURL, env.frontendBaseURL, env.app, "myscreen", params); env.authRedirectURL(env.backendBaseURL, "myplugin", rd)`.

## Providing env variables

Most of the variables in this module expose settings provided by the runtime via the `get_env()` FFI. Eg, the variable `env.baseURL` is defined as `get_env().baseURL |> withDefault("__empty__")`. The basic translations are as follows:

```
  private def e = $initial_env // set to the result of invoking `get_env()` at initialization time

  def org = e.org |> withDefault("local")
  def workspace = e.workspace |> withDefault("local")
  def user = e.user
  def app = e.app |> withDefault("__empty__")
  def baseURL = e.baseURL |> withDefault("__empty__")
  def backendBaseURL = e.client_backendBaseURL |> withDefault(e.baseURL)
  def localBackendBaseURL = e.localBackendBaseURL |> withDefault("__empty__")
  def frontendBaseURL = e.client_frontendBaseURL |> withDefault("__empty__")
  def agentBaseURL = if (hostEnvironment == agentServerEnvironment) (backendBaseURL + "/run-agent/" + workspace) else backendBaseURL
  def localAgentBaseURL if (hostEnvironment == agentServerEnvironment) (localBackendBaseURL + "/run-agent/" + workspace) else localBackendBaseURL
```

Note that `baseURL` is usually provided by the runtime environment itself, but the `client_*` variables depend on a particular connected client (a browser session, say). So `baseURL` should be the "standard" public base URL for the backend server, but `client_backendBaseURL` is the address this particular client is using, which may involve proxying, etc.

**Note that `get_env` in user code is now deprecated. Use `env.get` instead!**

## Client properties
```
  def clientVars : null -> map(data)
  def client_height : null -> number
  def client_heightWithDefault : number -> number
  def client_width : null -> number
  def client_widthWithDefault : number -> number
  def client_locale : null -> string
  def client_localeWithDefault : string -> string
  def client_timezone : null -> string
  def client_timezoneWithDefault : string -> string
  def client_platform : null -> string
```

`clientVars()` returns a map with all env vars starting with `client_`, with that prefix stripped: `{height: 400, width: 800, ... }`.