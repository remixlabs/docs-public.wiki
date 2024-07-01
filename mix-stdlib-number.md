# Standard library - `number`

```
module number
  // Arithmetic
  def add : number -> number -> number
  def sub : number -> number -> number
  def mul : number -> number -> number
  def div : number -> number -> number
  def rem : number -> number -> number
  def mod : number -> number -> number
  def neg : number -> number

  // Rounding
  def round : number -> number
  def trunc : number -> number
  def floor : number -> number
  def ceil : number -> number

  // Rounded arithmetic
  def divInt : number -> number -> number
  def remInt : number -> number -> number
  def modInt : number -> number -> number

  // utilities
  def abs : number -> number
  def min : number -> number -> number
  def max : number -> number -> number

  // math
  def acos : number -> number                // since PR#769
  def acosh : number -> number               // since PR#769
  def asin : number -> number                // since PR#769
  def asinh : number -> number               // since PR#769
  def atan : number -> number                // since PR#769
  def atanh : number -> number               // since PR#769
  def cos : number -> number                 // since PR#769
  def cosh : number -> number                // since PR#769
  def exp : number -> number                 // since PR#769
  def expm1 : number -> number               // since PR#769
  def log : number -> number                 // since PR#769
  def log10 : number -> number               // since PR#769
  def log1p : number -> number               // since PR#769
  def sin : number -> number                 // since PR#769
  def sinh : number -> number                // since PR#769
  def sqrt : number -> number                // since PR#769
  def tan : number -> number                 // since PR#769
  def tanh : number -> number                // since PR#769
  def copysign : number -> number -> number  // since PR#769
  def hypot : number -> number -> number     // since PR#769
  def pow : number -> number -> number       // since PR#769

  // conversions
  def toString : number -> string
  def format : data -> number -> string
  def formatHexInt : number -> number -> string           // since PR1817
  def parseInt : string -> number
  def parseIntResult : string -> result(string,number)    // since PR#769
  def parseHex : string -> number                         // since PR#769
  def parseHexResult : string -> result(string,number)    // since PR#769
  def parse : string -> number
  def parseResult : string -> result(string,number)       // since PR#769

  // bitsets
  def bitTest : number -> number -> bool
  def bitSet : number -> number -> number
  def bitClear : number -> number -> number
  def bitAnd : number -> number -> number
  def bitOr : number -> number -> number
  def bitXor : number -> number -> number

module end
```

## Basics

Numbers are IEEE-754 double-precision floating point numbers. (NB. In the future we might switch to decimal floats.)

## Arithmetic

```
  def add : number -> number -> number
  def sub : number -> number -> number
  def mul : number -> number -> number
  def div : number -> number -> number
  def rem : number -> number -> number
  def mod : number -> number -> number
  def neg : number -> number
```

`add`, `sub`, `mul`, `div`, and `rem` are functions calling the operators `+`, `-`, `*`, `/` and `%`.

`rem(x,y)` or `x % y` is the remainder of the division `x/y`. The remainder is not necessarily an integer value, e.g. `rem(12.3, 5.5) == 1.3` (because `2*5.5+1.3 == 12.3`). Use `remInt` if you need one (see below). Also, if `x` or `y` are negative, the definition of `rem` chooses to return a negative number if `x` is negative. For example, `rem(-12.3, 5.5) == -1.3` (because `-2*5.5-1.3 == -12.3`).

`mod(x,y)` follows another definition of the remainder that only deviates for negative `x` or `y`. Here, the sign of the result is negative if `y` is negative. For example, `mod(-12.3, 5.5) == 4.2` (because `-3*5.5+4.2 == -12.3`).

For a discussion of the various definitions of the remainder, also see https://en.wikipedia.org/wiki/Modulo_operation

`neg` is the negation.

## Rounding

```
  def round : number -> number
  def trunc : number -> number
  def floor : number -> number
  def ceil : number -> number
```

`round` rounds to the nearest integral number (e.g. `round(1.3) == 1`). If the input is exactly in the middle between two integers, it is rounded to the number farther away from zero (e.g. `round(1.5) == 2` and `round(-2.5) == -3`).

