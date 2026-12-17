# fupaj

fupaj: point it at your color values, get a list of hue map findings, nothing more.

fupaj - hue map for color values, in Python


## Links

- [Releases](https://github.com/gomyx/fupaj/releases) and [wiki](https://github.com/gomyx/fupaj/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fupaj
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m fupaj sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Hex colors come in 3, 4, 6 and 8 digit forms. On top of that, alpha may be written as 0-1 or as a percentage.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Questions

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
fupaj [pass] color #1: hex colors come in 3, 4, 6 and 8 digit forms
fupaj [pass] color #2: alpha may be written as 0-1 or as a percentage
fupaj [note] color #3: WCAG contrast uses relative luminance, not perceived lightne
fupaj [repair] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
fupaj [repair] color #5: named CSS colors differ slightly from X11 names with the sam
fupaj [note] color #6: sRGB values are gamma-encoded, so averaging them darkens the
fupaj [repair] color #7: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

fupaj only handles hue map for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
