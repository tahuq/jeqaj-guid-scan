# jeqaj-guid-scan

jeqaj-guid-scan validates UUIDs and IDs for guid scan and reports problems in a stable, sortable format.

Guid scan checks for UUIDs and IDs (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about guid scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/jeqaj-guid-scan/releases) and [wiki](https://github.com/tahuq/jeqaj-guid-scan/wiki)

## The problem

The nil UUID (all zeros) often slips through validation. That alone justifies a check. Add the fact that uppercase and lowercase hex forms denote the same UUID.

## Setup

```sh
npm install github:tahuq/jeqaj-guid-scan
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx jeqaj-guid-scan sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N identifiers |
| `--from-stdin` | take input on standard input |

## Checks

- Some systems store UUIDs with braces or without hyphens.
- Byte order of UUIDs differs in some Microsoft formats.
- ULIDs use Crockford base32 and sort lexically by time.
- UUID version 7 is time-ordered, version 4 is random.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

The nil UUID (all zeros) often slips through validation. Uppercase and lowercase hex forms denote the same UUID. Some systems store UUIDs with braces or without hyphens. Byte order of UUIDs differs in some Microsoft formats. ULIDs use Crockford base32 and sort lexically by time. UUID version 7 is time-ordered, version 4 is random.

## Example run

```
[WARN] jeqaj-guid-scan identifier=1 the nil UUID (all zeros) often slips through validation
[FIXABLE] jeqaj-guid-scan identifier=2 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] jeqaj-guid-scan identifier=3 some systems store UUIDs with braces or without hyphens
[OK] jeqaj-guid-scan identifier=4 byte order of UUIDs differs in some Microsoft formats
[WARN] jeqaj-guid-scan identifier=5 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] jeqaj-guid-scan identifier=6 UUID version 7 is time-ordered, version 4 is random
[WARN] jeqaj-guid-scan identifier=7 the nil UUID (all zeros) often slips through validation
[WARN] jeqaj-guid-scan identifier=8 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] jeqaj-guid-scan identifier=9 some systems store UUIDs with braces or without hyphens
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
