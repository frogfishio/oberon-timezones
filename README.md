# @oberon/timezones

Time zones by name: what the clocks in `Europe/Copenhagen` show at a moment, which moment a local time means, and days that do not
have 24 hours. It uses the time zone data of the computer and stands on `@oberon/datetime`.

```oberon
MODULE Main;
(* A call at 09:30 in New York, seen from Copenhagen, and an alarm at 02:30 on the night when the clocks change. *)
IMPORT DateTime, Days := DateTime.Strings, IO, IO.Console, TimeZones, TimeZones.System;

PROCEDURE Print(line: STRING);
BEGIN ASSERT(Console.PrintLine(line) = IO.Ok)
END Print;

PROCEDURE Show(what: STRING; t: TimeZones.ZonedTime);
BEGIN Print(what + Days.FormatLocal(t.local) + " " + t.abbreviation)
END Show;

PROCEDURE Local(text: STRING; VAR local: DateTime.LocalDateTime);
VAR at: INTEGER;
BEGIN ASSERT(Days.ParseLocal(text, local, at) = DateTime.Ok)
END Local;

PROCEDURE Call(newYork, copenhagen: TimeZones.Zone);
VAR local: DateTime.LocalDateTime; t: TimeZones.ZonedTime;
BEGIN
  Local("2026-03-16T09:30", local);
  ASSERT(TimeZones.FromLocal(newYork, local, TimeZones.Reject, t) = TimeZones.Ok); Show("The call in New York:   ", t);
  ASSERT(TimeZones.At(copenhagen, t.seconds, 0, t) = TimeZones.Ok); Show("The same in Copenhagen: ", t)
END Call;

PROCEDURE Alarm(zone: TimeZones.Zone);
VAR local: DateTime.LocalDateTime; first, t: TimeZones.ZonedTime; day: INTEGER;
BEGIN
  Local("2026-03-29T02:30", local);
  Print("02:30 on 29 March:      " + TimeZones.Describe(TimeZones.FromLocal(zone, local, TimeZones.Reject, t)));
  Local("2026-03-28T02:30", local); ASSERT(TimeZones.FromLocal(zone, local, TimeZones.Reject, first) = TimeZones.Ok);
  FOR day := 0 TO 2 DO
    ASSERT(TimeZones.AddDays(zone, first, day, TimeZones.AsCalendars, t) = TimeZones.Ok); Show("The alarm rings at      ", t)
  END
END Alarm;

PROCEDURE main(): INTEGER;
VAR newYork, copenhagen: TimeZones.Zone; status: INTEGER;
BEGIN
  status := System.Open("America/New_York", newYork);
  IF status = TimeZones.Ok THEN status := System.Open("Europe/Copenhagen", copenhagen) END;
  IF status = TimeZones.Ok THEN Call(newYork, copenhagen); Alarm(copenhagen) ELSE Print(TimeZones.Describe(status)) END
RETURN 0
END main;
END Main.
```

It prints this:

```text
The call in New York:   2026-03-16T09:30:00 EDT
The same in Copenhagen: 2026-03-16T14:30:00 CET
02:30 on 29 March:      the clocks jumped over this time
The alarm rings at      2026-03-28T02:30:00 CET
The alarm rings at      2026-03-29T03:30:00 CEST
The alarm rings at      2026-03-30T02:30:00 CEST
```

New York was already in summer time on 16 March and Copenhagen not yet, so the two were five hours apart and not six. On 29 March
the clocks in Copenhagen jumped from 02:00 to 03:00.

## Getting started

