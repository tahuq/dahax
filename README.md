# dahax

A tiny Python checker: array values for INI and config files, readable in one sitting.

Array values checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about array values
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/dahax/releases) and [wiki](https://github.com/tahuq/dahax/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/dahax
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m dahax sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N settings |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## The problem

What goes wrong in practice: section names may or may not be case-sensitive; and separately, inline comments after a value are part of the value for some parsers.

## Checks

- Line continuation with leading whitespace is a Python configparser feature.
- Keys outside any section are accepted by some parsers and rejected by others.
- Repeated keys either override, append or raise, depending on the library.

## Common questions

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Section names may or may not be case-sensitive. Inline comments after a value are part of the value for some parsers. Line continuation with leading whitespace is a Python configparser feature. Keys outside any section are accepted by some parsers and rejected by others. Repeated keys either override, append or raise, depending on the library. There is no INI standard; every parser picks its own comment and escape rules.

## Example run

```
[WARN] dahax setting=1 section names may or may not be case-sensitive
[WARN] dahax setting=2 inline comments after a value are part of the value for some
[FIXABLE] dahax setting=3 line continuation with leading whitespace is a Python config
[OK] dahax setting=4 keys outside any section are accepted by some parsers and re
[WARN] dahax setting=5 repeated keys either override, append or raise, depending on
[FIXABLE] dahax setting=6 there is no INI standard; every parser picks its own comment
[WARN] dahax setting=7 section names may or may not be case-sensitive
[OK] dahax setting=8 inline comments after a value are part of the value for some
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
