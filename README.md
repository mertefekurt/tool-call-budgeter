# tool-call-budgeter

Adds up calls, tokens, cost, and p95 latency for each tool an agent used.

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/tool-call-budgeter.git
cd tool-call-budgeter
python -m pip install .
```

## Example

```bash
tool-call-budgeter examples/tools.jsonl
```

```text
tool            calls           tokens          cost_usd        p95_ms          note
search          2               2300            0.0039          1240            latency target missed
browser         1               120             0.0002          410             within budget
```

## Details

- Records are JSONL with `tool`, `tokens`, `cost_usd`, and `latency_ms`.
- `--latency-target-ms` and `--cost-budget` set the limits used in the note column.
- Tools called more than five times are marked as cache candidates.
- `--json` prints machine-readable output.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
```

## License

[MIT](LICENSE)
