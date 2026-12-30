# fedeh

fedeh validates archives for tar report and reports problems in a stable, sortable format.

Tar report checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/fakax/releases) and [wiki](https://github.com/tahuq/fakax/wiki)

## The problem

Edge cases drive this project. Example one: timestamps in zip have two-second resolution and no time zone. Example two: tar stores Unix permissions and owners that zip usually does not.

## Quick start

```sh
python -m fedeh sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- The central directory at the end of a zip is the authoritative index.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- Entries with ../ in the name can write outside the target directory (zip slip).

## Setup

```sh
pip install git+https://github.com/tahuq/fakax
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken entrys; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Timestamps in zip have two-second resolution and no time zone. Tar stores Unix permissions and owners that zip usually does not. The central directory at the end of a zip is the authoritative index. ZIP file names have no fixed encoding unless the UTF-8 flag is set. Entries with ../ in the name can write outside the target directory (zip slip). A small archive can expand to a huge size (decompression bombs).

## Example run

```
[WARN] fedeh entry=1 timestamps in zip have two-second resolution and no time zon
[FIXABLE] fedeh entry=2 tar stores Unix permissions and owners that zip usually does
[WARN] fedeh entry=3 the central directory at the end of a zip is the authoritati
[FIXABLE] fedeh entry=4 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] fedeh entry=5 entries with ../ in the name can write outside the target di
[FIXABLE] fedeh entry=6 a small archive can expand to a huge size (decompression bom
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

fedeh only handles tar report for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
