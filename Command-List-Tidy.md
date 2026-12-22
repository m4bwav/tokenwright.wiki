<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `tidy.py` 0.4.40, printed from the tool's own help.

| command | what it does |
|---|---|
| [`scan`](#scan) | the catalog the agent loads |
| [`lint`](#lint) | rule check of descriptions |
| [`conflicts`](#conflicts) | similar pairs with shared words, the newer side and a boundary clause |
| [`triggers`](#triggers) | trigger phrases and key terms of one skill |
| [`check`](#check) | check a proposed description |
| [`apply`](#apply) | write a checked description |
| [`sections`](#sections) | body sections by size and kind; what could load on demand |
| [`split`](#split) | move one body section to a reference file read only when needed |
| [`park`](#park) | move a skill to the parking lot: unlisted, still findable through the index |
| [`unpark`](#unpark) | put a parked skill back where it was |
| [`parked`](#parked) | the parking lot: list \| index \| doctor \| suggest \| alias NAME PATH \| forget NAME \| find TASK |
| [`budget`](#budget) | listing size against each host's budget |
| [`usage`](#usage) | invocations per skill from transcripts |
| [`offload`](#offload) | never-used skills to name-only / off |
| [`startup`](#startup) | always-loaded instructions, memory and MCP settings |
| [`harvest`](#harvest) | missed and doubtful invocations as a rewrite brief |
| [`version`](#version) |  |

## scan

The catalog the agent loads

<details><summary>Usage and options</summary>

```text
usage: tidy.py scan [-h] [--agent {claude,codex,copilot,cursor,all}] [--project PROJECT] [--json]
                    [--threshold THRESHOLD]

options:
  -h, --help            show this help message and exit
  --agent {claude,codex,copilot,cursor,all}
  --project PROJECT     project root (default: cwd)
  --json
  --threshold THRESHOLD
                        similarity that counts as possibly confusable
```

</details>

## lint

Rule check of descriptions

<details><summary>Usage and options</summary>

```text
usage: tidy.py lint [-h] [--agent {claude,codex,copilot,cursor,all}] [--project PROJECT] [--json]
                    [--threshold THRESHOLD] [--min {info,warn,error}]
                    [skills ...]

positional arguments:
  skills

options:
  -h, --help            show this help message and exit
  --agent {claude,codex,copilot,cursor,all}
  --project PROJECT     project root (default: cwd)
  --json
  --threshold THRESHOLD
                        similarity that counts as possibly confusable
  --min {info,warn,error}
```

</details>

## conflicts

Similar pairs with shared words, the newer side and a boundary clause

<details><summary>Usage and options</summary>

```text
usage: tidy.py conflicts [-h] [--agent {claude,codex,copilot,cursor,all}] [--project PROJECT]
                         [--json] [--threshold THRESHOLD] [--heads] [--stability PAIRS_JSON]
                         [--scorer {overlap,idf}] [--together] [--days DAYS] [--min MIN]

options:
  -h, --help            show this help message and exit
  --agent {claude,codex,copilot,cursor,all}
  --project PROJECT     project root (default: cwd)
  --json
  --threshold THRESHOLD
                        similarity that counts as possibly confusable
  --heads               with --json, return {pairs, name_heads}
  --stability PAIRS_JSON
                        route each original and paraphrased prompt; report stable, correct, ties
  --scorer {overlap,idf}
                        with --stability: word share, or IDF-weighted share
  --together            skills of different plugins that were loaded into one context, from Claude
                        Code transcripts
  --days DAYS           with --together: how far back
  --min MIN             with --together: contexts a pair must share
```

</details>

## triggers

Trigger phrases and key terms of one skill

<details><summary>Usage and options</summary>

```text
usage: tidy.py triggers [-h] [--agent {claude,codex,copilot,cursor,all}] [--project PROJECT]
                        [--json] [--threshold THRESHOLD]
                        skill

positional arguments:
  skill

options:
  -h, --help            show this help message and exit
  --agent {claude,codex,copilot,cursor,all}
  --project PROJECT     project root (default: cwd)
  --json
  --threshold THRESHOLD
                        similarity that counts as possibly confusable
```

</details>

## check

Check a proposed description

<details><summary>Usage and options</summary>

```text
usage: tidy.py check [-h] [--agent {claude,codex,copilot,cursor,all}] [--project PROJECT] [--json]
                     [--threshold THRESHOLD] [--new NEW] [--desc DESC]
                     skill

positional arguments:
  skill

options:
  -h, --help            show this help message and exit
  --agent {claude,codex,copilot,cursor,all}
  --project PROJECT     project root (default: cwd)
  --json
  --threshold THRESHOLD
                        similarity that counts as possibly confusable
  --new NEW             file holding the new description
  --desc DESC           the new description text
```

</details>

## apply

Write a checked description

<details><summary>Usage and options</summary>

```text
usage: tidy.py apply [-h] [--agent {claude,codex,copilot,cursor,all}] [--project PROJECT] [--json]
                     [--threshold THRESHOLD] [--new NEW] [--desc DESC] [--force]
                     skill

positional arguments:
  skill

options:
  -h, --help            show this help message and exit
  --agent {claude,codex,copilot,cursor,all}
  --project PROJECT     project root (default: cwd)
  --json
  --threshold THRESHOLD
                        similarity that counts as possibly confusable
  --new NEW             file holding the new description
  --desc DESC           the new description text
  --force
```

</details>

## sections

Body sections by size and kind; what could load on demand

<details><summary>Usage and options</summary>

```text
usage: tidy.py sections [-h] [--agent {claude,codex,copilot,cursor,all}] [--project PROJECT]
                        [--json] [--threshold THRESHOLD] [--min-tokens MIN_TOKENS]
                        skill

positional arguments:
  skill

options:
  -h, --help            show this help message and exit
  --agent {claude,codex,copilot,cursor,all}
  --project PROJECT     project root (default: cwd)
  --json
  --threshold THRESHOLD
                        similarity that counts as possibly confusable
  --min-tokens MIN_TOKENS
```

</details>

## split

Move one body section to a reference file read only when needed

<details><summary>Usage and options</summary>

```text
usage: tidy.py split [-h] [--agent {claude,codex,copilot,cursor,all}] [--project PROJECT] [--json]
                     [--threshold THRESHOLD] --section SECTION [--to TO] [--when WHEN]
                     skill

positional arguments:
  skill

options:
  -h, --help            show this help message and exit
  --agent {claude,codex,copilot,cursor,all}
  --project PROJECT     project root (default: cwd)
  --json
  --threshold THRESHOLD
                        similarity that counts as possibly confusable
  --section SECTION     the heading text of the section to move
  --to TO               relative target (default references/<heading-slug>.md)
  --when WHEN           which tasks need it: becomes 'Read <file> when <this>.'
```

</details>

## park

Move a skill to the parking lot: unlisted, still findable through the index

<details><summary>Usage and options</summary>

```text
usage: tidy.py park [-h] [--agent {claude,codex,copilot,cursor,all}] [--project PROJECT] [--json]
                    [--threshold THRESHOLD] [--scope {user,project}] [--group GROUP] [--line LINE]
                    [--soft] [--plugin PLUGIN]
                    [name]

positional arguments:
  name

options:
  -h, --help            show this help message and exit
  --agent {claude,codex,copilot,cursor,all}
  --project PROJECT     project root (default: cwd)
  --json
  --threshold THRESHOLD
                        similarity that counts as possibly confusable
  --scope {user,project}
  --group GROUP         index group (default: the name's first word)
  --line LINE           the index line (default: the description's 'Use when' clause)
  --soft                Claude Code only: skillOverrides off, folder stays
  --plugin PLUGIN       disable this Claude Code plugin and index its skills
```

</details>

## unpark

Put a parked skill back where it was

<details><summary>Usage and options</summary>

```text
usage: tidy.py unpark [-h] [--agent {claude,codex,copilot,cursor,all}] [--project PROJECT]
                      [--json] [--threshold THRESHOLD] [--scope {user,project}]
                      name

positional arguments:
  name

options:
  -h, --help            show this help message and exit
  --agent {claude,codex,copilot,cursor,all}
  --project PROJECT     project root (default: cwd)
  --json
  --threshold THRESHOLD
                        similarity that counts as possibly confusable
  --scope {user,project}
```

</details>

## parked

The parking lot: list \| index \| doctor \| suggest \| alias NAME PATH \| forget NAME \| find TASK

<details><summary>Usage and options</summary>

```text
usage: tidy.py parked [-h] [--agent {claude,codex,copilot,cursor,all}] [--project PROJECT]
                      [--json] [--threshold THRESHOLD] [--top TOP] [--scope {user,project}]
                      [--days DAYS]
                      [{list,index,doctor,suggest,alias,forget,find}] [args ...]

positional arguments:
  {list,index,doctor,suggest,alias,forget,find}
  args                  alias: NAME PATH, a link unpark should recreate; find: task words

options:
  -h, --help            show this help message and exit
  --agent {claude,codex,copilot,cursor,all}
  --project PROJECT     project root (default: cwd)
  --json
  --threshold THRESHOLD
                        similarity that counts as possibly confusable
  --top TOP             find: lines to print
  --scope {user,project}
  --days DAYS
```

</details>

## budget

Listing size against each host's budget

<details><summary>Usage and options</summary>

```text
usage: tidy.py budget [-h] [--agent {claude,codex,copilot,cursor,all}] [--project PROJECT]
                      [--json] [--threshold THRESHOLD] [--window WINDOW]

options:
  -h, --help            show this help message and exit
  --agent {claude,codex,copilot,cursor,all}
  --project PROJECT     project root (default: cwd)
  --json
  --threshold THRESHOLD
                        similarity that counts as possibly confusable
  --window WINDOW       model context window in tokens (default 200000)
```

</details>

## usage

Invocations per skill from transcripts

<details><summary>Usage and options</summary>

```text
usage: tidy.py usage [-h] [--agent {claude,codex,copilot,cursor,all}] [--project PROJECT] [--json]
                     [--threshold THRESHOLD] [--days DAYS]

options:
  -h, --help            show this help message and exit
  --agent {claude,codex,copilot,cursor,all}
  --project PROJECT     project root (default: cwd)
  --json
  --threshold THRESHOLD
                        similarity that counts as possibly confusable
  --days DAYS
```

</details>

## offload

Never-used skills to name-only / off

<details><summary>Usage and options</summary>

```text
usage: tidy.py offload [-h] [--agent {claude,codex,copilot,cursor,all}] [--project PROJECT]
                       [--json] [--threshold THRESHOLD] [--days DAYS] [--write]

options:
  -h, --help            show this help message and exit
  --agent {claude,codex,copilot,cursor,all}
  --project PROJECT     project root (default: cwd)
  --json
  --threshold THRESHOLD
                        similarity that counts as possibly confusable
  --days DAYS
  --write
```

</details>

## startup

Always-loaded instructions, memory and MCP settings

<details><summary>Usage and options</summary>

```text
usage: tidy.py startup [-h] [--agent {claude,codex,copilot,cursor,all}] [--project PROJECT]
                       [--json] [--threshold THRESHOLD] [--reasons]

options:
  -h, --help            show this help message and exit
  --agent {claude,codex,copilot,cursor,all}
  --project PROJECT     project root (default: cwd)
  --json
  --threshold THRESHOLD
                        similarity that counts as possibly confusable
  --reasons             count rule lines carrying a reason (Since date, arXiv, L-/R- id, because,
                        why:) and list the reasonless, oldest first
```

</details>

## harvest

Missed and doubtful invocations as a rewrite brief

<details><summary>Usage and options</summary>

```text
usage: tidy.py harvest [-h] [--agent {claude,codex,copilot,cursor,all}] [--project PROJECT]
                       [--json] [--threshold THRESHOLD] [--days DAYS]
                       name

positional arguments:
  name

options:
  -h, --help            show this help message and exit
  --agent {claude,codex,copilot,cursor,all}
  --project PROJECT     project root (default: cwd)
  --json
  --threshold THRESHOLD
                        similarity that counts as possibly confusable
  --days DAYS
```

</details>

## version

<details><summary>Usage and options</summary>

```text
usage: tidy.py version [-h]

options:
  -h, --help  show this help message and exit
```

</details>
