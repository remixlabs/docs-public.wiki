# Action Closures

An action closure wraps an action and serializes it so that it can be included into a view as data, and later the runtime can invoke the action.

## Syntax

An action without parameter:
```
action { <statements> }
```
Here, `action` is a keyword.

An action with parameter `p` (there can only be one parameter at most):
```
action(p) { <statements> }
```

Here, the variable `p` is a parameter that can be filled in by the runtime. Because this will be details of the just triggered user event, we'll call it `event` in the following.

The statements can be assignments in particular, e.g.

```
action(p) { input = p } 
```
for storing `p` in a variable cell `input`.

## Example

```
> var cell c = null
c : data
> cell q = c
q = null
q : data
> def data = { type: "button", ontap: action(event) { c = ["buttonpress", event] } }
data : data
> data
{ "type": "button", "ontap": { "_rmx_type": "msg_view_invoke", "name": "$closure_6542_0", "env": "$cloenv_1" }}
```

As you can see, the action closure is translated to an object `{ "_rmx_type": "msg_view_invoke", "name": "$closure_6542_0", "env": "$cloenv_1" }`. This just means that the closure has been serialized as this object, and can be included into the view.

What does the object mean?

 - the `_rmx_type` can be used to recognize this action among other actions
 - the `name` identifies the closure code to run
 - the `env` identifies values to remember that are referenced by the closure

```
> #invoke $closure_6542_0 "$cloenv_1" 42
p = [ "buttonpress", 42 ]
```

The special REPL command `#invoke` executes the action. It has three parameters:

 - `$closure_6542_0`: the name of the closure (NB. don't put this in quotes!)
 - `"$cloenv_1"`: the environment
 - `42`: this is the actual parameter for the `event`

The assignment to `c` triggers the data flow, and finally we'll see that the output cell `p` is set.

## What can go inside an action closure?

There can basically be any statement:
 - assignments: `c = <expr>`
 - function calls, e.g. for manipulating the viewstack: `viewstack.pop()`
 - sequences are separated by `;`, e.g. `c1 = <expr1>; c2 = <expr2>`
 - `let` bindings, e.g. `let x = <expr1>; ...`
 - any other statements (`if`, `while`, `for` etc.) are also allowed

## Globals are not captured

Note that when you redefine something while an action closure is in flight, the new value is used when the closure is executed. In other words, the value of `def`ed globals are not packed into the closure environment. For example:

```
> def c = 10
> var cell x = null
> cell z= {"foo": action(e) { x = e + c }}
z = { "foo": { "_rmx_type": "msg_view_invoke", "name": "$closure_7642_1", "env": "$cloenv_2" }
> cell y = x
y = null
> #invoke $closure_7642_1 "$cloenv_2" 1
y = 11
> def c = 100
> #invoke $closure_7642_1 "$cloenv_2" 1
y = 101
```

We don't think that this is a problem. Redefinitions are meant as a cheap way of developing code, and should never happen in the production app.

## The chain of actions

When an action is executed, there is a chain of actions to execute next after the current one has finished:

 - `getNextActions()`: return the chain as an array of action objects
 - `setNextActions(appstate, newChain)`: replace the chain by the array of action objects `newChain`
 - `pushNextActions(appstate, addChain)`: extend the chain and append the actions objects in the array `addChain`

The action objects are not limited to those created by the `action { ... }` construction. Any object with an `_rmx_type` other than `msg_view_invoke` is considered as a **client action** and forwarded to the client for execution.

## The chain of idle actions

There is another chain, called the "idle actions". These actions are executed when all current requests have been processed, and they are even executed when the client has been disconnected in the meantime. **At the moment, idle actions are only imeplemented for non-persistent agents!**

 - `pushIdleActions(appstate, addChain)`: extend the chain and append the actions objects in the array `addChain`

## Action closures as entry points of agents

(Since PR#307.)

If the closure is defined inside a module, and a cell is set to the closure, like in
```
module M
  cell myAction = action(v) { ... }
module end
```
the closure gets a predictable name, and can be invoked from an agent. Here, the name is "M.myAction", and this can be used with the special environment "$agent_environment":

```
#push M
#invoke M.myAction "$agent_environment" <value-for-v>
```

Important:
 - the module is allowed to have parameters. When the closure is invoked, the parameters from the last push are used
 - the closure must be on the right-hand side of a cell, and there must not be anything around it (i.e. the value of the cell is the closure and nothing else)
    * e.g. forbidden: `cell myAction = {action34: action(v) { ... }}`
    * e.g. forbidden: `cell myAction = if (cond) action(v) { ... } else action(v) { ... }`
 - only closures in the last pushed module can be invoked
    * it is not possible to invoke closures in other toplevel modules
    * it is not possible to invoke closures that are imported into M from another module