`trunc` rounds to the next integral number that is closer to zero (e.g. `trunc(1.7) == 1` and `trunc(-2.9) == -2`).

`floor` returns the largest integral number that is equal to or smaller than the argument.

`ceil` returns the smallest integral number that is equal to or larger than the argument.

## Rounded arithmetic

```
  def divInt : number -> number -> number
  def remInt : number -> number -> number
  def modInt : number -> number -> number
```

`divInt(x,y)` returns the division `x/y` rounded to the next integral number that is closer to zero. For example, `divInt(20,6) == 3`.

`remInt(x,y)` returns the remainder `rem(x,y)` rounded to the next integral number that is closer to zero. For example, `remInt(20,6) == 2`.

`modInt(x,y)` returns the remainder `mod(x,y)` rounded with `floor`.

## Utilities

```
  def abs : number -> number
  def min : number -> number -> number
  def max : number -> number -> number
```

`abs(x)` returns the absolute value of `x`, i.e. for non-negative x it returns `x` and for negative x it returns `-x`.

`min(x,y)` returns the smaller argument.

`max(x,y)` returns the larger argument.

## Math
```
  def acos : number -> number
  def acosh : number -> number
  def asin : number -> number
  def asinh : number -> number
  def atan : number -> number
  def atanh : number -> number
  def cos : number -> number
  def cosh : number -> number
  def exp : number -> number
  def expm1 : number -> number               // e^x - 1
  def log : number -> number                 // ln(x)
  def log10 : number -> number               // base-10 log(x)
  def log1p : number -> number               // ln(1+x)
  def sin : number -> number
  def sinh : number -> number
  def sqrt : number -> number
  def tan : number -> number
  def tanh : number -> number
  def copysign : number -> number -> number  // copysign(x, y) = sgn(y) * |x|
  def hypot : number -> number -> number     // hypot(x, y) = sqrt(x^2 + y^2)
  def pow : number -> number -> number       // pow(x, y) = x^y
```

The usual math functions, following the conventions of the Ocaml standard library.

## Conversions

```
  def toString : number -> string
  def format : data -> number -> string
  def formatHexInt : number -> number -> string           // since PR1817
  def parseInt : string -> number
  def parseIntResult : string -> result(string,number)
  def parseHex : string -> number
  def parseHexResult : string -> result(string,number)
  def parse : string -> number
  def parseResult : string -> result(string,number)
```

`toString(x)` returns a string representation of the number. This uses a JSON-compatible decimal number.

`format(options,x)` returns a representation of the number in a custom format - see below.

`formatHexInt(minlen,x)` returns a hex representation of the number `x`, limited to integers in the range -0xffffffff to 0xffffffff. The representation is left-padded with zeros so that the part after the optional sign has at least `minlen` digits. (Note that if `minlen` is zero, the function returns the empty string for `x == 0`.) There is no `0x` prefix in the returned string.

