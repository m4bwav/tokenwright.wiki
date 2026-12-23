tokenwright helps an AI coding agent spend fewer tokens on the same result. It is a plugin with four skills and two small command-line tools, `tw.py` and `tidy.py`.

Every token in an agent's context is sent again on each later turn. A file read early in a long session is paid for many times as cache reads, so the cheapest token is the one never loaded.

## What it ships

- **Three skills.** `tokenwright` holds the habits, the levers, a waste vocabulary and the procedure for turning a repeating job into a script. `tokenwright-skills` reviews a skill or plugin for token cost. `tokenwright-catalog` (formerly skill-tidy) lints and de-conflicts the whole skill catalog and parks rarely used skills. See [Skills](Skills).
- **`tw.py`.** One standard-library Python file with nine commands: `changed`, `score`, `repeats`, `skill`, `estimate`, `catalog`, `hook`, `meter` and `note`. `catalog` forwards to `tidy.py`. See [Commands](Commands).
- **Two hooks, off by default.** They warn about, or block, whole reads of large files and very large tool output. See [Hooks](Hooks).

## Where to start

- [Getting started](Getting-Started): install it and run your first command.
- [Commands](Commands): the `tw.py` commands in use, with real output.
- [Command list: tw.py](Command-List): every command of `tw.py` 0.4.42 with its options, from the tool's own help.
- [Command list: tidy.py](Command-List-Tidy): every command of `tidy.py` 0.4.42 with its options, from the tool's own help.
- [FAQ](FAQ): what the numbers mean and what they do not.

## Works with

Which other plugins pair with this one, and what each pair gives you: [Works with](Works-With).
