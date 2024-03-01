# JSON with escape tags

Version: September 2021

In this version, strings are always meant literally. Tag prefixes like `"{bin}abcd"` are not recognized anymore.

## Tagged objects for standard values

General form:

```
{ "_rmx_type": "{tag}<type>[:<annotation]",
  "_rmx_value": <value>
}
```

Binary value:

```
{ "_rmx_type": "{tag}bin",
  "_rmx_value": "<base64>"
}
```

String value:

```
{ "_rmx_type": "{tag}str",
  "_rmx_value": "<string>"
}
```
(This form is accepted on input but never appears as output value. Strings are represented by JSON strings.)

Undefined value:

```
{ "_rmx_type": "{tag}undefined"
}
```

Null value:

```
{ "_rmx_type": "{tag}null"
}
```
(This form is accepted on input but never appears as output value. Nulls are represented by JSON nulls.)

Integer value:

```
{ "_rmx_type": "{tag}int",
  "_rmx_value": "<integer>"
}
```
(This form is accepted on input but never appears as output value. Integers are represented by JSON numbers. In some contexts this form may be useful to represent large integers (bigints).)

Floating-point value:

```
{ "_rmx_type": "{tag}float",
  "_rmx_value": "<float>"
}
```
Here, `<float>` may be a decimal or hexadecimal FP number. 

(This form is accepted on input but never appears as output value. Floats are represented by JSON numbers. In some contexts this form may be useful to represent floats precisely as hex numbers.)

Floating-point not-a-number value:

```
{ "_rmx_type": "{tag}nan"
}
```

Floating-point positive infinity:

```
{ "_rmx_type": "{tag}posinf"
}
```

Floating-point negative infinity:

```
{ "_rmx_type": "{tag}neginf"
}
```

Boolean value:

```
{ "_rmx_type": "{tag}bool",
  "_rmx_value": "<bool>"
}
```
Where `<bool>` is `true` or `false`.

(This form is accepted on input but never appears as output value. Booleans are represented by JSON booleans.)

## Database

Database reference:

```
{ "_rmx_type": "{tag}case:db.ref",
  "_rmx_value": "abcd"
}
```

## Blob generator

The form
```
{ "_rmx_type": "{tag}blob:image/png",
  "_rmx_value": { "_rmx_type": "{tag}bin", "_rmx_value": "<base64>" }
}
```

is expanded on reception to an object

```
{ "_rmx_type": blob",
  "_rmx_content_type": "image/png",
  "__nested": true,
  "data": <binary>
}
```

which can be directly saved to the db to create a blob record.

## Case objects

Without parameter, e.g. defined in Mix as `case red`:
```
{ "_rmx_type": "{tag}case:red" }
```

With parameter, e.g. defined in Mix as `case meters(number)`:
```
{ "_rmx_type": "{tag}case:meters",
  "_rmx_value": <arg>
}
```

## Literal object

If you want to represent an object where `_rmx_type` is set to a string starting with `{tag}`, but this object is not meant to have the above special meaning, use this form instead:

```
{ "_rmx_type": "{str}{tag}...", ... }
```
(means `{_rmx_type: "{tag}...", ...}`)

Likewise, if the `_rmx_type` is set to a string starting with `{str}`, just put another `{str}` in front:

```
{ "_rmx_type": "{str}{str}...", ... }
```
(means `{_rmx_type: "{str}...", ...}`)

Generally, the `{str}` prefix in the `_rmx_type` field is just removed, and the remaining string is taken literally.