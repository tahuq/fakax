# gilub

Use gilub when you want zip64 fix on archives to fail loudly in CI instead of quietly in production.

Zip64 fix checks for archives (python, single file, no dependencies)

## Links

- [Releases](https://github.com/tahuq/fakax/releases) and [wiki](https://github.com/tahuq/fakax/wiki)

## The problem

Edge cases drive this project. Example one: the central directory at the end of a zip is the authoritative index. Example two: a small archive can expand to a huge size (decompression bombs).

## Setup

```sh
pip install git+https://github.com/tahuq/fakax
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m gilub sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N entrys |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
