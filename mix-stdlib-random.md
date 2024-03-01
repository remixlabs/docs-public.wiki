# random

(since protoquery PR 363.)

```
module random
  def pseudoRandomInt : number -> number -> number
  def pseudoRandomFloat : null -> number
  def pseudoRandomString : string -> number -> string
  def cryptoRandomString : string -> number -> string
module end
```

The pseudo random number generator is seeded on session startup.

The crpto generator is good enough for generating secure session IDs, but not for long-time secret keys.

## `pseudoRandomInt(min,max)`

Return a number from `min` to `max` (inclusively).

## `pseudoRandomFloat()`

Return a number from 0 to 1 (exclusively).

## `pseudoRandomString(alphabet, length)` and `cryptoRandomString(alphabet, length)`

Return a string of given length where the characters are randomly taken from `alphabet`.

Example:
```
random.pseudoRandomString("abc", 5)
$value = "ccbab"
```
