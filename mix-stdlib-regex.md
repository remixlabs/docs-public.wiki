# Standard library - `regex`

```
module regex
// module was added in PR#833

type pattern = <"regexp">

// construct a pattern
def compile : string -> result(string, pattern)
def mustCompile : string -> pattern // runtime error if regex is bad

// quote the meta characters in a pattern string (since PR1126)
def quote : string -> string

// Find matches: API follows https://golang.org/pkg/regexp
def find : pattern -> string -> string
def findIndex : pattern -> string -> array(number)
def findSubmatch : pattern -> string -> array(string)
def findSubmatchIndex : pattern -> string -> array(number)
def findAll : number -> pattern -> string -> array(string)
def findAllIndex : number -> pattern -> string -> array(array(number))
def findAllSubmatch : number -> pattern -> string -> array(array(string))
def findAllSubmatchIndex : number -> pattern -> string -> array(array(number))

// Just test for a match
def match : pattern -> string -> bool

// Replace
def replaceAll : pattern -> string -> string -> string // pattern replaceStr str

// Splitting (since PR1247)
case delim(string)
case text(string)
type splitResult = delim | text

def fullSplit : number -> pattern -> string -> array(splitResult)
def boundedSplit : number -> pattern -> string -> array(string)
def split : pattern -> string -> array(string)

// Simple templates (since PR1542)
def template : string -> array(splitResult)
def instantiate : map(string) -> array(splitResult) -> string

// Lexical analyzers (since PR1817)
type lexer(A) = [pattern, string -> A]
def lex : array(lexer(A)) -> string -> stream(result(string, A)) 

module end
```

## Construct a pattern
```
def compile : string -> result(string, pattern)
def mustCompile : string -> pattern // runtime error if regex is bad
```
Patterns must be compiled before they can be used. `compile` does just that. `mustCompile` is a convenience function that returns only good patterns - for bad ones, it throws a runtime error.

See below for the pattern syntax.

Since PR1817 you can also use the notation
```
~regex "<constantPattern>"
```
which compiles the pattern the first time it is executed, and caches the result. Note that `~regex` can only be followed by a constant (no computation allowed here).

For regular expressions, it is often a good idea to use multiline string literals which are delimited by three quotation marks (`"""something"""`). Inside, backslashes are not treated specially by the Mix lexer, and e.g. `\(abc\)` would be written as `"""\(abc\)"""` (but as `"\\\(abc\\\)"` with normal strings).

## Quote meta characters
```
def quote : string -> string    // since PR1126
```
In patterns, some characters have special meaning and do not match the input literally. If you just want to do the latter, however, you can use the quotation mechanism to force literal matching.

For example, `quote("boys + girls")` would return `"boys \+ girls"` to remove the special meaning of `+` by preceding it with a backslash.

## Find matches
```
// Find matches
def find : pattern -> string -> string
def findIndex : pattern -> string -> array(number)
def findSubmatch : pattern -> string -> array(string)
def findSubmatchIndex : pattern -> string -> array(number)
def findAll : number -> pattern -> string -> array(string)
def findAllIndex : number -> pattern -> string -> array(array(number))
def findAllSubmatch : number -> pattern -> string -> array(array(string))
def findAllSubmatchIndex : number -> pattern -> string -> array(array(number))
```
These functions walk over the input string to find portions of the string that match the pattern.

Pro tip: if just want to match the pattern against the beginning of the string and if you are not interested in results beyond that, put a caret at the beginning of the pattern. E.g. the pattern `"^hot"` would match against `"hot stuff"` but not `"more hot stuff"` because there is something before the match in the latter case. - There is also `$` which can be put at the end of the pattern to force that the pattern matches with the end of the string.

