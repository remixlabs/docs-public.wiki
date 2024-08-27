# Standard library - `calendar`

```
module calendar
  // Types
  type t_date
  type t_dateTime
  type t_timestamp
  type t = t_date | t_dateTime | t_timestamp
  type t_withTime = t_dateTime | t_timestamp
  type t_time

  case failIfBad
  case undefIfBad
  case normIfBad
  type errorMode = failIfBad | undefIfBad | normIfBad

  // Constructors
  def makeDate : errorMode -> number -> number -> number -> t_date
  def importDate : errorMode -> data -> t_date
  def makeDateTime : errorMode -> number -> number -> number ->
                     number -> number -> number -> t_dateTime
  def importDateTime : errorMode -> data -> t_dateTime
  def makeTimestamp : errorMode -> number -> number -> number ->
                       number -> number -> number -> number -> string ->
                       t_timestamp
  def importTimestamp : errorMode -> data -> t_timestamp
  def reprTimestamp : number -> string -> t_timestamp
  def makeTime : number -> number -> number -> t_time
  def importTime : data -> t_time

  // Projections
  def year : t -> number
  def month : t -> number
  def day : t -> number
  def hour : (t_withTime | t_time) -> number
  def minute : (t_withTime | t_time) -> number
  def second : (t_withTime | t_time) -> number
  def tzName : t_timestamp -> string
  def tzOffset : t_timestamp -> number

  // Conversions
  def toDate : t -> t_date
  def toDateTime : t_withTime -> t_dateTime
  def toTimestamp : string -> t -> t_timestamp    // since PR#769
  def toString : t -> string
  def toDBString : t_timestamp -> string          // since PR#1284
  def parse : string -> t
  def parseResult : string -> result(string, t)
  def export : (t | t_time) -> data                          // since PR#769
  def format : string -> (t | t_time) -> string              // public since #1856
  def reprTime : t_time -> data
  def toTime : t_withTime -> t_time

  // Updaters
  def setDay : number -> t -> t
  def setMonth : number -> t -> t
  def setYear : number -> t -> t
  def setHour : number -> (t_withTime | t_time) -> (t_withTime | t_time)
  def setMinute : number -> (t_withTime | t_time) -> (t_withTime | t_time)
  def setSecond : number -> (t_withTime | t_time) -> (t_withTime | t_time)
  def setTimezone : string -> t_timestamp -> t_timestamp

  // Addition
  def addDays : number -> t -> t
  def addMonths : number -> t -> t
  def addYears : number -> t -> t
  def addHours : number -> (t_withTime | t_time) -> (t_withTime | t_time)
  def addMinutes : number -> (t_withTime | t_time) -> (t_withTime | t_time)
  def addSeconds : number -> (t_withTime | t_time) -> (t_withTime | t_time)
  def addTimes : t_time -> t_time -> [t_time, bool]

  // Subtraction (since PR#1011)
  def subDays : number -> t -> t
  def subMonths : number -> t -> t
  def subYears : number -> t -> t
  def subHours : number -> t_withTime -> t_withTime
  def subMinutes : number -> t_withTime -> t_withTime
  def subSeconds : number -> t_withTime -> t_withTime
  def subTimes : t_time -> t_time -> [t_time, bool] // since PR #1856
  
  // Time difference
  def diffDays : t -> t -> number
  def diffMonths : t -> t -> number
  def diffYears : t -> t -> number
  def diffHours : (t_withTime | t_time) -> (t_withTime | t_time) -> number
  def diffMinutes : (t_withTime | t_time) -> (t_withTime | t_time) -> number
  def diffSeconds : (t_withTime | t_time) -> (t_withTime | t_time) -> number
  def diffTimes : t_time -> t_time -> [t_time, bool]

  // Helper functions and derived properties
  def isLeapYear : number -> bool
  def numDaysOfYear : number -> number
  def numDaysOfMonth : number -> number -> number
  def firstDayOfMonth : t -> t
  def lastDayOfMonth : t -> t
  def firstDayOfYear : t -> t
  def lastDayOfYear : t -> t
  def dayOfYear : t -> number
  def epochDate : t_date
  def epochDateTime : t_dateTime
  def epoch : t_timestamp
  def daysSinceEpoch : t -> number
  def secondsSinceEpoch : t_withTime -> number
  def now : null -> t_timestamp
  def localNow : null -> t_timestamp     # since PR#1011

  // looping over days
  def dayRange : t -> t -> t_date*

  // periods
  type t_period
  type t_periodInfo = data
  def makePeriod : number -> number -> t_date -> t_period
  def periodDayOfDate : t_period -> t -> number
  def periodInfoOfDate : t_period -> t -> t_periodInfo
  def dateOfPeriodInfo : t_period -> t_periodInfo -> t_date
  def firstDayOfPeriod : t_period -> t_periodInfo -> t_date
  def lastDayOfPeriod : t_period -> t_periodInfo -> t_date
  def succPeriodInfo : t_period -> t_periodInfo -> t_periodInfo
  def periodRange : t_period -> t -> t -> t_periodInfo*

  // weeks
  case weekUS
  case weekISO
  type t_weekKind = weekUS | weekISO
  type t_weekInfo = data
  def weekSunSat : t_period
  def weekMonSun : t_period
  def weekPeriod : t_weekKind -> t_period
  def weekDay : t_weekKind -> t -> number
  def weekInfoOfPeriodInfoISO : t_periodInfo -> t_weekInfo
  def weekInfoOfDate : t_weekKind -> t -> t_weekInfo
  def dateOfWeekInfo : t_weekKind -> t_weekInfo -> t_date
  def weeksOfYear : t_weekKind -> number -> number
  def diffWeeks : t_weekKind -> t -> t -> number
  def weekRangeISO : t -> t -> t_weekInfo*
  def weekTable : t_weekKind -> t -> t -> array(array(t_date)).   // since PR#769

  // quarters
  type t_quarter
  type t_quarterInfo = data
  def makeQuarter : number -> t_quarter
  def naturalQuarter : t_quarter
  def quarterOfDate : t_quarter -> t -> number
  def quarterInfoOfDate : t_quarter -> t -> t_quarterInfo
  def firstDayOfQuarter : t_quarter -> t_quarterInfo -> t_date
  def lastDayOfQuarter : t_quarter -> t_quarterInfo -> t_date
  def dateOfQuarterInfo : t_quarter -> t_quarterInfo -> t_date
  def succQuarterInfo : t_quarterInfo -> t_quarterInfo
  def numDaysOfQuarter : t_quarter -> t_quarterInfo -> number
  def diffQuarters : t_quarter -> t -> t -> number
  def quarterRange : t_quarter -> t -> t -> t_quarterInfo*
module end
```

