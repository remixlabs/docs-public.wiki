# Standard library - `slateComponent`

Since PR 1201.

```
module slateComponent(mod_name:string, mesh:slateDef.mesh, params:map(link(data)))
  cell output : data
  cell view : data
module end
```

Runs the mesh as component.

When instantiating the module, three parameter must be given:
 - `mod_name`: this name is used for the module part of the created cells. Normally, this name is invisible - except in traces and profiling. It doesn't need to be unique.
 - `mesh`: the mesh to use. It should have a screen card to get the view and/or output params to get output
 - `params`: the parameters as a map of links

The module gives you these outputs:
 - `output`: these are the output parameters (actually type `map(data)`). If there is no output parameter node in the mesh, the empty map is returned. Note that the output does not include the view unless the output parameter node wires up such a parameter.
 - `view`: this is the value of the screen card

In code this could look e.g. as
```
import slateComponent

private cell x = ...
def y = ...
def params = { x: link(x), y: newConstCell(y) }:map(link(data))
private cell comp = slateComponent("sample", mesh, params)
alias comp_view = comp.view
alias comp_output = comp.output
```

We used here two different ways of passing the parameters:
 - `x`: the link of an already existing cell is used
 - `y`: with `newConstCell` an anonymous cell is created from an arbitrary expression

## Performance warning

Slate components run much slower than normal components! They are not intended to be used in lists.