All the following functions return longest, left-most matches.

 - `find(pat, s)`: returns the part of `s` that matches `pat, or the empty string if nothing matches
 - `findIndex(pat, s)`: returns `[start, end]` where `start` and `end` denote the matching substring, or `[-1, -1]` if nothing matches
 - `findSubmatch(pat, s)`: returns an array of strings `m`, where the first string `m[0]` is the part of `s` that matches `pat` fully, and the further strings `m[k]` are the parts of `s` that match the k-th parenthesized group of the pattern. If `pat` isn't matched at all, the array `m` only consists of empty strings.
 - `findSubmatchIndex(pat, s)`: returns the array `m` as `[start, end, start_1, end_1, ..., start_N, end_N]`. Here, the first two indices mark the extent of the full match of the pattern. The further pairs of indices exist for each parenthesized group in the pattern, and denote the extent of the match of the group. If `pat` isn't matched at all, `m` only includes pairs of indices -1, -1. If an optional parenthesized group doesn't match anything in `s`, the respective pair of indices is returned as -1, -1.

If you are not only interested in the left-most match but into all matches, you can use the variants with `All` in the function names. Note that in this case the functions return the empty array if the pattern doesn't match at all (instead of using empty strings). The "all" functions also take a number `num` with the maximum number of matches to return (or -1 to not limit the number).

 - `findAll(num, pat, s)`
 - `findAllIndex(num, pat, s)`
 - `findAllSubmatch(num, pat, s)`
 - `findAllSubmatchIndex(num, pat, s)`

## Examples

```
> import regex
> def p = regex.mustCompile("f(o(o))t")
| .:1:1 (to 1:38): p : regex.pattern
> regex.match(p, "football")
| .:1:1 (to 1:28): $value : bool
$value = true
> regex.match(p, "ball")
| .:1:1 (to 1:24): $value : bool
$value = false
> regex.find(p, "football")
| .:1:1 (to 1:26): $value : string
$value = "foot"
> regex.find(p, "baseball")
| .:1:1 (to 1:26): $value : string
$value = ""
> regex.findSubmatch(p, "football")
| .:1:1 (to 1:34): $value : data
$value = [ "foot", "oo", "o" ]
> regex.findIndex(p, "football")
| .:1:1 (to 1:31): $value : data
$value = [ 0, 4 ]
> regex.findSubmatchIndex(p, "football")
| .:1:1 (to 1:39): $value : data
$value = [ 0, 4, 1, 3, 2, 3 ]
> regex.findAll(-1, p, "football foot")
| .:1:1 (to 1:38): $value : data
$value = [ "foot", "foot" ]
> regex.findAll(1, p, "football foot")
| .:1:1 (to 1:37): $value : data
$value = [ "foot" ]
> regex.findAll(2, p, "football foot")
| .:1:1 (to 1:37): $value : data
$value = [ "foot", "foot" ]
```
## Just test for a match
```
def match : pattern -> string -> bool
```

Whether a portion of the string matches the pattern.

## Replace
```
def replaceAll : pattern -> string -> string -> string // pattern replaceStr str
```

`replaceAll(pat, repl, s)` replaces all portions of `s` that match `pat` with the replacement string `repl`.

In `repl` you can use the notation `$n` (dollar sign followed by an integer) to refer to the match of the n-th parenthesized group of the pattern (or `$0` to refer to the full match). `${n}` is also possible. Use `$$` to put a literal dollar sign into the replacement.

## Splitting
```
// since PR 1247
case delim(string)
case text(string)
type splitResult = delim | text

def fullSplit : number -> pattern -> string -> array(splitResult)
def boundedSplit : number -> pattern -> string -> array(string)
def split : pattern -> string -> array(string)
```

The function `split(pat,s)` splits `s` by pattern `pat` and returns the pieces between and around the pattern occurrences (the delimiters).

Examples:
```
regex.split(regex.mustCompile(","), "a,b,c")
  // returns ["a","b","c"]
regex.split(regex.mustCompile(","), "a,b,")
  // returns ["a","b",""]
regex.split(regex.mustCompile(","), "a")
  // returns ["a"]
regex.split(regex.mustCompile(","), "")
  // returns []
```

The function `boundedSplit(n,pat,s)` restricts the number of returned fields to at most `n`. If there are additional occurrences of the pattern, these are added to the last field. Passing -1 requests again an unbounded number of fields.

The function `fullSplit(n,pat,s)` does not only return the pieces of the string between and around the delimiters, but also the pattern occurrences themselves:
 - `text(t)` means that `t` occurs between delimiters, or before the first delimiter, or after the last delimiter
 - `delim(d)` means that `d` is a delimiter

For example:
```
regex.fullSplit(-1,regex.mustCompile(","), "a,b,")
  // returns [regex.text("a"),regex.delim(","),regex.text("b"),regex.delim(","),regex.text("")]
