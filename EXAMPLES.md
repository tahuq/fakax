# gilub examples

Worked examples for gilub: each one shows a small input with a zip64 fix problem and the exact report it produces.

## Example 1

```
$ gilub sample1.txt
gilub: entry 1: warn (zip64 fix)
```

Exit status: 1.

## Example 2

```
$ gilub sample2.txt
gilub: entry 2: ok (zip64 fix)
```

Exit status: 0.

## Example 3

```
$ gilub sample3.txt
gilub: entry 3: warn (zip64 fix)
```

Exit status: 1.

