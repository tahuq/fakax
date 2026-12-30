# saben examples

Worked examples for saben: each one shows a small input with a ics diff problem and the exact report it produces.

## Example 1

```
$ saben sample1.txt
saben: event 1: ok (ics diff)
```

Exit status: 0.

## Example 2

```
$ saben sample2.txt
saben: event 2: fix (ics diff)
```

Exit status: 1.

## Example 3

```
$ saben sample3.txt
saben: event 3: warn (ics diff)
```

Exit status: 1.

