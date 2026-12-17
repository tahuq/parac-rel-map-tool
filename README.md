# parac-rel-map-tool

parac-rel-map-tool exists because rel map on file paths kept going wrong in our scripts.

Rel map checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about rel map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/parac-rel-map-tool/releases) and [wiki](https://github.com/tahuq/parac-rel-map-tool/wiki)

## The problem

Edge cases drive this project. Example one: reserved names like CON and NUL cannot be files on Windows. Example two: case-insensitive file systems make Readme.md and README.md collide.

## Setup

```sh
pip install git+https://github.com/tahuq/parac-rel-map-tool
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m parac-rel-map-tool sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N paths |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Checks

- Windows accepts both slashes but some APIs only one.
- Path length limits differ between systems and APIs.
- Symlinks can make two different paths point to one file.
- Unicode file names may be stored in NFC or NFD depending on the OS.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Reserved names like CON and NUL cannot be files on Windows. Case-insensitive file systems make Readme.md and README.md collide. Windows accepts both slashes but some APIs only one. Path length limits differ between systems and APIs. Symlinks can make two different paths point to one file. Unicode file names may be stored in NFC or NFD depending on the OS.

## Example run

```
[OK] parac-rel-map-tool path=1 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] parac-rel-map-tool path=2 case-insensitive file systems make Readme.md and README.md c
[OK] parac-rel-map-tool path=3 Windows accepts both slashes but some APIs only one
[OK] parac-rel-map-tool path=4 path length limits differ between systems and APIs
[WARN] parac-rel-map-tool path=5 symlinks can make two different paths point to one file
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
