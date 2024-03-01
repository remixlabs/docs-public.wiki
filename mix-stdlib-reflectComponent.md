# Standard library - `reflectComponent`

Since PR 1201.

```
module reflectComponent
  def instantiateComponent : string -> map(link(data)) -> module type slateComponent
module end
```

Runs a registered component:
```
private cell p1 = 42
private cell c = reflectComponent.instantiateComponent("M", { p1: link(p1) }:map)
alias c_output = c.output
alias c_view = c.view
```

The component - which is referenced by a string name - must be registered, i.e. in the list returned by `reflect.components`. This is true for components implemented by modules and for components implemented by meshes registered with `slateDyn.registerComponent`.

The function gives you these outputs:
 - `output`: these are the output parameters (actually type `map(data)`)
 - `view`: this is the value of the screen card

## Performance warning

This function bases on slate components which run much slower than normal components! They are not intended to be used in lists.