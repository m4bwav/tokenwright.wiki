## Layout

- `skills/`: the three skills. `skills/tokenwright/scripts/tw.py` is the CLI.
- `hooks/hooks.json`: wires `tw.py hook`.
- `tests/`: unit tests on synthetic transcripts. Never commit a real one.
- `scripts/budget.py`: checks the plugin stays cheap.

## Checks

```sh
python -m unittest discover -s tests
python scripts/budget.py
```

CI runs the tests on Windows, macOS and Linux, and the budget on Linux. Each SKILL.md stays under 150 lines and each description under 700 characters; `budget.py` fails on red.

## Rules

`tw.py` stays one standard-library file for Python 3.9 or newer. Every change gets a test. A release bumps the version in every place at once; [AGENTS.md](https://github.com/m4bwav/tokenwright/blob/main/AGENTS.md) lists them.
