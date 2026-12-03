# Julian Day Number

Translate Gregorian calendar dates into the Julian Day Number — the continuous
day-count system used by astronomers and historians.

```python
from julian_day_number import gregorian_to_jdn

gregorian_to_jdn(2000, 1, 1)   # 2451545
gregorian_to_jdn(1970, 1, 1)   # 2440588
gregorian_to_jdn(1582, 10, 15) # 2299161 (Gregorian reform date)
```

## Why this exists

Astronomers and historians need a single, unambiguous integer to refer to a
day, regardless of which local calendar was in force. The Julian Day Number
(JDN) provides that. Computing it from a Gregorian date is a solved problem,
but the standard formula is easy to mistype and the leap-year edge cases are
easy to get wrong. This library is a tiny, dependency-free implementation that
gets them right and rejects dates that never existed.

The trade-off: only the **proleptic Gregorian calendar** is supported. That
means Gregorian rules (including the 400-year leap cycle) are applied to *all*
dates, even those that historically used the Julian calendar. This matches
ISO 8601 and most modern astronomical software, but it means pre-1582 dates
will not agree with historical records that used the Julian calendar. If you
need Julian-calendar input, this is the wrong library.

## Edge cases

- Year 0 is accepted and means 1 BC (astronomical year numbering).
- February 29 is rejected in non-leap years (e.g. 1900, 2023) and accepted in
  leap years (e.g. 2000, 2024).
- Months must be 1–12; days must be valid for the given month and year.
  Out-of-range values raise `InvalidGregorianDateError` (a `ValueError`
  subclass).
- `bool` and `float` arguments are rejected even though `bool` is technically
  an `int` subclass — passing `True` as a day is almost always a bug.

## Exports

- `gregorian_to_jdn(year, month, day) -> int`
- `InvalidGregorianDateError` (subclass of `ValueError`)

## Design notes

The window stores values eagerly rather than keeping running aggregates. Running
sums drift with floating point over long streams, and recomputing from a small
buffer is cheap enough that the drift is not worth the speed.

## Limitations

Values are coerced to floats, so very large integers lose precision. If you need
exact integer aggregates over a window, this is the wrong tool.

## Contributing

Issues and pull requests are welcome. Please keep the dependency list empty —
that constraint is the point of the project, not an oversight.

## Performance

The window keeps a bounded buffer, so `push` is constant time and memory does not
grow with the length of the stream. `peak` and `trough` are linear in the window
size, which is the trade that keeps `push` cheap.

