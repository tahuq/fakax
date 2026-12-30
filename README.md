# vufec

vufec validates HTML pages for alt summary and reports problems in a stable, sortable format.

Alt summary checks for HTML pages (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/tahuq/fakax/releases) and [wiki](https://github.com/tahuq/fakax/wiki)

## Quick start

```sh
npx vufec sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: relative links resolve against the base element when one is present; and separately, inline event handlers block a strict content security policy.

## Setup

```sh
npm install github:tahuq/fakax
```

Zero dependencies; requires Node 20 or newer.

## Checks

- The lang attribute affects hyphenation and screen reader voice.
- Browsers repair broken markup differently than strict parsers.
- A canonical link only helps when it points to a reachable page.
- Heading levels are often skipped, which hurts navigation for screen readers.
