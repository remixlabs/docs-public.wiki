# Modules

Modules are containers for definitions and spreadsheets. Normally, a module M is defined in a file `M.mix`, e.g.

```
// contents of M.mix
module M
def x = 42
var cell p = 0
cell q = p+1
```

In the REPL, it is also possible to define a module line by line. Because there is no end of file that indicates the end of the module, you can use "module end" to finish the module.

Now, the presence or definition of a module is not yet sufficient for using it. In addition, we need to import it into the current environment. There are various ways to do this:

 - in the REPL, you can import a module with `import M` into the REPL environment. Unless the module is already known, the REPL searches for a file `M.mix` and compiles it. In any case, the import is done.
 - this works also for modules: another module can also `import M`, i.e. modules can import modules (note that recursive imports of the same module are not allowed)
 - when the application starts up, a specially designated module such as `Main` is imported as the first module (and activated)
 - when a new screen is pushed, a new execution environment is started and the module backing the screen is imported (and activated)

After the `import` the definitions of the module can be referenced with dot notation, e.g. `M.x`. Example of a module `P` using `M`:

```
// contents of P.mix
module P
import M
def f = (n -> n + M.x)
```

The spreadsheet of a module is considered private. See below what you can nevertheless do with it.

## Parameterized modules

Modules can have any number of parameters:

```
// contents of T.mix
module T(p:data, q:data)
def sum = p+q
```

Note that you need to specify the type of the parameters. Not only `data` is allowed, but also any function or stream. (But, for modules backing application screens the VM may impose type limitations.)

The parameters are often instantiated at import time:

```
import T(4,5)
def result = T.sum    // = 9
```

It is also possible to instantiate later, like in:

```
import T
def result = T(4,5).sum    // = 9
```

If `import` doesn't specify all parameters, the module name `T` is bound to a function that takes the remaining parameters and finally returns the module.

## First-class modules