`parseInt(s)` parses the string `s` as decimal integer. There can be spaces before and after the number. If the number cannot be parsed, the function fails (NB. this changed in PR#769).

`parseHex(s)` parses the string as hexadecimal integer.

`parse(s)` parses the string `s` as decimal fractional number (same syntax as for JSON). There can be spaces before and after the number. If the number cannot be parsed, the function fails (NB. this changed in PR#769).

The variants `parseIntResult`, `parseHexResult` and `parseResult` report the success via a result case. On success, `ok(x)` is returned where `x` is the number. On error, `error(msg)` is returned with an error message. See the [result module](stdlib-result) for how to deal with results.

### `number.format`

Use it like `number.format(options, n)` to get a string for the number `n`. The `options` control how the number is written. `options` is an object which can be empty to select the default. Possible fields:
 - `locale`: selects the locale. This should come from the client at some day in the future if omitted, but currently does not. So far, the local `en-US` is selected if omitted. The only supported locale is `en-US` (this list will be extended). The locale so far just sets the defaults for `decimal`, `group`, `minusSign` and `plusSign`.
 - `format`: selects the format. If omitted, the default format is `"-#.###############"`. See below for a description of the supported patterns.
 - `decimal`: sets the string used for the decimal separator. The default is locale-dependent.
 - `group`: sets the string used for the group separator. The default is locale-dependent.
 - `plusSign`: sets the string used for positive signs. The default is locale-dependent.
 - `minusSign`: sets the string used for positive signs. The default is locale-dependent.

For example,
```
number.format( { format:"+-#,###.00", decimal:",", group:"." }, 123456.567)
```
would return the string `"+123.456,57"`.

The format string supports a subset of what the Unicode standard UTS-35 describes. The characters `+`, `-`, `0`, `#`, `.` and `,` have a special meaning. Any other character is just printed as-is.
 - `+` prints the string from the `plusSign` field if the number is non-negative
 - `-` prints the string from the `minusSign` field if the number is negative
 - `0` is a digit that cannot be omitted even if it is zero. For example, the format `000` means to write the number with exactly three digits (and e.g. 7 is written as `"007"`). `0` can only occur directly before or directly after the decimal point (e.g. `0.00` is ok but `0.#0` is nonsense).
 - `#` is a digit that can be omitted if it is zero. Before the decimal, `#` is used to indicate where the group separator is put. For example, `#,###.00` means that all digits before the decimal are optional (even when there are more than just four), and that grouping occurs every 3 digits. After the decimal, `#` is used to indicate the maximum precision, i.e. how many digits to write at most. For example, `0.00##` is a number that has 2, 3, or 4 digits after the point.
 - `.` sets the position of the decimal separator. `.` is used in the format string even when the `decimal` field requests a different string to be used for the decimal in the final string.
 - `,` sets the position of the group separator. `,` is used in the format string even when the `group` field requests a different string to be used for the group separator in the final string.

If there is no `-` character in the format string, no minus sign will be written at all when the number is negative.

The grouping can be set separately for the part before the decimal and for the part after the decimal.

Examples:
 - `"-0.00"`: print with 2 digits after the decimal. There can be a - sign but no + sign.
    * 12.567 is printed as "12.57"
    * -12.3 is printed as "-12.30"
 - `"#,###.0#####"`: print with as many digits as needed before the decimal and put the grouping separator every three digits. Print with 1-6 digits after the decimal. No sign at all.
    * 126546 is printed as "126,546.0"
    * -12.8765432 is printed as "12.876543"
 - `"0.###,### +-"`: print with at least one digit before the decimal, and without grouping. Print with 0-6 digits after the decimal, and group every 3 digits. There is a + or - sign after the number.
    * 0.45 is printed as "0.45 +"
    * -456 is printed as "456 -"
    * 1.2345677 is printed as "1.234,568 +"

## Bitsets
```
  def bitTest : number -> number -> bool
  def bitSet : number -> number -> number
  def bitClear : number -> number -> number
  def bitAnd : number -> number -> number
  def bitOr : number -> number -> number
  def bitXor : number -> number -> number
```

Numbers can be considered as bitsets with 32 bits, numbers 0 to 31.

 - `bitTest(bitNum, bitSet)`: returns whether bit `bitNum` is set in `bitSet`. Returns `false` if `bitNum` is not in the range 0..31.
 - `bitSet(bitNum, bitSet)`: updates `bitSet` and additionally sets bit `bitNum`, and returns the updated set. It is an error if `bitNum` is not in the range 0..31.
 - `bitClear(bitNum, bitSet)`: updates `bitSet` and additionally clears bit `bitNum`, and returns the updated set. It is an error if `bitNum` is not in the range 0..31.
 - `bitAnd(bitSet1, bitSet2)`: returns the bitset computed by bitwise AND of `bitSet1` and `bitSet2`
 - `bitOr(bitSet1, bitSet2)`: returns the bitset computed by bitwise OR of `bitSet1` and `bitSet2`
 - `bitXor(bitSet1, bitSet2)`: returns the bitset computed by bitwise XOR of `bitSet1` and `bitSet2`

Note that `bitXor(bitSet, -1)` inverts the `bitSet`.