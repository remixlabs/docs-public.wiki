# Libraries and executables

## What is a library?

A library consists of:
 - name
 - (numeric) version number, usually a timestamp like 20180308123401
 - (content) hash, uniquely identifying the library
 - a list of prerequisite libraries, identified by name+version+hash
 - a number of compiled Mix modules

A library lives in:
 - the database, as a single record inside the current project, or in
 - the database, as a single record outside the current project, or in
 - an independent file in qcc format (qcc = QCode container)

An executable has the same format; the two are distinguished by their distinct `_rmx_type` fields in DB records (`"library"` and `"executable"`), but also the `isexe` field in their headers. The format is defined in code [here](https://github.com/remixlabs/protoquery/blob/master/src/query/modules/QCode.ml) and [here](https://github.com/remixlabs/machine/blob/master/program.go#L35-L47). For both kinds of DB records, the actual bytecode is stored in a subrecord so that you can query just the metadata without pulling in the whole program. (The bytecode field is `dataRef`.) See [DB layout](#db-layout) below for details. By convention, the executable has name `"$executable"`, version `0`, and hash `"x"` when we need to use this scheme to refer to something that might be in either a library or the executable. (Note that this version and hash are illegal for libraries.)

When compiled, a library or executable depends on a (possibly empty) set of dependency libraries, which are fixed at a specific version. If you update a library, you should recompile all libraries and executables that use it. There is a special library, `"stdlib"`, which is available directly from the compiler, and is updated when the compiler build is updated. When compiling a library or executable, the current stdlib is saved to the database, so updating the server build does not break linking for existing executables, but once anything has been recompiled the whole app should be, to use a consistent version of the stdlib. It is possible to statically link some or all of the dependency libraries into the executable, or delay linking until load or run time.

## Create a library with `mixc`

```
$ mixc -app myapp -url http://localhost:8001 -mklib mylib -directory dir
```

What it does:
 - Scans the directory `dir` for `.mix` files
 - Compiles the modules in these files
 - Packages everything as a library, and adds it to the current project in the db
 - The name of the library is `mylib`
 - The version is set to a timestamp (but can be overridden)
 - The files are also copied into the project

Dependencies:
 - every library and every executable is dependent on the standard library
 - the standard library is part of the compiler (built into `mixc`)
 - `mixc` creates a record for the standard library in the db if it is not already present
 - a certain version of the compiler is tied to a certain version of the stdlib
   * if you upgrade the compiler, you need to rebuild all libraries
   * however, this does not apply to executables: `amp` can run executables built with old versions of the compiler/stdlib so far the ABI is still compatible
 - if you import/push a module that is not available as source code, the compiler searches for the module in a library
   * all libraries are searched that have been built with the same version of the compiler
   * doesn't matter whether the lib is in the project or not
   * the libraries are added to the list of prerequisites
   * if the module is available in several libraries, libraries with higher version number and the same name shadow libraries with lower version numbers
   * if there are still several libraries with the searched module, it is undefined which one is taken
 - dependencies are recursive but never circular

What does it mean when a library is in the current project?
 - member of project = db record of lib references the project record
 - the idea is that libraries are part of the project while you are still building them and have the source code
   * the source code is also in the project (useful for debugging and displaying errors)
   * can wipe out the project with `mixc -clean`
 - libraries coming from third parties are not part of the project, but you can still put these libs into the db
   * normally no source code
   * don't want to delete these libs when cleaning the project as there is no way to rebuild them
 - the stdlib is not part of the project

## List libraries

```
$ mixc -app myapp -url http://localhost:8001 -list-libs
```

 - Outputs a list of libraries (including module names) 
 - Includes only the latest versions of libs
 - Includes only those libs that match `mixc`

```
$ mixc -app myapp -url http://localhost:8001 -list-all-libs
```

 - Outputs all libs, including outdated and incompatible ones

## Create an executable using libraries

```
$ mixc -app myapp -url http://localhost:8001 -directory dir
```

 - works like before!
 - all compatible libraries in the db can simply be imported or pushed
 - only those libs are added to the executable where the compiler finds a reference in one source file
   * if you just want to add a screen, but there isn't a direct reference (e.g. because the screen name is dynamically composed), just put an `import` directive into a source file to enforce that the library is added, even if you do nothing else with the import
   * a `declare` is not sufficient

## Investigate the executable

```
$ mixc -app myapp -url http://localhost:8001 -ldd
```

 - simulates loading the executable
 - prints out which libraries are linked
 - like Linux `ldd`

## Libraries in the REPL

```
$ mix_client -app myapp -url http://localhost:8001
```

 - you can import/push any module from a compatible lib in the db
 - the lib is loaded on first use

## DB layout

A library record looks like (excluding the DB metadata fields):

```
{ "_rmx_type": "library",
  "name": "<name>",
  "lib_version": <version>,
  "lib_hash": "<hash>",
  "lib_stdlib": "<ID-of-the-stdlib>",
  "lib_header": "<JSON data needed for compiling against the library>",
  "lib_modules": [ "mod1", "mod2", ... ],
  "dataRef": {
    "_rmx_type": "blob",
    "data": <binary bytecode>,
  }
  "project": "{ref}<project-ID>"         // only if part of a project
}
```

 - a library is identified by name + version + hash
 - the hash is guaranteed to change when the content changes
 - the `lib_stdlib` field is a string with name + version + hash of the standard library
   * that way the compiler can quickly figure out which libs are compatible
 - the payload data is in the nested `dataRef.data` field but an extract of that is also put into `lib_header`. The header contains everything that is needed for compiling against a library, in particular which modules are included, and what is accessible of the modules
   * before compiling, the compiler loads the headers of all compatible libraries
   * the headers are much shorter than `data`

An executable looks like:

```
{ "_rmx_type": "executable",
  "name": "<name>",
  "exe_header": "<JSON data needed for compiling against the library>",
  "dataRef": {
    "_rmx_type": "blob",
    "data": <binary bytecode>,
  }
  "project": "{ref}<project-ID>"         // only if part of a project
}
```

## Track interface

The track API is documented [here](https://github.com/remixlabs/amp/blob/master/src/amp/track/README.md), with some older, partially complementary details [here](https://docs.google.com/document/d/1Q8DZsrVMceeDQ4hs2RNJP1FQoqlwDhz4kyhkwOVaDQc/), and updates for incremental compilation [here](https://docs.google.com/document/d/1MZ7Won2gJm12AHxkK0Sqz0yd8NEclVDpl1ldozF5t5A/edit).

How to create a library [*deprecated: see the incremental build doc*]: The simplest way is to use `msg_compile_store`, like:

```
{ "_rmx_type": "msg_compile_store",
  "_rmx_version": "0.0",
  "sources": { "main": ..., "sub": ... },
  "options": { "lib_create": true,
               "lib_name": "foo",
               "lib_version": 20180328121314
             }
}
```

Here, the sources are specified as before, e.g.

```
{ "main": { "data": "<mix code for module main>" },
  "sub": { "data": "<mix code for module sub>" }
}
```

You can omit `lib_version` (or set it to 0), and in this case the current timestamp is used as version number.

On success, the `_rmx_id` if the new library object can be found in the `executable` field of the response.

## FAQ

### I want to change a library. How to do?

 - rebuild the library
 - rebuild any users of the library, including the executable

Remember that a content hash is part of the lib identifier. When the lib is changed and rebuilt, the hash also changes, and needs to be updated in all users. By rebuilding the users, this is safely done.

### Can we be sure that the libraries are synced before the executable?

Yes. This is a consequence of that the users of a library are always built after the library.

### Can I access a library that was not linked into the executable?

No.

This is a separate use case that will be implemented later (either by a `libdl`-like loader, or by allowing several executables in the same db, and you are allowed to push a module from another executable).

### How do I copy a library from db X to db Y?

A PR is gladfully accepted!

It is sufficient to copy over the single lib record, and delete the `project` field.

### Are the modules of a library directly pushable from AMP?

Yes. By linking in a lib you also link the possibility of pushing any module of a lib (or any indirect prerequisite). We might want to restrict this in a later PR.

### Can there be several modules with the same name in a single lib?

No.

### What happens when a module is implemented by two libs, and both are linked?

Essentially, both modules will be present, and - depending on where the module is accessed - one of the modules shadows the other. There isn't any way of specifying preferences yet, in particular which module is taken for a push to the view stack.

### What about statically linked executables?

The file format still supports this and AMP can load and run that. However, there is currently no way in the compiler to generate such executables.

### Can I combine several libs into a bigger one (e.g. for distribution purposes)?

Not yet, but this is implementable.

### Is there any kind of module GC like in `ld`?

No. If one module of a library is linked, all modules are linked.

### How can I figure out which params a library module takes?

 - decode the string in `lib_header` as JSON
 - then look into the array `provides` which contains an array of records describing the modules: `{ modiname: "<modname>", modiparams: [ p1, p2, ... ], ...}`. For every param there is a record `{ mpname: "<paramname>", mptyp: "<mix type>", mpserializable: <flag> }`. The name is taken from the module definition. The Mix type is the type using Mix syntax. A parameter can be serializable (e.g. data) or not (e.g. a function).

### The stdlib currently has version 1. Will this number be ever increased?

Yes, but only for updates that are grossly incompatible (where we also consider the ABI as different). For smaller updates, only the content hash will change.

### Can I compile against an old version of the stdlib?

No, and it is unlikely that this can ever be made working. The compiler generates calls into the stdlib for normal language constructs, e.g. when you define a cell this is nothing but a call of a stdlib function. Usually, the stdlib needs to be changed when such a compile scheme changes.

If we want to supply customers with old compiler versions, but keep the rest of AMP up to date, the only way to do it is to build newer AMPs with older compilers (which should usually work). Or, we can separate the AMP and compiler processes completely, and allow it this way to freely combine any AMP with any compiler version. (The compiler communicates with the rest of AMP via a JSON-encoded text channel anyway, so it is simple to turn this channel into a true Unix pipe.)