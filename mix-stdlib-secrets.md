# Standard library - `secrets`

(since PR #1218)

Module:
```
module secrets
  
  foreign def set : appstate -> string -> string -> result(string, string) = "$secrets_set"
  foreign def get : string -> result(string, string) = "$secrets_get"
  foreign def getToken : string -> result(string, token) = "$secrets_getToken"
  foreign def list : null -> result(string, array(string)) = "$secrets_list"
  foreign def delete : appstate -> string -> result(string, string) = "$secrets_delete"
  foreign def deleteToken : apostate -> string -> result(string, string) = "$secrets_deleteToken"

  foreign def tokenExtra : string -> token -> result(string, data) = "$secrets_tokenExtra"

module end
```

The `secrets` module provides high-level facilities for storing per-user secrets via platform encryption. Secrets are stored, along with a random envelope key, in the admin database. The secret value is encrypted with the envelope key, and the envelope key is encrypted by the platform with a per-user key that the platform itself manages.

## Third-party tokens

After going through a sign-in flow for a third-party service (see docs [here](https://github.com/remixlabs/amp/blob/master/docs/plugin_auth.md)), if the `store_token` setting is `true`, the resulting token is stored as a platform secret with the same name as the auth plugin. So if you go through an auth flow for plugin `sfdc`, you can later get your token via `secrets.getToken("sfdc")`. For auth flows (like Salesforce) that define "extra" info (in Salesforce's case, the `instance_url` to make API calls to), you can access these with `secrets.getToken("sfdc") |> result.map(secrets.tokenExtra("instance_url"))`.

If the plugin is configured to retrieve refresh tokens as well as access, we store both, and refresh the access token as needed, including possibly updating the refresh token itself in the secrets store. `string.ofToken(tok)` will always return an access token, and will raise a runtime error if it attempts a refresh and fails.

To trigger an auth flow for an auth plugin `myplugin`, where the user is redirected back to some URL `redirect`, you can simply have them open the link `env.authRedirectURL(env.backendBaseURL, "myplugin", redirect)`. A typical redirect might be the current screen with different parameters: `let rd = env.runtimeURL(env.backendBaseURL, env.frontendBaseURL, env.app, "myscreen", params); env.authRedirectURL(env.backendBaseURL, "myplugin", rd)`.