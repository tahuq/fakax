# tuteg

Use tuteg when you want aud score on JSON Web Tokens to fail loudly in CI instead of quietly in production.

Aud score checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/fakax/releases) and [wiki](https://github.com/tahuq/fakax/wiki)

## The problem

Edge cases drive this project. Example one: clock skew between issuer and verifier needs a small leeway. Example two: base64url drops padding, so standard base64 decoders may fail.

## Quick start

```sh
python -m tuteg sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- Alg none must be rejected, or anyone can forge a token.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- The payload is only encoded, not encrypted, unless it is a JWE.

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
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Clock skew between issuer and verifier needs a small leeway. Base64url drops padding, so standard base64 decoders may fail. Exp, nbf and iat are seconds since the epoch, not milliseconds. Alg none must be rejected, or anyone can forge a token. HS256 and RS256 confusion lets a public key be used as an HMAC secret. The payload is only encoded, not encrypted, unless it is a JWE.

## Example run

```
[FIXABLE] tuteg token=1 clock skew between issuer and verifier needs a small leeway
[WARN] tuteg token=2 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] tuteg token=3 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] tuteg token=4 alg none must be rejected, or anyone can forge a token
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

tuteg only handles aud score for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest token that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
