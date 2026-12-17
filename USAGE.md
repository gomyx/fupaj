# Using fupaj

This usage guide shows how to run fupaj on color values, from a one-off hue map check to a step in a CI job.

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
