# Standard library - `passThrough`

```
module passThrough(input:data)  // since PR 865
  cell output = input
module end
```

This module turned out to be helpful in cases where you have computed a value but actually need to put this value into a cell. In other words, you can create an anonymous cell. For example:

```
import passThrough
import myOwnModule

cell q = ...
cell r = ...
alias p =
  if (condition) link(myOwnModule(q).output) else link(passThrough(r).output) 
```

Here, depending on a condition the spreadsheet is either extended by the cells in `myOwnModule`, or the already known value `r` is passed through.