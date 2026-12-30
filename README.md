# wilep

Use wilep when you want interp diff on INI and config files to fail loudly in CI instead of quietly in production.

Interp diff checks for INI and config files (python, single file, no dependencies)

## Links

- [Releases](https://github.com/tahuq/fakax/releases) and [wiki](https://github.com/tahuq/fakax/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/fakax
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m wilep sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N settings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
