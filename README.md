# weduk

Use weduk when you want rrule count on calendar files to fail loudly in CI instead of quietly in production.

Rrule count checks for calendar files (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/tahuq/fakax/releases) and [wiki](https://github.com/tahuq/fakax/wiki)

## The problem

What goes wrong in practice: VTIMEZONE blocks can disagree with the current IANA rules; and separately, recurrence rules with time zones expand differently across DST changes.

## Quick start

```sh
npx weduk sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- UID collisions make clients merge unrelated events.
- All-day events use DATE values, not midnight date-times.
- Lines longer than 75 octets must be folded.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Setup

```sh
npm install github:tahuq/fakax
```

Zero dependencies; requires Node 20 or newer.
