# jacit

Want to examine cookie attributes in web traffic while skipping heavyweight libraries? A single-purpose Python program, jacit, takes care of it.

jacit: little Python helper that checks HTTP cookie settings


## Documentation

- [Instructions](./USAGE.md) - running it, switches, status codes
- [Architecture notes](./DESIGN.md) - boundaries and output shape
- [Questions](./FAQ.md) - on cookie attributes
- [History of changes](./CHANGELOG.md) - each release
- [Demo files](./EXAMPLES.md) - inputs next to results
- [Packaged builds](../../releases) plus [wiki notes](../../wiki)

## Why

Two details cause most bugs here. First, a 304 response carries no body, so validators matter. Second, a CORS preflight is only sent for non-simple methods or headers.

## Usage

```sh
python -m jacit input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 4 on bad input.

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- When the permitted origin varies per caller, the response must say Vary: Origin.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Whether a redirect preserves the verb is decided by its numeric code.

## Install

```sh
pip install git+https://github.com/fehoz/jacit
```

Running it pulls in nothing extra. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--report json` | one JSON record per line for each finding |
| `--stdin` | consume piped text instead of a path |

## Caveats

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Revalidation replies with status 304 are bodiless, which is why ETags count. Preflighting happens for unusual verbs or custom headers only. Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request. Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code.

## Example report

```
jacit: request 1: warn - a 304 response carries no body, so validators matter
jacit: request 2: fix - a CORS preflight is only sent for non-simple methods or head
jacit: request 3: fix - header names are case-insensitive but some proxies still man
jacit: request 4: warn - Vary: Origin is needed when the allowed origin depends on th
jacit: request 5: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
jacit: request 6: ok - redirects drop or keep the method depending on the status co
```

## How it is checked

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Repairs come with a fixture plus its intended output.

## Guiding rules

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Releases so far

- 0.1.0: the debut.
