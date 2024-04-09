# Directives

## Lexing directives

### line, push, pop

We have:
 - `#line <line> "<filename>"`
 - `#push <line> "<filename>"` (since PR 547)
 - `#pop` (since PR 547)

The `#line` directive sets the line number and the file name of the next line to parse. For example, with
```
def x = 10
#line 100 "foo"
def y = 20
```
the compiler assumes that `x` is defined in line 1 of the current file, and `x` is defined in line 100 of file `foo`. Note that `#line` must be aligned to the leftmost column of the source code.

Setting the file name is optional (and since PR 547, you can also set only the file name and keep the line number).

The `#push` directive works like `#line` but its effect can be undone with `#pop`. For example:
```
def x = 10
#push 100 "foo"
def y = 20
#pop
def z = 30
```
Now, `y` is assumed to be defined on line 100 of "foo", and `z` is assumed to be defined on line 5 of the current file.

### source

(Since PR 557.)

You can redirect amp so that it fetches the source code from a remote URL, e.g.
```
module m
_source_ { url:"https://whereever" }
```

This file should not contain any other directive or definition, and there must not be any module parameters. The remote resource must return the source code for an HTTP GET with code 200. The file must be publicly accessible.

Such redirects cannot be nested.

Notes about getting files from github.com:
 - There is no good way to access files from private repositories. You can get a public link for a certain version of a file only (that probably also has a limited lifetime). Do this by clicking on the "raw" button in the web UI of Github. Note that this link becomes immediately invalid when a new version of the file is published.
 - The "raw" links work well for public repositories.
 - Another option is to use a public gist. Be sure to get the right "raw" link, which isn't referencing a particular version, but always the latest one.

## Parsing directives

### Double semicolon

The double semicolon `;;` can be used to force the end of the current phrase (i.e. `def` or `cell`). For example:
```
def x = 10 ;;
def y = 20 ;;
```
When the source code is known to be syntactically correct, there is no reason why you would ever want to do this. However, when the source code is composed from both correct and questionable sections, the double semicolon ensures that any errors will carry line numbers of the section where they really occur. For example:
```
// known good section:
def x = 10 ;;
// questionable section:
[0] ;;
// known good section:
def y = 20 ;;
```
Without `;;` the compiler would read the first good section as `def x = 10[0]` which is syntactically valid, but would then print a typing error that `10` is not an array. This error message also would point to the good section. The `;;` operator clearly separates the sections, and error messages point to the real problems.

## Typing and other compiler directives

### Pragmas

You can put a pragma between `def`s and `cell`s, with the syntax
```
_pragma_ { name: <value>, name: <value>, ... }
```
and where the values are any JSON. The new setting is effective until the end of the module, or until again changed.

### Pragmas for suppressing warnings

 - `_pragma_ { warningFilter:"<spec>" }` (since PR1424): this allows it to turn warnings off. The `<spec>` is a comma-separated list of warning names, optionally preceded with `+` (to enable) or `-` (to disable). For example, `"-deprecated"` would disable deprecation warnings, and `"+deprecated"` enables these again. Note that you cannot enable warnings that are globally disabled via command-line or compiler option. For a list of warnings see `mix_client -warn-print`.

### Typing pragmas

So far have:
 - `_pragma_ { autoTypeAssertion:false }`: disables that runtime type assertions are automatically added by the compiler to support downcasts (since PR 534)
 - `_pragma_ { autoMakeStream:false }`:  disables that values are automatically turned into singleton streams where needed (e.g. `1 ++ 2`) (since PR 534)
 - `_pragma_ { autoMakeLink:false }`: disables that cell names are automatically turned into links where needed (since PR 534)
 - `_pragma_ { strictContainerTyping:true }`: enables that container literals (tuples and maps) get the type of the underlying container type and not just `data`
 - `_pragma_ { strictTyping:true }`: is the sum of the foregoing pragmas, plus a few stricter typing rules

By default, the `auto*` pragmas are on, and the `strict*` pragmas are off.

### Spreadsheet pragmas

 - `_pragma_ { withCells: false }`: forbids that cells can be added to the current module, which makes the translation a bit more light-weight
 - `_pragma_ { withCells: true }`: enforces that the spreadsheet machinery is available in the current module (for use in the stdlib only)