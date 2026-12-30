# saben

Use saben when you want ics diff on calendar files to fail loudly in CI instead of quietly in production.

Ics diff checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/fakax/releases) and [wiki](https://github.com/tahuq/fakax/wiki)

## Setup

```sh
npm install github:tahuq/fakax
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx saben sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |
| `--apply` | write fixes to a new file |

## The problem

Edge cases drive this project. Example one: all-day events use DATE values, not midnight date-times. Example two: VTIMEZONE blocks can disagree with the current IANA rules.

## Checks

- Recurrence rules with time zones expand differently across DST changes.
- Lines longer than 75 octets must be folded.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

All-day events use DATE values, not midnight date-times. VTIMEZONE blocks can disagree with the current IANA rules. Recurrence rules with time zones expand differently across DST changes. Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. UID collisions make clients merge unrelated events.

## Example run

```
[FIXABLE] saben event=1 all-day events use DATE values, not midnight date-times
[OK] saben event=2 VTIMEZONE blocks can disagree with the current IANA rules
[OK] saben event=3 recurrence rules with time zones expand differently across D
[FIXABLE] saben event=4 lines longer than 75 octets must be folded
[OK] saben event=5 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] saben event=6 UID collisions make clients merge unrelated events
[OK] saben event=7 all-day events use DATE values, not midnight date-times
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

saben only handles ics diff for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