```

## Simple templates
```
def template : string -> array(splitResult)                     // since PR1542
def instantiate : map(string) -> array(splitResult) -> string   // since PR1542
```

A template is a string that includes placeholders. A placeholder is indicated with the notation `<< NAME >>` where `NAME` is an alphanumeric identifier enclosed in double angle brackets. For example, "My name is << name >> and I live in << city >>" would include two placeholders, `name` and `city`.

Before values can be put into the placeholders, the template must be preprocessed by calling the `template` function. Then, `instantiate` can be used to fill in values. For instance:
```
let t = regex.template("My name is << name >> and I live in << city >>");
let i1 = regex.instantiate({name: "Gerd", city: "Darmstadt"}, t);
let i2 = regex.instantiate({name: "Vijay", city: "Palo Alto"}, t)
```

If a placeholder is not bound (i.e. the entry is missing in the map of values), it will be replaced by the empty string.

## Lexical analyzers (since PR1817)
```
type lexer(A) = [pattern, string -> A]
def lex : array(lexer(A)) -> string -> stream(result(string, A)) 
```

A lexical analyzer walks over the input string, and tries to match patterns against the string. The matches are adjacent, and from each match the analyzer generates a *token* (the value typed as `A` in the above function signature).

For technical reasons, the patterns should be left-anchored, i.e. have a caret sign at the beginning (e.g. use `^[0-9]+` to match an integer number and not just `[0-9]+`). If you miss to put the anchor in place, the analyzer still works but is much slower.

The call `lex([[pat1, f1], [pat2, f2], ..., [patN,fN]], s)` tries to match the patterns pat1,...,patN in turn against the remaining part of `s`. If one of the pattern patK matches, the associated function fK is called with the matched portion of `s` to get the next token. Then, `ok(token)` is added to the resulting stream.

If none of the patterns match, `error(msg)` is added to the resulting stream (with a generated error message).

If you use the lexical analyzer in the builder, you probably need to add type hints. For example:
```
case tokNum(number)
case tokSpace
type token = tokNum | tokSpace

def scan(s) =
  regex.lex( [ [~regex "^[0-9]+", (p -> number.parse(p) |> tokNum) ]:regex.lexer(token),
               [~regex "^[[:blank:]]+", (p -> tokSpace) ]:regex.lexer(token)
             ]:array,
             s)
  |> stream.map(result.get)
```

## Regexp syntax

The syntax bases on Extended Regular Expressions (EREs). This engine only support longest matches.

Single characters:
```
.              any character (if multi-line mode is active, newline characters are not matched)
[xyz]          character class
[^xyz]         negated character class
[[:alpha:]]    ASCII character class
```

Backslash sequences (only outside character classes):
```
\^             means the character ^
\.             means the character .
\[             means the character [
\$             means the character $
\(             means the character (
\)             means the character )
\|             means the character |
\*             means the character *
\+             means the character +
\?             means the character ?
\{             means the character {
\\             means the character \
```
Keep in mind the the Mix language also interprets backslashes, and because of this you need to *double* the number of backslashes in normal strings that are enclosed in a pair of quotation marks. The Mix language also interprets a couple of backslash sequences, in particular \f \t \n \b \r \/ \uXXXX \\ (i.e. what is understood in JSON strings). You can also turn off the interpretation by Mix when you enclose the regexp in a pair of triple quotation marks (e.g, `"""\(\)"""`).

Composites:
```
xy             x followed by y
x|y            x or y (prefer x)
```

Repetitions:
```
x*             zero or more x, prefer more (longest match)
x+             one or more x, prefer more (longest match)
x?             zero or one x, prefer one (longest match)
x{n,m}         n or n+1 or ... or m x, prefer more (longest match)
x{n,}          n or more x, prefer more (longest match)
x{n}           exactly n x
```
The "ungreedy" repetitions like `x*?` (returning the shortest match) are not supported by the Wasm VM.

Grouping:
```
(re)           numbered capturing group (submatch)
```

Flags:
(The Wasm VM only supports these at the very beginning of the regexp. The Go VM interprets them for the current group.)
```
(?i)           case-insensitive mode
(?m)           multi-line mode: ^ and $ match begin/end line in addition to begin/end text.
               Also, (?m) prevents that . matches newline characters (\n)
```

Anchors:
```
^              at beginning of text or line (if flag m=true)
$              at end of text or line (if flag m=true)
```

Character class elements:
```
x              single character
A-Z            character range (inclusive)
[:foo:]        ASCII character class foo
```

Character classes:
```
[[:alnum:]]    alphanumeric (== [0-9A-Za-z])
[[:alpha:]]    alphabetic (== [A-Za-z])
[[:ascii:]]    ASCII (== [\x00-\x7F])
[[:blank:]]    blank (== [\t ])
[[:cntrl:]]    control (== [\x00-\x1F\x7F])
[[:digit:]]    digits (== [0-9])
[[:graph:]]    graphical (== [!-~] == [A-Za-z0-9!"#$%&'()*+,\-./:;<=>?@[\\\]^_`{|}~])
[[:lower:]]    lower case (== [a-z])
[[:print:]]    printable (== [ -~] == [ [:graph:]])
[[:punct:]]    punctuation (== [!-/:-@[-`{-~])
[[:space:]]    whitespace (== [\t\n\v\f\r ])
[[:upper:]]    upper case (== [A-Z])
[[:word:]]     word characters (== [0-9A-Za-z_])
[[:xdigit:]]   hex digit (== [0-9A-Fa-f])
```

## Replacements

In replacement strings:
 - `$0` references the whole match
 - `$<number>` (e.g. `$2`) references the n-th group
 - `${<number>}` also possible
 - `$$` is a `$` character