## Types

```
  type t_date
  type t_dateTime
  type t_timestamp
  type t = t_date | t_dateTime | t_timestamp
  type t_withTime = t_dateTime | t_timestamp

  case failIfBad
  case undefIfBad
  case normIfBad
  type errorMode = failIfBad | undefIfBad | normIfBad
```

We provide three different date types:
 - `t_date` is a whole day in the calendar
 - `t_dateTime` is a date with time down to seconds
 - `t_timestamp` is a date with time in a timezone

There is also `t` which can be any of the three, and `t_withTime` meaning the two types having time fields.

Only real dates can be represented, e.g. there is no day 2019/2/29 and because of this you cannot represent this bad day as `t_date`.

While we take leap days into account, leap seconds are not supported. Seconds are only allowed in the range 0 to 59 (and not 60, as it would be needed for leap seconds).

The constructors allow it to specify how to deal with bad days:
 - `failIfBad` means to trigger a runtime error when a bad day is found
 - `undefIfBad` means that the value `undefined` is returned by the constructor when the day is bad
 - `normIfBad` means to normalize the date so that it fits into the legal range. For example, 2019/2/29 would be normalized to 2019/3/1, and 2019/2/0 would be normalized to 2019/1/31. Any of month/day/hour/minute/second is normalized this way, and the value can be any amount off (e.g. for any positive n, 2019/1/-n would be the n+1-st day before 2019/1/1).

## Comparisons

You can compare date values with the normal comparisons `==`, `<`, `<=` etc. You can compare a `t_date` with a `t_date`, a `t_dateTime` with a `t_dateTime` and a `t_timestamp` with a `t_timestamp`. **It is not meaningful to do mixed comparisons, e.g. a date with a timestamp.**

Regarding timestamps, the comparison behaves as if the corresponding second since the epoch was compared.

## Constructors

