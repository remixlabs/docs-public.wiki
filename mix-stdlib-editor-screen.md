# Standard library - `editorScreen`

```
module editorScreen
  type t
  // type of an editor_screen record after it is loaded and parsed

def byRef : string -> option(t)
def byName : string -> option(t)
def screens : null -> array(t)
def getSymbols : null -> t
def getStyles : null -> t
def all : null -> array(t)

def getRef : t -> string
def getType : t -> _type
def getName : t -> string
def children : t -> editorNode.query

module end
```