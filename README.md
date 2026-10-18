# Tool Call Budgeter

![Tool Call Budgeter cover](assets/readme-cover.svg)

Summarize agent tool-call latency, token, and cost budgets.

`Python`

## Start here

```bash
git clone https://github.com/mertefekurt/tool-call-budgeter.git
cd tool-call-budgeter
python -m pip install -e ".[dev]"
tool-call-budgeter examples/tools.jsonl --latency-target-ms 1200 --cost-budget 0.10
```

## Repository

[Open the source on GitHub →](https://github.com/mertefekurt/tool-call-budgeter)

[MIT License](LICENSE)
