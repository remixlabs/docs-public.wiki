# Standard library - `editorNode`

```
module editorNode
type t
// an editor node after it is loaded and parsed

type query
// a query that will load certain nodes

type binding =
  { cellName : string,
    bdName : string,
    displayName : string,
    direction : editorTypes.direction,
    realDirection : editorTypes.direction,
    order : number,
    active : bool,
    isPayload : bool,
    vty : editorTypes.visualType,
    defaultValue : data,
    duplicate : bool
  }

type connection =
  { outCellName : string,
    outBdName : string,
    inCellName : string,
    inBdName : string
  }

def byParentRef : string -> query
def filterByType : string -> query -> query
def filterByInParams : query -> query
def filterByOutParams : query -> query
def filterByCellName : string -> query -> query
def filterByInCellName : connection -> query -> query
def filterByOutCellName : connection -> query -> query
def filterByDisplayName : string -> query -> query

def toStream : query -> stream(t)
def toArray : query -> array(t)
def first : query -> t

def getType : t -> string
def getCellName : t -> string
def getDisplayName : t -> string

def children : t -> query
def siblings : t -> query

def bindings : t -> array(binding)
def outConnections : t -> array(connection)
def followOutConnection : t -> connection -> [t, binding]
def inConnections : t -> array(connection)
def followInConnection : t -> connection -> [t, binding]


module end
```