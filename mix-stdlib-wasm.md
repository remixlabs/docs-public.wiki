# Standard library - `wasm`

The `wasm` module makes functions from a Wasm modules available in Mix.

NOTE: instead of using the functions of this module directly, it is
recommended to build a Wasm package using the `mixer wasm` subcommand of
the mixer command line interface
(<https://github.com/remixlabs/mix-rs/blob/main/mixer/>). Using Wasm packages
enables the integration into
the builder as function tiles and guarantees the correct typing of the functions.

Rust is currently the only fully supported language: to load a function using this module, it must be annotated by
`#[remix::bind]` (see crate
<https://github.com/remixlabs/mix-rs/blob/main/remix/>). E.g.

```
#[remix::bind]
fn test(n: f64, b: bool) -> String {
  ...
}
```

After compiling it to Wasm `m.wasm`, and uploading that as a Remix resource, the function can be loaded in Mix using the following lines:

```
import wasm
import result
import resource

def ffi = resource.get(null, "m.wasm") |> result.get |> wasm.load
def f = wasm.fun2(ffi, "f", type(number), type(bool), type(string)
```

---

## WASI

The `wasm` module also allows for calling Wasm modules over a WASI interface, i.e. stdin/stdout/stderr and arguments. For example:

```
import wasm
import resource
import result

def my_wasi = resource.get(null, "my_wasi.wasm") |> result.get |> wasm.wasiLoad

_value_
  wasm.wasiCall(my_wasi, "stdin\nlines", {HOO: "foo"}, ["re", "mix"])
```

Using the WASI interface makes it easy to integrate Wasm modules written in languages that are not supported by `mixer`.

## API

```
module wasm
  type ffi

  def load : binary.bytes -> ffi

  def fun1 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Res@datarange) -> (Arg1 -> Res)
  def fun2 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Arg2@datarange) -> (data -> Res@datarange) -> (Arg1 -> Arg2 -> Res)
  def fun3 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Arg2@datarange) -> (data -> Arg3@datarange) -> (data -> Res@datarange) -> (Arg1 -> Arg2 -> Arg3 -> Res)
  def fun4 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Arg2@datarange) -> (data -> Arg3@datarange) -> (data -> Arg4@datarange) -> (data -> Res@datarange) -> (Arg1 -> Arg2 -> Arg3 -> Arg4 -> Res)
  def fun5 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Arg2@datarange) -> (data -> Arg3@datarange) -> (data -> Arg4@datarange) -> (data -> Arg5@datarange) -> (data -> Res@datarange) -> (Arg1 -> Arg2 -> Arg3 -> Arg4 -> Arg5 -> Res)
  def fun6 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Arg2@datarange) -> (data -> Arg3@datarange) -> (data -> Arg4@datarange) -> (data -> Arg5@datarange) -> (data -> Arg6@datarange) -> (data -> Res@datarange) -> (Arg1 -> Arg2 -> Arg3 -> Arg4 -> Arg5 -> Arg6 -> Res)
  def fun7 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Arg2@datarange) -> (data -> Arg3@datarange) -> (data -> Arg4@datarange) -> (data -> Arg5@datarange) -> (data -> Arg6@datarange) -> (data -> Arg7@datarange) -> (data -> Res@datarange) -> (Arg1 -> Arg2 -> Arg3 -> Arg4 -> Arg5 -> Arg6 -> Arg7 -> Res)
  def fun8 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Arg2@datarange) -> (data -> Arg3@datarange) -> (data -> Arg4@datarange) -> (data -> Arg5@datarange) -> (data -> Arg6@datarange) -> (data -> Arg7@datarange) -> (data -> Arg8@datarange) -> (data -> Res@datarange) -> (Arg1 -> Arg2 -> Arg3 -> Arg4 -> Arg5 -> Arg6 -> Arg7 -> Arg8 -> Res)
  def fun9 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Arg2@datarange) -> (data -> Arg3@datarange) -> (data -> Arg4@datarange) -> (data -> Arg5@datarange) -> (data -> Arg6@datarange) -> (data -> Arg7@datarange) -> (data -> Arg8@datarange) -> (data -> Arg9@datarange) -> (data -> Res@datarange) -> (Arg1 -> Arg2 -> Arg3 -> Arg4 -> Arg5 -> Arg6 -> Arg7 -> Arg8 -> Arg9 -> Res)

  def shutdown : ffi -> null

  // Load a Wasm module for use with `wasm_call_wasi`
  foreign def wasiLoad : binary.bytes -> ffi_wasi = "$wasm_wasi_load"

  // `call_wasi(wasi, stdin, envKeys, args)` instantiates the Wasm module with
  // command line arguments `args`, standard input `stdin`, and environment
  // variables `envVars`, and runs the WASI entry `_start`. It returns a pair
  // comprised of the standard output and standard error.
  foreign def wasiCall : ffi_wasi -> string -> map(string) -> array(string) -> [string, string] = "$wasm_wasi_call"

module end
```

```
type ffi
```

The type `ffi` represents a Wasm FFI, i.e. a Wasm instance.

---

```
def load : binary.bytes -> ffi
```

`wasm.load(bytes)` loads and instantiates a Wasm instance.

---

```
def fun1 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Res@datarange) -> (Arg1 -> Res)
def fun2 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Arg2@datarange) -> (data -> Res@datarange) -> (Arg1 -> Arg2 -> Res)
def fun3 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Arg2@datarange) -> (data -> Arg3@datarange) -> (data -> Res@datarange) -> (Arg1 -> Arg2 -> Arg3 -> Res)
def fun4 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Arg2@datarange) -> (data -> Arg3@datarange) -> (data -> Arg4@datarange) -> (data -> Res@datarange) -> (Arg1 -> Arg2 -> Arg3 -> Arg4 -> Res)
def fun5 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Arg2@datarange) -> (data -> Arg3@datarange) -> (data -> Arg4@datarange) -> (data -> Arg5@datarange) -> (data -> Res@datarange) -> (Arg1 -> Arg2 -> Arg3 -> Arg4 -> Arg5 -> Res)
def fun6 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Arg2@datarange) -> (data -> Arg3@datarange) -> (data -> Arg4@datarange) -> (data -> Arg5@datarange) -> (data -> Arg6@datarange) -> (data -> Res@datarange) -> (Arg1 -> Arg2 -> Arg3 -> Arg4 -> Arg5 -> Arg6 -> Res)
def fun7 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Arg2@datarange) -> (data -> Arg3@datarange) -> (data -> Arg4@datarange) -> (data -> Arg5@datarange) -> (data -> Arg6@datarange) -> (data -> Arg7@datarange) -> (data -> Res@datarange) -> (Arg1 -> Arg2 -> Arg3 -> Arg4 -> Arg5 -> Arg6 -> Arg7 -> Res)
def fun8 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Arg2@datarange) -> (data -> Arg3@datarange) -> (data -> Arg4@datarange) -> (data -> Arg5@datarange) -> (data -> Arg6@datarange) -> (data -> Arg7@datarange) -> (data -> Arg8@datarange) -> (data -> Res@datarange) -> (Arg1 -> Arg2 -> Arg3 -> Arg4 -> Arg5 -> Arg6 -> Arg7 -> Arg8 -> Res)
def fun9 : ffi -> string -> (data -> Arg1@datarange) -> (data -> Arg2@datarange) -> (data -> Arg3@datarange) -> (data -> Arg4@datarange) -> (data -> Arg5@datarange) -> (data -> Arg6@datarange) -> (data -> Arg7@datarange) -> (data -> Arg8@datarange) -> (data -> Arg9@datarange) -> (data -> Res@datarange) -> (Arg1 -> Arg2 -> Arg3 -> Arg4 -> Arg5 -> Arg6 -> Arg7 -> Arg8 -> Arg9 -> Res)
```

The functions `funN(ffi, name, argType ..., resType)` retrieve a Wasm function
of arity `N` from a Wasm FFI by name and return it as a native Mix function. The
parameters `argType`, ..., `resType` are type assertions `type(T)` that define
the argument types and result type of the function. Under the hood, the type
assertions are also used to inject `data` arguments into the actual arguments of
type `T`, ... and to project the result type into a `data` value.

For example, `wasm.fun2(ffi, "f", type(number), type(bool), type(string)` evaluates to a function of type `number -> bool -> string`.

_Instead of loading a Wasm module for each call to a Wasm function, it is recommended to_
_load the Wasm module and the Wasm functions in a code module as a helper function._

---

```
def shutdown : ffi -> null
```

Shutdown a Wasm FFI, i.e., free the Wasm instance.