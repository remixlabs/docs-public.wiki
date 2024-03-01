# Standard library - `memo`

Since PR 1020.

```
module memo
  private case handle(string)
  // a handle identifies an element in the memo container

  type t(A)
  // a memo container with elements of type A

  def create : null -> t(A)
  def add : t(A) -> A -> handle(string)
  def addBy : (handle(string) -> A) -> t(A) -> [handle(string), A]
  def remove : t(A) -> handle(string) -> null

  def get : t(A) -> handle(string) -> A
  def keys : t(A) -> array(handle(string))
  def values : t(A) -> array(A)
  def bindings : t(A) -> array([handle(string),A])      // since PR1102
module end
```

Memos are mutable containers that allow addition of new elements and deletion of elements, but no replacement of existing elements.

The elements are identified by a handle (a wrapped string), and the handle is guaranteed to be unique for every element. As there is no replacement of existing elements, a handle always refers to a specific version of the element.

The handles are constructed so that a later generated handle is greater than an earlier handle.