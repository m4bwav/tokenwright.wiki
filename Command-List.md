<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `tw.py` 0.4.41, printed from the tool's own help.

| command | what it does |
|---|---|
| [`changed`](#changed) | which files changed since the last snapshot; diff only |
| [`score`](#score) | rank token sinks in a transcript |
| [`media`](#media) | rank image, audio and big-output tokens across sessions by offload kind |
| [`repeats`](#repeats) | command sequences repeated across sessions |
| [`skill`](#skill) | token cost of a skill or plugin |
| [`estimate`](#estimate) | rough token count of files |
| [`startdocs`](#startdocs) | size the docs every session loads whole; flag ones near the Read spill limit |
| [`catalog`](#catalog) | skill catalog commands (tidy.py): lint, conflicts, budget, park... |
| [`hook`](#hook) | hook entry point (stdin JSON) |
| [`meter`](#meter) | tool output so far in a session, counted by the hook |
| [`note`](#note) | record why/how tokenwright was used and the tokens you think it saved |
| [`usage`](#usage) | roll up all transcripts by day, model, project or session |
| [`audit`](#audit) | did tokenwright pay across the last N sessions: cost, use, missed chances |
| [`results`](#results) | tool output per request by model and effort: growth, lines asked, a lower limit |
| [`crush`](#crush) | triage view of big JSON/log output; full copy saved to disk |

## changed

Which files changed since the last snapshot; diff only

<details><summary>Usage and options</summary>

```text
usage: tw.py changed [-h] [--snapshots SNAPSHOTS] [--context CONTEXT] [--quiet] [--dry-run]
                     paths [paths ...]

positional arguments:
  paths

options:
  -h, --help            show this help message and exit
  --snapshots SNAPSHOTS
                        snapshot dir (default .tokenwright/snapshots or $TOKENWRIGHT_SNAPSHOTS)
  --context CONTEXT     diff context lines
  --quiet               status lines only, no diff
  --dry-run             compare but do not update the snapshot
```

</details>

## score

Rank token sinks in a transcript

<details><summary>Usage and options</summary>

```text
usage: tw.py score [-h] [--top TOP] [--json] [--no-subagents] [--compare N] [--window N]
                   [--summary N]
                   [transcript]

positional arguments:
  transcript      JSONL path (default: newest under ~/.claude/projects)

options:
  -h, --help      show this help message and exit
  --top TOP
  --json
  --no-subagents  score the main transcript only
  --compare N     compare with the best of the newest N past sessions in the same project
  --window N      replay the session as if it compacted at N context tokens
  --summary N     tokens a compaction leaves above the first request, for --window (default 18000)
```

</details>

## media

Rank image, audio and big-output tokens across sessions by offload kind

<details><summary>Usage and options</summary>

```text
usage: tw.py media [-h] [--days DAYS] [--root ROOT] [--json]

options:
  -h, --help   show this help message and exit
  --days DAYS
  --root ROOT  transcript folder (default ~/.claude/projects)
  --json
```

</details>

## repeats

Command sequences repeated across sessions

<details><summary>Usage and options</summary>

```text
usage: tw.py repeats [-h] [--last LAST] [--min-len MIN_LEN] [--max-len MAX_LEN]
                     [--min-sessions MIN_SESSIONS] [--top TOP]
                     [transcripts ...]

positional arguments:
  transcripts

options:
  -h, --help            show this help message and exit
  --last LAST           with no paths, scan the newest N transcripts
  --min-len MIN_LEN
  --max-len MAX_LEN
  --min-sessions MIN_SESSIONS
  --top TOP
```

</details>

## skill

Token cost of a skill or plugin

<details><summary>Usage and options</summary>

```text
usage: tw.py skill [-h] [--json] dir

positional arguments:
  dir

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## estimate

Rough token count of files

<details><summary>Usage and options</summary>

```text
usage: tw.py estimate [-h] [--total-only] paths [paths ...]

positional arguments:
  paths

options:
  -h, --help    show this help message and exit
  --total-only
```

</details>

## startdocs

Size the docs every session loads whole; flag ones near the Read spill limit

<details><summary>Usage and options</summary>

```text
usage: tw.py startdocs [-h] [--root ROOT] [--warn WARN] [--strict] [--json] [paths ...]

positional arguments:
  paths

options:
  -h, --help   show this help message and exit
  --root ROOT
  --warn WARN
  --strict     exit 1 when any doc is flagged
  --json
```

</details>

## catalog

Skill catalog commands (tidy.py): lint, conflicts, budget, park...

<details><summary>Usage and options</summary>

```text
usage: tw.py catalog [-h] ...

positional arguments:
  args

options:
  -h, --help  show this help message and exit
```

</details>

## hook

Hook entry point (stdin JSON)

## meter

Tool output so far in a session, counted by the hook

<details><summary>Usage and options</summary>

```text
usage: tw.py meter [-h] [session]

positional arguments:
  session     session id (default: the most recent)

options:
  -h, --help  show this help message and exit
```

</details>

## note

Record why/how tokenwright was used and the tokens you think it saved

<details><summary>Usage and options</summary>

```text
usage: tw.py note [-h] [--saved SAVED] [--why WHY] [--how HOW]

options:
  -h, --help     show this help message and exit
  --saved SAVED  estimated tokens saved, e.g. 12000 or 12k
  --why WHY
  --how HOW
```

</details>

## usage

Roll up all transcripts by day, model, project or session

<details><summary>Usage and options</summary>

```text
usage: tw.py usage [-h] [--root ROOT] [--by {day,model,project,session}] [--days DAYS]
                   [--since SINCE] [--project PROJECT] [--top TOP] [--json]

options:
  -h, --help            show this help message and exit
  --root ROOT           transcript folder (default ~/.claude/projects)
  --by {day,model,project,session}
  --days DAYS           only the last N days
  --since SINCE         only calls on or after YYYY-MM-DD
  --project PROJECT     only project folders whose name contains this
  --top TOP             print at most N rows
  --json
```

</details>

## audit

Did tokenwright pay across the last N sessions: cost, use, missed chances

<details><summary>Usage and options</summary>

```text
usage: tw.py audit [-h] [--last LAST] [--root ROOT] [--parked PARKED] [--rows] [--json]

options:
  -h, --help       show this help message and exit
  --last LAST
  --root ROOT      transcript folder (default ~/.claude/projects)
  --parked PARKED  parked-line tokens kept out of each request (default: size PARKED.md)
  --rows           one line per session
  --json
```

</details>

## results

Tool output per request by model and effort: growth, lines asked, a lower limit

<details><summary>Usage and options</summary>

```text
usage: tw.py results [-h] [--days DAYS] [--by {model,version}] [--limit CHARS] [--top TOP]
                     [--root ROOT] [--json]

options:
  -h, --help            show this help message and exit
  --days DAYS           only the last N days (0: all; default 30)
  --by {model,version}  version: also split by the version of Claude Code
  --limit CHARS         inline limit for the kept-out column (default 10000)
  --top TOP             print at most N groups
  --root ROOT           transcript folder (default ~/.claude/projects)
  --json
```

</details>

## crush

Triage view of big JSON/log output; full copy saved to disk

<details><summary>Usage and options</summary>

```text
usage: tw.py crush [-h] [--keep-head KEEP_HEAD] [--keep-tail KEEP_TAIL] [--rare RARE] [--top TOP]
                   [--save SAVE] [--json]
                   [file]

positional arguments:
  file                  file to read (default stdin)

options:
  -h, --help            show this help message and exit
  --keep-head KEEP_HEAD
  --keep-tail KEEP_TAIL
  --rare RARE           a field value in at most this share of items is kept
  --top TOP             log templates to print
  --save SAVE           folder for the full copy (default: temp/tokenwright-crush)
  --json                JSON view even when the kept items fit a CSV table
```

</details>
