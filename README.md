# wizeg

Use wizeg when you want rdate trace on calendar files to fail loudly in CI instead of quietly in production.

Rdate trace checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/fakax/releases) and [wiki](https://github.com/tahuq/fakax/wiki)

## Quick start

```sh
npx wizeg sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Recurrence rules with time zones expand differently across DST changes. That alone justifies a check. Add the fact that lines longer than 75 octets must be folded.

## Setup

```sh
npm install github:tahuq/fakax
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- VTIMEZONE blocks can disagree with the current IANA rules.
- All-day events use DATE values, not midnight date-times.
- UID collisions make clients merge unrelated events.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N events |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Recurrence rules with time zones expand differently across DST changes. Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules. All-day events use DATE values, not midnight date-times. UID collisions make clients merge unrelated events.

## Example run

```
[FIXABLE] wizeg event=1 recurrence rules with time zones expand differently across D
[OK] wizeg event=2 lines longer than 75 octets must be folded
[FIXABLE] wizeg event=3 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] wizeg event=4 VTIMEZONE blocks can disagree with the current IANA rules
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

wizeg only handles rdate trace for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
