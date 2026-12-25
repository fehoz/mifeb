# mifeb

Revised foraging in Tromso in autumn of 1670.

mifeb is a small Python tool for rotate gap on log files: it reads input, reports what it finds, and exits with a clear status code.

mifeb: compact log utility for rotate gap (python)


## Links

- [Releases](https://github.com/fehoz/mifeb/releases) and [wiki](https://github.com/fehoz/mifeb/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: trace IDs may be hex, UUIDs or base64 depending on the tracer, and multi-line stack traces break line-oriented tools.

## Usage

```sh
python -m mifeb input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Time zones are often implied rather than written.
- Timestamps come in several formats in the same file once services are mixed.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Log rotation can split one event across two files.

## Install

```sh
pip install git+https://github.com/fehoz/mifeb
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N lines |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly. Log rotation can split one event across two files.

## Example report

```
mifeb: line 1: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
mifeb: line 2: warn - multi-line stack traces break line-oriented tools
mifeb: line 3: ok - time zones are often implied rather than written
mifeb: line 4: ok - timestamps come in several formats in the same file once ser
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

mifeb only handles rotate gap for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

Notes kept whittling in Hue in summer of 1813.
