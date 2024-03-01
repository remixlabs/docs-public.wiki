# Special screen `_rmx_entry`

If the executable contains a module
```
module _rmx_entry(p:data, t:data)
...
module end
```
**all** external requests for screens are first directed to this screen. Note that requests for agents are not covered by this special redirection, and the agent is directly invoked. Also, requests submitted via the `viewstack` module are not covered by this.

`_rmx_entry` gets these parameters:
 - `p.reqName` is the name of the requested screen
 - `p.reqParams` is the array with the module parameters of the request - normally, the array has two parameters (parameter object, and transition object)
 - `t` is set to the empty object

The `_rmx_entry` module is expected to switch to the requested screen or to the best replacement.

The `_rmx_entry` module is ignored when an agent is invoked.

## Only external requests covered!

Note that only requests opening a new session will honour `_rmx_entry`. Internal pushes and switches inside the app will ignore `_rmx_entry`.

## Redirecting a request to `_rmx_entry` explicitly (since PR1404)

You can create a redirection request to `_rmx_entry` also programmatically. This is possible with the function `viewstack.entryRedirection`, e.g.
```
let req =
  viewstack.dynamicAppView(name, [p1, p2])
  |> viewstack.entryRedirection;
viewstack.push(req)
```
In this case, the original request to `name` is not executed directly, but a request for `_rmx_entry` is created that includes the original request as parameter.