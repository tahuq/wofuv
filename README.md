# wofuv

wofuv validates XML documents for ws trim and reports problems in a stable, sortable format.

Ws trim checks for XML documents (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/wofuv/releases)
- [Wiki](https://github.com/tahuq/wofuv/wiki)

## Setup

```sh
npm install github:tahuq/wofuv
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx wofuv sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N elements |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## The problem

What goes wrong in practice: an XML declaration's encoding must match the actual bytes; and separately, attribute order is not significant, so canonical form needs sorting.

## Checks

- External entities can read local files if the parser resolves them (XXE).
- Whitespace between elements may or may not be significant.
- CDATA sections and escaped text are equivalent after parsing.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads elements incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

An XML declaration's encoding must match the actual bytes. Attribute order is not significant, so canonical form needs sorting. External entities can read local files if the parser resolves them (XXE). Whitespace between elements may or may not be significant. CDATA sections and escaped text are equivalent after parsing. Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Example run

```
[FIXABLE] wofuv element=1 an XML declaration's encoding must match the actual bytes
[OK] wofuv element=2 attribute order is not significant, so canonical form needs 
[OK] wofuv element=3 external entities can read local files if the parser resolve
[WARN] wofuv element=4 whitespace between elements may or may not be significant
[FIXABLE] wofuv element=5 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] wofuv element=6 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] wofuv element=7 an XML declaration's encoding must match the actual bytes
[OK] wofuv element=8 attribute order is not significant, so canonical form needs 
[WARN] wofuv element=9 external entities can read local files if the parser resolve
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
