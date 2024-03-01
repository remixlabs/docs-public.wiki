# Stdlib - circuitarray

## Basic example

Let `M` be a module like the following, producing the main output as cell `view`:

```
module M(i:data, x:data) ... cell view = ... module end
```

Now we want to instantiate `M` several times - and `i` is the index (0,1,2,...) and `x` the row input for which we'd like to do the instantiation. This is done with:

```
import circuitarray
import M

private cell rows = [ 1, 2, 3 ]
private cell ca = circuitarray.make((i,x) -> M(i,x), rows)
alias M_views = circuitarray.extract(ca, m -> m.view)
```

## `circuitarray.makeCached`

(Since PR #321.)

This is an alternate way of creating the circuitarray. To be used like:

```
import circuitarray
import M

private cell rows = [ 1, 2, 3 ]
private cell ca = circuitarray.makeCached(link(ca), (i,x) -> M(i,x), rows)
alias M_views = circuitarray.extract(ca, m -> m.view)
```

The difference is that the circuitarray is only created again when the contents of the rows change (and not always when new rows are computed). The visible behavior is identical to `make`.

Note that
 - the first param of `makeCached` is the link to the defining cell
 - the last param of `makeCached` must be a cell name, and cannot be an arbitrary expression

## `circuitarray.makeOnce`

(Since PR #282.)

This is an alternate way of creating the circuitarray. To be used like:

```
import circuitarray
import M

private cell rows = [ 1, 2, 3 ]
private cell ca = circuitarray.makeOnce(link(ca), (i,x) -> M(i,x), rows)
alias M_views = circuitarray.extract(ca, m -> m.view)
```

The difference is that the circuitarray is only created once, i.e. when the rows change, the array is not updated.

## `circuitarray.makeWithKeyedRowCache`

(Since PR #632.)

This version of circuitarray features an internal cache for the component modules. The cache is keyed by a string ID. The user of `makeWithKeyedRowCache` needs to pass in a projection function that returns the string ID of each input element. If the component module for this element already exists in the cache, it is reused. Normally, no spreadsheet propagation is triggered inside the component module, and the already computed result values are directly available.

Because it is possible that a component module appears at a different index in the array, users need to be prepared for this, and do not add features to the module that depend on the position.

By default, the cache only stores modules for one propagation cycle. There is a way to enlarge this duration (`setMaxAge`, see below).

Example:

```
import circuitarray
import M

private cell rows =
  [ { _rmx_id: "ab12", _rmx_content_hash: "1234abcd", value: 1 },
    { _rmx_id: "cd45", _rmx_content_hash: "abcd1234", value: 2 }
  ]
private cell ca =
  circuitarray.makeWithKeyedRowCache(link(ca),
                                     (idx,key,vc,x) -> M(key,vc,x),
                                     (idx,x) -> x._rmx_content_hash,
                                     rows)
alias M_views = circuitarray.extract(ca, m -> m.view)
```

Here:
 - `link(ca)` is a reference to the `ca` cell that is being defined, and this permits the function to access previous versions of the circuitarray (for caching)
 - `(idx,key,vc,x) -> M(key,vc,x)` is the function that creates the component module. The parameters:
    * `idx` is the numeric index of the row at creation time of the module. It is ok to use this index for accessing more values from the spreadsheet containing the circuitarray. It is normally a mistake to pass this index down to `M` because the position of the component can change later, and there is no notification.
    * `key` is the string key of the row. The key is assumed not to change when the position of an element is changed.
    * `vc` is the link to a `var cell` containing the numeric index. Initially, this var cell contains the value `idx`, but unlike `idx` it is updated when the element is repositioned. By aliasing this link inside `M` the spreadsheet can be updated to the new position. Note, however, that this contradicts the purpose of the cache to some degree, which is to avoid reculculations whenever possible.
    * `x` is the input row element (i.e. `rows[idx]`)
 - `(idx,x) -> x._rmx_content_hash` is the function that projects the key of the row, i.e. `key = x._rmx_content_hash`.
    * This needs to be a string
    * The key identifies the row in the cache
    * If this function returns `undefined` or `""`, the row counts as non-cacheable, and the component module is created again every time the circuitarray is updated. This is not ideal, but there could be situations where it is too difficult to compute a key, or where the component is connected to some live content
 - `rows` is the array with input rows

You can increate the caching time by calling
```
def _ = circuitarray.setMaxAge(n)
```
in the calling spreadsheet, and set the maximum number of propagation cycles to `n`. Note that (at the moment) this setting is global and affects all circuitarrays.