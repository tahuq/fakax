# tusev

tusev validates media types for alias watch and reports problems in a stable, sortable format.

Alias watch checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/fakax/releases) and [wiki](https://github.com/tahuq/fakax/wiki)

## The problem

Application/octet-stream is the safe default for unknown binary data. That alone justifies a check. Add the fact that type and subtype are case-insensitive, parameter values may not be.

## Setup

```sh
npm install github:tahuq/fakax
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx tusev sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N types |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Checks

- Parameters like charset are part of the media type and change its meaning.
- Multipart boundaries must not appear inside any part body.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- File extensions map to types differently across operating systems.

## Common questions

**Large inputs?**
It reads types incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

No automatic repair of broken types; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Application/octet-stream is the safe default for unknown binary data. Type and subtype are case-insensitive, parameter values may not be. Parameters like charset are part of the media type and change its meaning. Multipart boundaries must not appear inside any part body. Browsers sniff content and may ignore a declared type unless nosniff is set. File extensions map to types differently across operating systems.

## Example run

```
[WARN] tusev type=1 application/octet-stream is the safe default for unknown bin
[OK] tusev type=2 type and subtype are case-insensitive, parameter values may 
[OK] tusev type=3 parameters like charset are part of the media type and chang
[FIXABLE] tusev type=4 multipart boundaries must not appear inside any part body
[WARN] tusev type=5 browsers sniff content and may ignore a declared type unless
[WARN] tusev type=6 file extensions map to types differently across operating sy
[WARN] tusev type=7 application/octet-stream is the safe default for unknown bin
[WARN] tusev type=8 type and subtype are case-insensitive, parameter values may 
[FIXABLE] tusev type=9 parameters like charset are part of the media type and chang
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