```
  def makeDate : errorMode -> number -> number -> number -> t_date
  def importDate : errorMode -> data -> t_date
  def makeDateTime : errorMode -> number -> number -> number ->
                     number -> number -> number -> t_dateTime
  def importDateTime : errorMode -> data -> t_dateTime
  def makeTimestamp : errorMode -> number -> number -> number ->
                       number -> number -> number -> number -> string ->
                       t_timestamp
  def importTimestamp : errorMode -> data -> t_timestamp
  def reprTimestamp : number -> string -> t_timestamp
  def makeTime : number -> number -> number -> t_time
```

The `make` functions create date / time values from individual fields:
 - `makeDate(emode, year, month, day)`
 - `makeDateTime(emode, year, month, day, hour, minute, second)`
 - `makeTimestamp(emode, year, month, day, hour, minute, second, tzOffset, tzName)`
 - `makeTime(hour, minute, second)`

**Note that `makeTimestamp` gives the `tzOffset`precedence over the `tzName` when interpreting the timestamp relative to a time zone. If you want to give the time zone by name only, do it this way:**

```
let ts =
  calendar.makeDateTime(emode, year, month, day, hour, minute, second)
  |> calendar.toTimestamp(tzName)
```

The `import` functions create date values from objects:
 - `importDate(emode, {year, month, day})`
 - `importDateTime(emode, {year, month, day, hour, minute, second})`
 - `importTimestamp(emode, {year, month, day, hour, minute, second, timezone, tzOffset, tzName})`

Timezones are given by both the timezone offset in minutes and a timezone name. While the timezone name is usually a fixed string like "Europe/Amsterdam" designating a geo-political region, the offset is the actual offset used at the particular day. The offset varies over the year because of daylight savings.

When calculating with timestamps, the timezone name remains the same, and the offset is adapted to the final day, e.g.
```
> def t = calendar.makeTimestamp(calendar.failIfBad, 2019,2,15,18,22,10,60,"Europe/Amsterdam")
| .:1:1 (to 1:93): t : calendar.timestamp(data)
> calendar.toString(t)
$value = "2019-02-15T18:22:10+0100"
> calendar.addMonths(6, t)
$value = calendar.timestamp ({ _rmx_index: "2019-08-15T17:22:10Z", day: 15, hour: 19, minute: 22, month: 8, second: 10, tzName: "Europe/Amsterdam", tzOffset: 120, year: 2019 })
> calendar.addMonths(6, t) |> calendar.toString
$value = "2019-08-15T19:22:10+0200"
```

Besides political timezone names, we also support:
 - "UTC"
 - "UTC+hh:mm" for a fixed offset in hours and minutes to the east of Greenwich
 - "UTC-hh:mm" for a fixed offset in hours and minutes to the west of Greenwich

The function `reprTimestamp(seconds, timezone)` creates a timestamp for a given number of seconds after the epoch in a given timezone. The offset is automatically determined.

## Projections

```
  def year : t -> number
  def month : t -> number
  def day : t -> number
  def hour : (t_withTime | t_time) -> number
  def minute : (t_withTime | t_time) -> number
  def second : (t_withTime | t_time) -> number
  def tzName : t_timestamp -> string
  def tzOffset : t_timestamp -> number
```

These function simply project a certain property of the date value.

## Conversions

```
  def toDate : t -> t_date
  def toDateTime : t_withTime -> t_dateTime
  def toTimestamp : string -> t -> t_timestamp    // since PR#769
  def toTime : t_withTime -> t_time              // since PR #1856
  def toString : t -> string
  def toDBString : t_timestamp -> string          // since PR#1284
  def parse : string -> t
  def parseResult : string -> result(string, t)
  def export : (t | t_time) -> data                          // since PR#769
```

The function `toDate` only picks up the date part of a date value (i.e. drops time and timezone if present).

The function `toDateTime` only picks up the date+time part of a date value (i.e. drops the timezone if present).

The function `toTimestamp(tzName, t)` converts a date or dateTime to a timestamp. You need to also pass the designated time zone as string, e.g. `toTimestamp("Europe/Berlin", t)`.

The function `toTime` converts from values of type `t_withTime` to a value of type `t_time`.

The function `toString` prints the dates in ISO-8601 format, and `parse` parses such formats back:
 - For dates: `YYYY-MM-DD`
 - For date+time: `YYYY-MM-DDTHH:MM:SS`
 - For timestamps: `YYYY-MM-DDTHH:MM:SS<ZONE>` where `<ZONE>` is one of:
   * `Z` for UTC (but only when the timezone name is `UTC`)
   * `+hh:mm` for timezones at or east of Greenwich
   * `-hh:mm` for timezones west of Greenwich
   * no names are supported here

