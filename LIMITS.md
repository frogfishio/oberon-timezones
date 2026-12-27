# Limits

Nothing limits the number of changes, of kinds of time or of zones, or the length of an abbreviation. Every number in a file is
compared with the real length of the file before it is used.

## fixed-by-the-standard
- Value: 62135596800, 253402300799, 999999999, 1 day, 2 GiB, 44, 52, 59, 12, 5, 6, 365, 24, 167, 2, 3, 4
- Why: RFC 3339, whose form `DateTime` reads and writes, has the years 1 to 9999, which are the seconds from -62135596800 to
  253402300799. RFC 9636 gives a file a head of 44 bytes that begins with 4 letters, versions up to "4", which is byte 52, and
  offsets in 32 bits, so below 2^31. POSIX and RFC 9636 say how a rule is written: minutes and seconds to 59, month 12, week 5, day 6
  of the week, day 365 of the year, offsets to 24 hours, times to 167 hours, in 2 or 3 digits. POSIX keeps the 2 names `.` and `..` for
  folders. With other numbers a rule or a file would mean something that no other program reads.
- At the limit: `Syntax` for a rule, `Corrupt` for a file with such a rule, `InvalidRange` for nanoseconds, `Overflow` for years and
  `InvalidName` for a name. A file of a version after 4 is read by the rules of 4.

## file-size
- Value: 1 MiB
- Why: `TZDIR` and `TZ` can lead to any file, such as a film, and without a limit all of it would be read into memory only to be
  refused. The largest zone of 2026 has 4 KB.
- At the limit: `TooLarge`. Read the bytes yourself and hand them to `TimeZones.Load`, which has no limit.

## version-of-the-data
- Value: 32 bytes
- Why: a version such as `2026f` has five characters. The file that should hold it can be another one, and then its first line is not
  to be shown as a version.
- At the limit: `NoData`, as if the system did not say which version it has. The zones can still be opened.

## block-of-a-name
- Value: 16
- Why: an abbreviation is taken from the file in blocks, as adding single characters to a `STRING` is slow. The names in use have three
  to six characters, so one block holds them.
- At the limit: nothing happens. A longer name takes more blocks.