Modules are values (since PR#85), and you can pass them around. Note, however, that typing is fairly restrictive: 
 - A value for module `M` is only compatible with itself. If, for example, `N` defines the same functions as `M` the modules are nevertheless regarded as incompatible.
 - In order to reference the type of a module M, you can use the notation `(module type M)` (the parentheses are needed)
 - To some extent, record types can be promoted to module types, e.g. when a lambda like `(m -> m.element)` is used in a context where `m` is a module, the field access of `element` is changed to a module member access. This construction is very restricted though, in particular it doesn't survive `let`. (Since PR1331.)

A useful application is to instantiate the same module in different ways. Assume `T` is the same module from the last section:

```
let t1 = T(3,4);
let t2 = T(5,6);
(if (<condition>) t1 else t2).sum
```

You can also factor out accesses to record fiels and module elements in the same way:
```
// works since PR1331
def addFields : A -> (A -> number) -> (A -> number) -> number
def addFields(x, f, g) = f(x) + g(x)

// and then later:
// use it with records:
... addFields( { p: 3, q: 4 }, x -> x.p, x -> x.q ) ...
// use it with modules:
import m  // assume m.p and m.q are numbers
... addFields(m, x -> x.p, x -> x.q)
```

## Using the spreadsheet of a module

In the following we demonstrate what is possible by showing the REPL commands. In the VM, there will be messages between UI and DB doing the same.

After importing a module, the cells of the module are not directly available. In particular,
 - accessing a cell with `m.name` returns a link to the cell, and not the contents
 - private cells are completely inaccessible from outside
 - cells that normally print values are quiet, but their values can be accessed with a special notation (`alias`)

For example:
```
> module M var cell p = 10 cell x = p+1 module end
M.p : number
M.x : number
> import M
// note that M.x is not printed!
M : module type M
> def z = M.x
z : link(number)     // only getting link
> cell zz = M.x
zz : link(number)    // only getting link
> alias zzz = M.x
zzz : number
> zzz
$value = 11
```

Although you cannot directly access the cells of the module from a `def` or `cell` of the importing environment, we make an exception for the REPL, so that you can do
```
> contents(M.x)
$value = 11
```
This is only meant as a helper for debugging. (Remember that `M.x` is a link, and the `contents` function follows links to get the contents of the connected cell.)

The `cellname = expr` notation is not directly available for spreadsheets in modules (only inside action closures). Instead we have an `#input` command (not relying on an expression parser/evaluator):

```
#input M.p 6
```

The new value needs to be a constant (but may be a structured JSON constant). The `#input` command typically causes that the value is propagated to out cells, and the new values are emitted.

## Loading modules in the REPL

Again, we show here only the REPL commands.

In order to start a new application `A` (with modular code in file `A.mix`), use:

```
#load A
```

In order to instantiate a new module `B` and push it as new view, use:

```
#push B
```

Both `#load` and `#push` accept parameters when the underlying modules do, e.g. if `C` has two numeric parameters, you could do

```
#push C 67 90.2
```

For returning to the previous screen:

```
#pop
```

- note that this now also activates the spreadsheet (unlike in the pre-module era).

## Push and pop modules from action closures

This works with some functions available from the `viewstack` module:
```
import viewstack
def a1 =
  action {
    viewstack.push(appView M);                // push M which doesn't take parameters, and wait until returning
    viewstack.push(appView C(67,90.2)!;       // push C with two parameters, and wait until returning
    let r = viewstack.push(appView D("hi"));  // push D with one parameter and capture result
    code = r                                  // assign some cell code with the result
  }
```

Note that `appView` is a keyword, and `appView M` is read as a request to instantiate `M` when the push happens (i.e. not immediately as an `import` would do it, but first at push time).

You can return to the previous view with:
```
def a2 =
  action {
     viewstack.pop({code: "ERROR", msg: "Something went wrong"})
  }
```

## The module instance ID

(Since PR 1425.)

Modules can be instantiated several times, e.g.
```
module M(s:string) ... module end
import M
def m1 = M("hi")
def m2 = M("hello")
```
In order to distinguish instances of the same module, the stdlib maintains an instance ID that is stored with the module and that can be accessed using `currentInstanceId()` (a number):
```
module M(s:string)  def _ = debug("s: " + currentInstanceId())   module end
import M
def m1 = M("hi")
def m2 = M("hello")
```
The function `currentInstanceId()` returns 0 when called from outside a module, and a number >= 1 when called from inside. The IDs are unique within a view.

## Declaring modules

(Since PR #162.)

In order to push a module the compiler needs to know which parameters it takes. For example, if you have a module `M1` that pushes `M2` you can declare the latter inside the former like:

```
module M1
  declare M2(param:data)
  def a3 = action { ...; viewstack.push(appView M2(arg)); ... }
module end
```

Declarations are generally optional, but there are situations when you need them. In particular, in the REPL there is no way for the compiler to look at modules that will be defined in the future (i.e. there is a strict linearization of the module definitions). You can nevertheless include pushes of such modules in your code if you declare them. For one, this way the linearization is simpler to figure out. Also, self-pushes are first possible with declarations.

Loading another screen without depending explicitly on its module:

```
import viewstack
declare dashboard(m_params:data, m_transition:data)
viewstack.load(appView dashboard({}, {"type": "load"}))
```

## Meta data

(Since PR#171.)

You can set static meta data for a module that can be retrieved at runtime with the `reflect` module. For example:

```
module Person(id:data) _meta_ { isView:true, toplevelMenu: true }
  cell view = ...
module end
```

Here, `_meta_` is a new keyword which is followed by a JSON constant. The meta data can be retrieved with `reflect.moduleMeta` and `reflect.moduleQuery` (see https://github.com/remixlabs/protoquery/wiki/stdlib-reflect#reflectmodulemeta).

## Singleton (static) modules

(Since PR#963.)

A singleton module has only one instance, which is in particular useful when the module serves as a container for state. Example:
```
static module Current
  
  var cell persons = []
  def getPersons() = persons
  def setPersons(appstate:appstate,p) { persons = p }
module end
```
(Instead of using the `static` keyword you can also put `_pragma_ {singleton:true}` at the beginning of the module body.)

When you `import` such a module, always the same module is imported. Note that this is not the default - normally each import automatically instantiates the module. Singletons cannot have parameters.

A function in a singleton module is allowed to read the contents of var cells directly (like `getPersons` in this example). For setting var cells, however, the `appstate` variable is needed (like in `setPersons`).

The lifetime of a singleton module is normally the current spreadsheet (i.e. view). You can extend the lifetime of var cells to the current session by running something like
```
initializer {
  cellSessionScope(appstate, persons)
}
```
in a singleton module.

## Modules with type variables

Since PR 1826.

It is possible to declare type variables in the module head, like
```
module M[A]
  def identity : A -> A
  def identity(x) = x
module end
```
The variable `A` (in `M[A]`) has no immediate effect - the functions inside the module are polymorphic as declared. However, it is now possible to substitute `A` by a concrete (monomorphic) type. For example, the import
```
import M[A=string]
```
replaces `A` by `string` in all def and cell signatures. The `identity` function is then limited to `string -> string` in this example.

You can also derive a new module ("module alias") by giving a substitution:
```
module P = M[A=string]
```
Now. `P.identity` has signature `string -> string` while `M.identity` is still fully polymorphic.