The function `toDBString` prints a timestamp in the same format as used by the database, i.e. in the UTC timezone. The milliseconds are set to zero.

The function `export` returns an object with elements `year`, `month`, `day`, and optionally `hour`, `minute`, `second`, `tzOffset`, and `tzName`.

The function `format` creates a date string, with the format specified by the first argument (string), which is specified by [strftime(3)](https://man7.org/linux/man-pages/man3/strftime.3.html).


## Updaters

```
  def setDay : number -> t -> t
  def setMonth : number -> t -> t
  def setYear : number -> t -> t
  def setHour : number -> (t_withTime | t_time) -> (t_withTime | t_time)
  def setMinute : number -> (t_withTime | t_time) -> (t_withTime | t_time)
  def setSecond : number -> (t_withTime | t_time) -> (t_withTime | t_time)
  def setTimezone : string -> t_timestamp -> t_timestamp
```

These functions set one of the date fields and return a new value, e.g. `setMonth(1, d)` would set the month to January in `d`. The resulting date must be valid (we assume `failIfBad` mode).

The function `setTimezone` sets the timezone name and adapts the timezone offset to the timezone. The resulting timestamp still means the same second but is expressed for a different timezone.

## Addition

```
  def addDays : number -> t -> t
  def addMonths : number -> t -> t
  def addYears : number -> t -> t
  def addHours : number -> (t_withTime | t_time) -> (t_withTime | t_time)
  def addMinutes : number -> (t_withTime | t_time) -> (t_withTime | t_time)
  def addSeconds : number -> (t_withTime | t_time) -> (t_withTime | t_time)
  def addTimes : t_time -> t_time -> [t_time, bool]
```

These functions add some amount to the given date value.

## Subtraction (since PR#1011)

```
  def subDays : number -> t -> t
  def subMonths : number -> t -> t
  def subYears : number -> t -> t
  def subHours : number -> t_withTime -> t_withTime
  def subMinutes : number -> t_withTime -> t_withTime
  def subSeconds : number -> t_withTime -> t_withTime
  def subTimes : t_time -> t_time -> [t_time, bool] // since PR 1856
```

These functions subtract some amount from the given date value. Note that this is the same as adding the negative amount.

The returned value of `subTimes` has a boolean flag, which indicates that t1 > t2 (t1 later than t2, aka neg. res. of subtraction).

## Time difference

```
  def diffDays : t -> t -> number
  def diffMonths : t -> t -> number
  def diffYears : t -> t -> number
  def diffHours : (t_withTime | t_time) -> (t_withTime | t_time) -> number
  def diffMinutes : (t_withTime | t_time) -> (t_withTime | t_time) -> number
  def diffSeconds : (t_withTime | t_time) -> (t_withTime | t_time) -> number
  def diffTimes : t_time -> t_time -> [t_time, bool]
```

Returns the difference in number of days/months/years/hours/minutes/seconds:
 - a difference of 0 means the same day/month/year/hour/minute/second
 - a difference of positive n means that the first value is after the second, and that the difference is n not taking fractions into account (e.g. the difference in days between 2919/3/1 00:00:05 and 2019/2/28 23:59:44 is 1 because we don't even look at hours/minutes/seconds)
 - a difference of negative n means that the first value is before the second

## Helper functions and derived properties

```
  def isLeapYear : number -> bool
  def numDaysOfYear : number -> number
  def numDaysOfMonth : number -> number -> number
  def firstDayOfMonth : t -> t
  def lastDayOfMonth : t -> t
  def firstDayOfYear : t -> t
  def lastDayOfYear : t -> t
  def dayOfYear : t -> number
  def epochDate : t_date
  def epochDateTime : t_dateTime
  def epoch : t_timestamp
  def daysSinceEpoch : t -> number
  def secondsSinceEpoch : t_withTime -> number
  def now : null -> t_timestamp
  def localNow : null -> t_timestamp     # since PR#1011
```

 - `isLeapYear(year)` returns whether the year is a leap year
 - `numDaysOfYear(year)` returns the number of days of the year (365 or 366)
 - `numDaysOfMonth(year, month)` returns the number of days of the month (28 to 31)
 - `firstDayOfMonth(d)` changes the day to 1 and leaves all other properties unchanged
 - `lastDayOfMonth(d)` changes the day to the last day of the month and leaves all other properties unchanged
 - `firstDayOfYear(d)` changes the day to 1 and the month to 1 and leaves all other properties unchanged
 - `lastDayOfYear(d)` changes the day to 31 and the month to 12 and leaves all other properties unchanged
 - `dayOfYear(d)` returns the day of the year as number 0 to 364/365. The invariant is `addDays(dayOfYear(d), firstDayOfYear(d)) == d`.
 - `epochDate` is 1970/1/1
 - `epochDateTime` is 1970/1/1 00:00:00
 - `epoch` is 1970/1/1 00:00:00 UTC
 - `daysSinceEpoch(d)` returns the day difference between `d` and `epochDate`. The day difference is defined as for `diffDays`.
 - `secondsSinceEpoch(d)` returns the number of seconds since `epochDateTime` or `epoch`, whatever is applicable
 - `now()` returns the current second as timestamp in the UTC timezone.
 - `localNow()` returns the current second as timestamp in the client timezone (`env.client_timezone`)

To construct a datetime or timestamp from a Unix timestamp (a number of seconds since the epoch), you can do:

```
calendar.addSeconds(1677871796, calendar.epochDateTime)
// or
calendar.addSeconds(1677871796, calendar.epoch)
```

## Looping over days

```
  def dayRange : t -> t -> t_date*
```

The function `dayRange(firstDay,lastDay)` returns a stream with the dates `firstDay, firstDay+1, firstDay+2, ..., lastDay`. This can be used for looping over days:

```
for (var day in calendar.dayRange(firstDay, lastDay)) {
  ...
}
```

You can also reduce over days:
```
let result =
  calendar.dayRange(firstDay, lastDay)
  |> stream.reduce((day, acc) -> ...,
                   initAcc)
```

## Periods

```
  type t_period
  type t_periodInfo = data
  def makePeriod : number -> number -> t_date -> t_period
  def periodDayOfDate : t_period -> t -> number
  def periodInfoOfDate : t_period -> t -> t_periodInfo
  def dateOfPeriodInfo : t_period -> t_periodInfo -> t_date
  def firstDayOfPeriod : t_period -> t_periodInfo -> t_date
  def lastDayOfPeriod : t_period -> t_periodInfo -> t_date
  def succPeriodInfo : t_period -> t_periodInfo -> t_periodInfo
  def periodRange : t_period -> t -> t -> t_periodInfo*
```

A period is a recurring sequence of a certain number of days. The prime example is the period with 7 days called "week". Below you find special functions for weeks, but in this section we are focusing on a generalization to n days.

### Defining periods

A period is characterized by:
 - its length `n` in number of days
 - the index of the first day of the period, i.e. the days are numbered `first`, `first+1`, ..., `first+n-1`
 - the anchor day is the date in the calendar where the first day of the period occurs for the first time, i.e. day 0 of iteration 0 of the period (which doesn't exclude that we also have iteration -1, -2, ... and so forth)

For example, we could have a period of 56 days (i.e. 8 weeks), and the days are numbered 1 to 56 (first day=1), and the anchor day is 1971/6/22 (day number 1 of what we consider the first iteration of the period).

The definition of a period is represented by the type `t_period`. A concrete instance of a period in the calendar is represented by `t_periodInfo`.

The function `makePeriod(n, first, anchor)` creates a new definition of a period. In our example, we would define
```
def p56 = calendar.makePeriod(56, 1, calendar.makeDate(calendar.failIfBad, 1971, 6, 22))
```

### Which day of the period is this date?

There is:
 - `periodDayOfDate(p, d)`: returns which day of the period `p` the date `d` is (in the range `first` to `first+n-1`)
 - `periodInfoOfDate(p, d)`: returns an object describing the date in more detail

The periodInfo object contains:
 - `day`: which day of the period (in the range `first` to `first+n-1`)
 - `year`: the year of this period instance. A period belongs to the year into which the majority of the days fall, or - in case of an even split - the older year
 - `iteration`: the iteration number (0-based, i.e. the period with the anchor date is in iteration 0)
 - `iterationOfYear`: the iteration number relative to the year (0-based)

### More operations

 - `dateOfPeriodInfo(p, pi)`: the reverse of `periodInfoOfDate`, i.e. computes the date identified by `pi`
 - `firstDayOfPeriod(p, pi)`: the first day of the period identified by `pi`
 - `lastDayOfPeriod(p, pi)`: the last day of the period identified by `pi`
 - `succPeriodInfo(p, pi)`: computes the periodInfo for the next period

### Looping over periods

With `periodRange(p, d1, d2)` you get a stream of periodInfo objects for a sequence of periods, where the first period contains date `d1` and the last period contains `d2`.

## Weeks

```
  case weekUS
  case weekISO
  type t_weekKind = weekUS | weekISO
  type t_weekInfo = data
  def weekSunSat : t_period
  def weekMonSun : t_period
  def weekPeriod : t_weekKind -> t_period
  def weekDay : t_weekKind -> t -> number
  def weekInfoOfPeriodInfoISO : t_periodInfo -> t_weekInfo
  def weekInfoOfDate : t_weekKind -> t -> t_weekInfo
  def dateOfWeekInfo : t_weekKind -> t_weekInfo -> t_date
  def weeksOfYear : t_weekKind -> number -> number
  def diffWeeks : t_weekKind -> t -> t -> number
  def weekRangeISO : t -> t -> t_weekInfo*
  def weekTable : t_weekKind -> t -> t -> array(array(t_date))   // since PR#769
```

A week is a special period with 7 days. In this module we support two definitions (`t_weekKind`):
 - `weekUS`: the US week starts at Sunday (day 0) and ends at Saturday (day 6)
 - `weekISO`: the ISO week starts at Monday (day 1) and ends at Sunday (day 7)

Note that days 1 to 6 are just the same days in both definitions. There seems to be also a third definition of a week starting at Saturday and ending at Friday which is used in Middle East countries, but I do not have any information how this definition is typically incorporated into software.

Weeks are numbered, and the `t_weekInfo` object represents a day by a week day, a week number, and a year:
```
{ weekDay : number,
  weekNumber : number,
  weekYear : number,
  weekKind : t_weekKind
}
```
Unfortunately, the details are different depending on whether the US or ISO definition is used:
 - in the US, week number 1 of a year is the week containing January 1. The first and the last week of the year often belong only partially to the year
 - in the ISO system, week number 1 of a year is the week of the first Thursday (or, equivalently, if a week is partially in the old and in the new year, it "officially" belongs to the year where the more days are). A week belongs only to one year.

Week definitions:
 - `weekSunSat`: this is the US definition of a week as `period`. The anchor day is an arbitrarily chosen Sunday.
 - `weekMonSun`: this is the ISO definition of a week as `period`. The anchor day is an arbitrarily chosen Monday.
 - `weekPeriod`: returns the right definition for the week numbering system

Get week day of calendar day (here, `kind` is either `weekUS` or `weekISO`):
 - `weekDay(kind,d)`: returns the week day from 0 to 6 for a date according to the US definition, or from 1 to 7 for a date according to the ISO definition

Convert betweek `t_weekInfo` and date:
 - `weekInfoOfDate(kind,d)`: returns the weekInfo object for a date
 - `dateOfWeekInfo(kind,wi)`: returns the date meant by a weekInfo object

Number of weeks of a year:
 - `weeksOfYear(kind,year)`: the number of weeks in the given year

Week difference:
 - `diffWeeks(kind,d1,d2)`: the difference `d1-d2` as number of weeks. If 0, both dates fall into the same week. If positive, `d1` is that many weeks ahead of `d2`, and if negative it is the other way round.

Conversion from periodInfo:
 - `weekInfoOfPeriodInfoISO(pi)`: return the weekInfo object correspdonding to the periodInfo. This only exists for the ISO definition of week because the US definition doesn't have a clear idea of iteration numbers.

Looping over weeks:
 - `weekRangeISO(d1,d2)`: returns a stream of weekInfo objects for the sequence of weeks where the first week includes `d1` and the last week `d2`

### Generate week tables:

 - `weekTable(kind,d1,d2)`: returns an array of arrays of dates. The outer array corresponds to weeks, and the inner array corresponds to the week days (and always has 7 elements). The outer array starts with the week containing date `d1` and ends with the week containing `d2`. If `kind` is `weekISO`, the first day of the week is Monday. If `kind` is `weekUS`, the first day is Sunday.

Example 1:
```
calendar.weekTable(calendar.weekUS,
                   calendar.parse("2020-03-14"),
                   calendar.parse("2020-03-20"))
|> array.map(a -> a|> array.map(b -> b |> calendar.toString))
$value = [[ "2020-03-08", "2020-03-09", "2020-03-10", "2020-03-11", "2020-03-12", "2020-03-13", "2020-03-14" ],
          [ "2020-03-15", "2020-03-16", "2020-03-17", "2020-03-18", "2020-03-19", "2020-03-20", "2020-03-21" ]]
```
Here, because the US definition of a week is used, `2020-03-08` is a Sunday.

Example 2:
```
let month = 10;
let year = 2020;
let d1 = calendar.makeDate(calendar.failIfBad,year,month,1);
let d2 = calendar.lastDayOfMonth(d1);
calendar.weekTable(calendar.weekISO, d1, d2) |> array.map(a -> a|> array.map(b -> b |> calendar.toString))
$value = [[ "2020-09-28", "2020-09-29", "2020-09-30", "2020-10-01", "2020-10-02", "2020-10-03", "2020-10-04" ],
          [ "2020-10-05", "2020-10-06", "2020-10-07", "2020-10-08", "2020-10-09", "2020-10-10", "2020-10-11" ],
          [ "2020-10-12", "2020-10-13", "2020-10-14", "2020-10-15", "2020-10-16", "2020-10-17", "2020-10-18" ],
          [ "2020-10-19", "2020-10-20", "2020-10-21", "2020-10-22", "2020-10-23", "2020-10-24", "2020-10-25" ],
          [ "2020-10-26", "2020-10-27", "2020-10-28", "2020-10-29", "2020-10-30", "2020-10-31", "2020-11-01" ]]
```
This function prints the calendar days for October 2020. Because the ISO definition of a week is used, "2020-09-28" is a Monday.

## Quarters

```
  type t_quarter
  type t_quarterInfo = data
  def makeQuarter : number -> t_quarter
  def naturalQuarter : t_quarter
  def quarterOfDate : t_quarter -> t -> number
  def quarterInfoOfDate : t_quarter -> t -> t_quarterInfo
  def firstDayOfQuarter : t_quarter -> t_quarterInfo -> t_date
  def lastDayOfQuarter : t_quarter -> t_quarterInfo -> t_date
  def numDaysOfQuarter : t_quarter -> t_quarterInfo -> number
  def dateOfQuarterInfo : t_quarter -> t_quarterInfo -> t_date
  def succQuarterInfo : t_quarterInfo -> t_quarterInfo
  def diffQuarters : t_quarter -> t -> t -> number
  def quarterRange : t_quarter -> t -> t -> t_quarterInfo*
```

A quarter is a sequence of 3 months. In the "natural" definition of quarter the first quarter of a year consist of the months January to March. Often, however, this definition is shifted, and the first quarter is not January but a different month.

Define a quarter:
 - `makeQuarter(startMonth)`: create a quarter definition where the first month is `startMonth` (1 to 12)
 - `naturalQuarter`: the predefined quarter starting in January

Get the quarter of a day:
 - `quarterOfDate(q, d)`: Get the quarter as number 1 to 4 for the date `d`
 - `quarterInfoOfDare(q, d)`: Get detailed information for the date `d`

The quarterInfo object:
```
{ day : number,
  quarter : number,
  year : number,
  iteration : number
}
```
Here, `day` is the day of the quarter as number 0 to 91 (a quarter has never more than 92 days). The `quarter` says which quarter it is (1 to 4). The `year` is the year according to the quarter definition. The `iteration` is a continuous way of identifying quarters (e.g. `iteration+4` would give the same day in the same quarter next year).

Functions:
 - `firstDayOfQuarter(q, qi)`: get the first day of this quarter
 - `lastDayOfQuarter(q, qi)`: get the last day of this quarter
 - `numDaysOfQuarter(q, qi)`: get the number of days of this quarter
 - `dateOfQuarterInfo(q, qi)`: get the date described by `qi`
 - `succQuarterInfo(qi)`: get the quarterInfo of the next quarter
 - `diffQuarters(q, d1, d2)`: get the difference `d1-d2` in quarters. If 0, the dates fall into the same quarter. If positive `d1` is n quarters ahead of `d2`, and if negative it is the other way round.
 - `quarterRange(q, d1, d2)`: return a stream of quarterInfo for the sequence of quarters where the first one includes `d1` and the last one `d2`
