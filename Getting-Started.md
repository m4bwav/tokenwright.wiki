New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python). Nothing else is needed.
2. The plugin, as in [Install](#install-in-claude-code) below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install in Claude Code

<!-- snippets: skip (install commands change the user's Claude Code setup) -->
```sh
claude plugin marketplace add m4bwav/tokenwright
claude plugin install tokenwright@tokenwright
```

The skills then load when a task matches them, for example "why did that cost so much" or "this skill is too big".

## Other agents

Copilot, Codex, Cursor and Gemini CLI read the same skill folders. Copy or link each folder under `skills/` into the agent's skills directory. Not tested on those agents by this wiki.

## Run tw.py

`tw.py` needs Python 3.9 or newer and nothing else. It sits at `skills/tokenwright/scripts/tw.py`.

```sh
python tw.py --version
```

```text
0.4.0
```

Try `estimate` before you load a big file:

```sh
python tw.py estimate big.log notes.md
```

```text
   18261  big.log
       8  notes.md
   18269  total (~tokens)
```

The count is characters divided by four. It ranks costs; it is not a bill.

## Next

- [Commands](Commands) for the other commands.
- [Hooks](Hooks) to turn on the warnings.
