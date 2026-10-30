tokenwright helps an AI coding agent spend fewer tokens on the same result. It is a plugin with three skills and one small command-line tool, `tw.py`.

Every token in an agent's context is sent again on each later turn. A file read early in a long session is paid for many times as cache reads, so the cheapest token is the one never loaded.

## What it ships

- **Three skills.** `tokenwright` holds the habits, the levers and a waste vocabulary. `tokenwright-script` turns a repeating or solved job into a script. `tokenwright-skills` reviews a skill or plugin for token cost. See [Skills](Skills).
- **`tw.py`.** One standard-library Python file with six commands: `changed`, `score`, `repeats`, `skill`, `estimate` and `hook`. See [Commands](Commands).
- **Two hooks, off by default.** They warn about, or block, whole reads of large files and very large tool output. See [Hooks](Hooks).

## Where to start

- [Getting started](Getting-Started): install it and run your first command.
- [Commands](Commands): every `tw.py` command, with real output.
- [FAQ](FAQ): what the numbers mean and what they do not.
