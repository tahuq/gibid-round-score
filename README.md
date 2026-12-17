# gibid-round-score

gibid-round-score validates monetary amounts for round score and reports problems in a stable, sortable format.

Round score checks for monetary amounts (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about round score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/gibid-round-score/releases) and [wiki](https://github.com/tahuq/gibid-round-score/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/gibid-round-score
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m gibid-round-score sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N amounts |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## The problem

What goes wrong in practice: floating-point arithmetic cannot represent most decimal cents exactly; and separately, splitting an amount three ways must place the leftover cent somewhere.

## Checks

- ISO 4217 codes change when currencies are redenominated.
- Currencies have different minor units: JPY has none, KWD has three.
- Rounding rules (half-even vs half-up) change totals.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Floating-point arithmetic cannot represent most decimal cents exactly. Splitting an amount three ways must place the leftover cent somewhere. ISO 4217 codes change when currencies are redenominated. Currencies have different minor units: JPY has none, KWD has three. Rounding rules (half-even vs half-up) change totals. A symbol like $ is shared by many currencies.

## Example run

```
[FIXABLE] gibid-round-score amount=1 floating-point arithmetic cannot represent most decimal cent
[WARN] gibid-round-score amount=2 splitting an amount three ways must place the leftover cent 
[FIXABLE] gibid-round-score amount=3 ISO 4217 codes change when currencies are redenominated
[OK] gibid-round-score amount=4 currencies have different minor units: JPY has none, KWD has
[WARN] gibid-round-score amount=5 rounding rules (half-even vs half-up) change totals
[OK] gibid-round-score amount=6 a symbol like $ is shared by many currencies
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
