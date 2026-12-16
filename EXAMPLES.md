# jeqaj-guid-scan examples

Worked examples for jeqaj-guid-scan: each one shows a small input with a guid scan problem and the exact report it produces.

## Example 1

```
$ jeqaj-guid-scan sample1.txt
jeqaj-guid-scan: identifier 1: warn (guid scan)
```

Exit status: 1.

## Example 2

```
$ jeqaj-guid-scan sample2.txt
jeqaj-guid-scan: identifier 2: fix (guid scan)
```

Exit status: 1.

## Example 3

```
$ jeqaj-guid-scan sample3.txt
jeqaj-guid-scan: identifier 3: ok (guid scan)
```

Exit status: 0.