The commands below use a Unix shell. Gritpack shows you the [Oberon](https://oberonlang.org) compiler licence and asks you to accept
it.

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new clocks
cd clocks
gritpack add @oberon/timezones '=1.0.0'
gritpack add @oberon/datetime '=1.0.0'
gritpack add @oberon/stdlib '=1.0.0'
```

Then put the program above in `src/main.ob` and run it with `oberon run`. You need Oberon 1.2.0 or later, and time zone data on the
computer. macOS has it, and most Linux systems do; in a small container install the package `tzdata`.

## Two questions

**What do the clocks show at this moment?** `At` always has one answer: a `ZonedTime`.

| Field | |
|---|---|
| `local` | date and clock time, a `DateTime.LocalDateTime` |
| `offsetSeconds` | seconds ahead of UTC. Not minutes as in `DateTime`, because until 1972 some zones had offsets such as -00:44:30 |
| `offsetUnknown` | the data itself says that it does not know (`-00`). `offsetSeconds` is 0 then |
| `abbreviation` | such as `CEST` or `+07`. It is no name of a zone: `IST` is used in India, Ireland and Israel |
| `seconds` | Unix time of the moment. The nanoseconds are in `local` |

**Which moment does this local time mean?** In spring the clocks jump over an hour, and in autumn they show one twice. `FromLocal`
takes a choice, what you want to happen then. There is no default, so nothing is guessed behind your back.

| Choice | A time that was skipped: 2026-03-29T02:30 | A time shown twice: 2026-10-25T02:30 |
|---|---|---|
| `Reject` | `Skipped`, and `t` is left as it was | `Repeated`, and `t` is left as it was |
| `Earlier` | 01:30 CET | the first, CEST |
| `Later` | 03:30 CEST | the second, CET |
| `AsCalendars` | 03:30 CEST, as if the clocks had not jumped yet | the first, CEST |

Ask a person who types a time: use `Reject` and let them choose. `AsCalendars` reads one single time as RFC 5545 does (3.3.5). A
**repeated** event is another matter: there a calendar leaves out the night in which 02:30 is skipped (3.3.10). To do that, use
`Reject` and pass over a day that answers `Skipped`; an alarm that must ring every night uses `AsCalendars`. If a time was shown
more than twice, `Earlier` is the first and `Later` the last.

## A day is not 24 hours

| Call | |
|---|---|
| `Add(zone, t, seconds, result)` | so many seconds later. 86400 seconds after 12:00 it can be 13:00 |
| `AddDays(zone, t, days, choice, result)` | the same clock time on another day |
| `AddMonths(zone, t, months, choice, result)` | the same clock time in another month. 31 January and one month is the last day of February |
| `StartOfDay(zone, date, t)` | the first moment at which the clocks show this date |
| `NextChange(zone, seconds, t)` | the next moment at which the offset or the abbreviation changes, or `NoChange` |

- From the second 02:30 of an autumn night, `AddDays` with 0 gives that same moment; with any other number `choice` alone decides,
  so the second one does not stay the second unless you say `Later`.
- If a number of days and a choice are exchanged, the call is refused with `InvalidRange`.
- For "every day at 02:30", add to the first date and not to the last result: after a night without 02:30 the result says 03:30, and
  counting on from there would keep it.
- `StartOfDay` gives 01:00 for a day on which the clocks jump from 00:00 to 01:00. It gives `Skipped` for a day that does not exist,
  such as 30 December 2011 in Samoa. If the clocks go back over midnight, it is the first of the two beginnings.

## Where a zone comes from

| Call | |
|---|---|
| `System.Open(name, zone)` | by its name. **The name may come from a stranger** |
| `System.OpenIn(folder, name, zone)` | the same in a folder of your own |
| `System.Here(zone)` | the zone in which this program runs |
| `System.Version(version)` | the version of the data, such as `2026f`, or `NoData` where the system does not say |
| `TimeZones.Load(data, zone)` | from the bytes of a file that you have read or deliver yourself |
| `TimeZones.FromRule(text, zone)` | from a rule such as `CET-1CEST,M3.5.0,M10.5.0/3`. The sign is the other way round: `-1` is an hour ahead of UTC |

A `Zone` is a plain value. Open it once and keep it. Assign it freely; there is nothing to close. It does not change when the files
of the system do: open it again to see that. `TimeZones` alone opens no file. `TimeZones.Internal` is the inside of `System` and may
change in any version.

`Open` looks in `TZDIR`, or else in `/usr/share/zoneinfo`. A name never becomes a path: `../../etc/passwd` is `InvalidName` before
anything is opened, and only a file that the folder lists is opened. Capitals count on every system. A Mac would open
`europe/copenhagen` too, and the same program would then fail on Linux, so it is `UnknownZone` on both.

`Here` reads the environment variable `TZ`, whose value comes from whoever started the program and so may be a path:

| `TZ` | Zone |
|---|---|
| not set | `/etc/localtime`, the setting of the computer |
| set and empty, or `:` | UTC |
| `Europe/Copenhagen` | this zone. If there is no such file, the text is read as a rule |
| `:Europe/Copenhagen` | this zone, and never a rule |
| `/home/me/zone`, `:/home/me/zone` | this file |
| `CET-1CEST,M3.5.0,M10.5.0/3` | this rule |
| `CET-1CEST` | `Unsupported`: it does not say when summer time begins |
| a name without a file, a file that is no zone, nonsense | a status that says which. Most programs use UTC in silence then |

`Here` remembers nothing. A program that runs for weeks sees a new setting when it calls `Here` again. The **name** of the
computer's zone is not known: the standard library cannot yet read where the link `/etc/localtime` points.

Where the system has no data, as on Windows and in small containers, the status is `NoData`. Deliver the files with your program and
use `OpenIn` or `Load`, or use `FromRule`.

## The data, and its terms

**This package holds no time zone data.** It reads what the system has, so an update of the system is enough when a country changes
its clocks. The data itself is the [Time Zone Database](https://www.iana.org/time-zones) of IANA, which is in the public domain. If
you deliver its files with your program, look at the terms of the package that you take them from. The files in the tests are made
by the tests.

## The past

**An old date can differ from what macOS shows**, before about 1912. This library follows the file of the zone, also before the
first change in it: there the clocks showed the mean time of the place, such as `LMT`. On 12,000 random moments from 1874 to 2099 in
300 zones macOS gave another time for 1,189, most of them before the first change of their zone, and in each case the file
says what this library says.

## The future, and what the data leaves out

After the last change in its table a file has a rule, and it is used up to the year 9999. It is today's law and no promise. So store
a time in the future as local time and name of the zone, not as a moment. If the file has no rule, times after the table are
`NoRule`.

There is no field for "summer time". The mark in the files depends on how the system built them: in Ireland one build calls the
summer the normal time, and another the winter. Compare offsets instead. For the same reason the check that the rule of a file
agrees with its table compares offset and abbreviation, and not that mark.

Files of a later version than RFC 9636 knows (4) are read by the rules of version 4, as that document wants. If their rule cannot be
understood, the table is still used, and times after it are `NoRule`.

`ToOffset` turns a `ZonedTime` into a `DateTime.OffsetDateTime`, to write it as RFC 3339. That has whole minutes, so an old offset
with seconds is `PrecisionLoss`.

## Statuses

Every call that can fail returns a status, `Ok` is 0, those that `DateTime` has too are the same numbers, and `Describe` says it in
a sentence. A failed call leaves its results as they were.

| Status | |
|---|---|
| `Skipped`, `Repeated` | the clocks jumped over this time or day, or showed it more than once |
| `InvalidDate`, `InvalidRange` | no such day or time; nanoseconds or a choice that do not exist, or a choice exchanged with a number of days |
| `Overflow` | the clocks would show a year outside 1 to 9999 |
| `NoRule`, `NoChange` | the data ends before this time; the clocks never change again |
| `InvalidName`, `UnknownZone` | cannot be a name; no zone of this name |
| `NoData`, `Unreadable`, `TooLarge` | no data in this place; the system refuses to read it; a file over 1 MiB, see `LIMITS.md` |
| `Corrupt`, `Unsupported` | not a zone, or damaged; leap seconds, or summer time without its dates |
| `Syntax`, `PrecisionLoss`, `NotSet` | not a rule; an offset with seconds; a zone that was never opened |

## Speed

| | Time for one call |
|---|---|
| `System.Open` | about 1 ms: it looks for the name in its folder, reads the file and checks it |
| `At` | 2 to 4 millionths of a second |
| `FromLocal` | about 3 millionths of a second |

**So open a zone once and keep the `Zone`**, and do not open it again for every time that you show. The times are from an Apple M1
with macOS.

`benchmarks/clocks` turns moments into local time and back, with `At` and `FromLocal`: 200,000 in a second of CPU time on the M1,
and 120,000 on an Intel Core i9-9980HK with Linux. The tests fail below 30,000. All with Oberon 1.2.0 and `-O`.

## How it is checked

- Files made in the tests, with every bit of a file turned and every length, and each status.
- `tests/zdump` compares every change of every zone from 1900 to 2100 with `zdump`, a program of the system with code of its own:
  `At` one second before each change, at it and between two; `FromLocal` around every skipped and repeated time with every choice;
  `StartOfDay` and `NextChange`.

  ```sh
  (cd /usr/share/zoneinfo/. && find -L . -type f | sed "s|^\./||" | sort | while read z; do
    head -c 4 "$z" | grep -q TZif && zdump -V -c 1900,2100 "$z"; done) > /tmp/zdump.txt
  oberon build . --member tests/zdump -o zdump-client && ./zdump-client /tmp/zdump.txt
  ```

Zones whose clocks never changed do not appear there. On a Mac leave out `America/Nuuk`, `America/Godthab` and
`America/Scoresbysund`, or compare them only up to 2037, with `-c 1900,2037` and `./zdump-client /tmp/zdump.txt 2037`: macOS does
not understand the time before midnight in their rule, `M3.5.0/-1`, and shows no summer time there after 2037. Linux does, and
agrees with this library.

27 mistakes were put into the code on purpose, one at a time, and the tests notice each of them. The tests were run on macOS
arm64 and Linux x86-64 with Oberon 1.2.0. `LIMITS.md` gives the reason for every number.

## Running the tests

```sh
git clone https://github.com/frogfishio/oberon-timezones.git
cd oberon-timezones
gritpack sync
oberon run --member tests
```

Exit status 0 means that every test passed. A failure names the line that failed.

## Licence

MIT, see [LICENSE](LICENSE). Depends only on `@oberon/datetime` and `@oberon/stdlib`.
