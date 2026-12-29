# vunir

A tiny Python checker: unc scan for file paths, readable in one sitting.

Unc scan checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/vunir/releases) and [wiki](https://github.com/tahuq/vunir/wiki)

## The problem

Edge cases drive this project. Example one: symlinks can make two different paths point to one file. Example two: reserved names like CON and NUL cannot be files on Windows.

## Setup

```sh
pip install git+https://github.com/tahuq/vunir
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m vunir sample.path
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
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |

## Checks

- Windows accepts both slashes but some APIs only one.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Case-insensitive file systems make Readme.md and README.md collide.
- Path length limits differ between systems and APIs.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Symlinks can make two different paths point to one file. Reserved names like CON and NUL cannot be files on Windows. Windows accepts both slashes but some APIs only one. Unicode file names may be stored in NFC or NFD depending on the OS. Case-insensitive file systems make Readme.md and README.md collide. Path length limits differ between systems and APIs.

## Example run

```
[OK] vunir path=1 symlinks can make two different paths point to one file
[FIXABLE] vunir path=2 reserved names like CON and NUL cannot be files on Windows
[WARN] vunir path=3 Windows accepts both slashes but some APIs only one
[WARN] vunir path=4 Unicode file names may be stored in NFC or NFD depending on 
[WARN] vunir path=5 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] vunir path=6 path length limits differ between systems and APIs
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

vunir only handles unc scan for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
