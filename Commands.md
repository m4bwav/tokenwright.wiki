Every command prints plain text and exits 0, except where noted. Token counts are estimates: characters divided by four.

## changed

Answers "did this file change since I last read it?" so the agent can skip a re-read, or read only the diff.

```sh
python tw.py changed notes.md
```

The first time, there is no snapshot yet:

```text
new       notes.md (3 lines, ~8 tokens): no snapshot yet; read it once
```

Run it again with no change:

```text
unchanged notes.md
all unchanged: skip the re-read
```

After the second line was changed to `TWO`:

```text
changed   notes.md (2 changed lines; diff ~26 tokens vs whole file ~8)
  @@ -1,3 +1,3 @@
   one
  -two
  +TWO
   three
```

A path that does not exist prints `missing   nope.md` and the command still exits 0.

Options:

- `--snapshots DIR`: where snapshots live. Default `.tokenwright/snapshots` in the current folder, or `$TOKENWRIGHT_SNAPSHOTS`.
- `--context N`: diff context lines.
- `--quiet`: status lines only, no diff.
- `--dry-run`: compare without updating the snapshot.

Details the help does not say:

- A file counts as unchanged when its size and modification time match the snapshot. If only the time moved, the content hash decides, and it prints `unchanged ... (touched, same content)`.
- Files over 2,000,000 bytes get a hash but no stored copy, so a later change says `changed ... (binary or no stored copy; read it)`. Binary files say the same.
- Every run updates the snapshot, unless `--dry-run`.
- For a tiny file the diff can cost more than the file, as above. Before 0.2.1 the line count was one too high for a file ending in a newline.

## score

Ranks the token sinks in a Claude Code session transcript (JSONL). With no path it reads the newest file under `~/.claude/projects`. Since 0.3.3 it also reads the session's subagent transcripts (`<session>/subagents/`), tags their sinks, and adds a usage line for them; `--no-subagents` scores the main transcript only. Since 0.3.4 it also reads a GitHub Copilot CLI session's `events.jsonl`.

Token figures are characters divided by 2.3 since 0.3.8, the rate measured on current models' tool output. Before, they were characters divided by 4, which showed every sink about 75% too small.

Example on a synthetic 5-turn transcript that read a 500-line file whole on turns 1 and 3:

```sh
python tw.py score session.jsonl
```

```text
transcript session.jsonl
turns 5, tool calls 2; input 50, cache read 5000, cache write 500, output 100 tokens
estimated avoidable ~3818 tokens entered context; carried on later turns as ~11454 cache-read tokens (billed at 0.1x input or less: 0.05x Opus and Sonnet 5.5, 0.025x Fable 5.x)
  whole-read             ~1909
  repeat read            ~1909
top sinks:
  ~  1909  #1    whole-read             Read src/app.py whole (500 lines)
          fix: search first (Grep -n with -C), then Read offset/limit; or readwright outline
  ~  1909  #2    repeat read            Read src/app.py again (2 reads)
          fix: keep the facts from the first read, or `tw.py changed` to skip unchanged files
```

The second read counts once, as a repeat read. Before 0.2.1 it was also listed as a whole read and counted twice.

The sinks it looks for:

| Kind | When |
|---|---|
| whole-read | the first `Read` of a file with no offset or limit returned 400 lines or more |
| repeat read | the same file read again |
| re-read after own edit | read again after the agent's own edit |
| shell-cat | `cat`, `type` or `Get-Content` printed a whole file |
| big-output | any other tool returned 20,000 characters or more |
| retry | a call failed again with the same input |
| poll | the same shell command ran a third time or more |
| debug-loop | three failed calls in a row to one tool (once per streak) |

"Carried" is each sink multiplied by the turns left after it. An image `Read` counts as about 1,600 tokens.

Options: `--top N` (how many sinks to list), `--json` (includes `waste_per_100_calls`), `--no-subagents`, `--compare N`.

`--compare N` (0.2.7) scores the newest N other transcripts in the same project folder, skips those with fewer than 10 tool calls, and adds one line: this session's estimated waste per 100 tool calls next to the best and the median of those sessions.

<!-- outputs: skip (taken from a real project's sessions with 0.2.7, which the verify script does not have; 0.3.8 and later print figures about 1.7 times larger) -->
```text
compare: ~6171 waste tokens per 100 calls; best of 16 past sessions here ~0 (2cd2f88d-....jsonl), median ~8449
```

## repeats

Finds shell command sequences that repeat across sessions: candidates for a script.

```sh
python tw.py repeats s0.jsonl s1.jsonl s2.jsonl --top 1
```

```text
3 transcripts scanned; 1 sequences repeat in >= 3 sessions

3 sessions, 3 steps -> script candidate (see tokenwright references/scripting.md):
    git status
    python -m unittest discover -s tests
    git push
```

Before comparing, it drops a leading `cd DIR &&`, and replaces quoted strings with `<s>`, numbers with `<n>` and paths with `<path>`. Only `Bash` and `PowerShell` calls count. With no paths, `--last N` scans the newest N transcripts. `--min-len`, `--max-len` and `--min-sessions` set the sequence lengths and how many sessions must share one.

## skill

Prices a skill, or every skill under a folder, in three parts.

```sh
python tw.py skill demo-skill
```

```text
skill                          always on-trigger  on-demand
demo                               17        50       1744
always = name + description, paid by every session where the skill is listed

savings, largest first:
  ~    0  demo: references/orphan.md (~1740 tokens) is never named in SKILL.md, so the agent cannot find it on demand: link it with when to read it, or delete it
```

It flags a description over 600 characters, a body over 500 lines, code blocks of 25 lines or more, 15 or more numbered steps with no `scripts/` folder, and files over 2,000 bytes that nothing links. `--json` prints the report as JSON.

## estimate

```sh
python tw.py estimate --total-only big.log notes.md
```

```text
   18269  total (~tokens)
```

A folder is walked recursively.

## catalog

Forwards everything after `catalog` to `skills/tokenwright-catalog/scripts/tidy.py`. Added in 0.2.0. Its commands: `scan`, `lint`, `conflicts`, `triggers`, `check`, `apply`, `sections`, `split`, `park`, `unpark`, `parked`, `budget`, `usage`, `offload`, `startup`, `harvest`, `version`. Each takes `--agent claude|codex|copilot|cursor|all`, `--project PATH` and `--json`.

With two user skills whose descriptions overlap:

```sh
python tw.py catalog conflicts
```

```text
1 pairs at TF-IDF cosine >= 0.45 among 2 listed skills (0.65+ near-duplicate)
0.63 feed-scan ~ radar-sweep
     shared words: feed, articl, databas, news, note, summarise, track, trend
     boundary for feed-scan: To sweep news feeds every morning for articles about databases, use radar-sweep.
     boundary for radar-sweep: To collect articles from news feeds about databases, use feed-scan.
```

```sh
python tw.py catalog lint
```

```text
WARN  ST019 feed-scan: description is 0.63 similar to radar-sweep and has no boundary clause; end with one short 'Not for <their job> (that is radar-sweep)'
WARN  ST019 radar-sweep: description is 0.63 similar to feed-scan and has no boundary clause; end with one short 'Not for <their job> (that is feed-scan)'
2 skills checked; 2 findings at warn or above
```

`budget` compares the skill listing with each agent's limit. For Claude Code the limit is 1% of the context window, in characters. Since 0.3.2 a positive whole number in `SLASH_COMMAND_TOOL_CHAR_BUDGET` replaces it. The variable is read from the environment, then from the `env` block of Claude Code's `settings.json`. The output names where the limit came from. With one user skill and the variable set to 30000:

```sh
python tw.py catalog budget
```

<!-- outputs: skip (run by hand against 0.3.2 with a one-skill config folder, token figure recomputed at 2.3 chars a token for 0.3.12; not in the saved verify output) -->
```text
1 skills listed, 67 chars (~30 tokens) of listing, window 200.0K
claude: budget 30.0K chars (SLASH_COMMAND_TOOL_CHAR_BUDGET) -> within (skillListingBudgetFraction 0.01 of the window; over it, least-used descriptions are dropped (names stay))
codex:  53 of 4.0K tokens -> within (2% of the window in tokens, or 8,000 chars when unknown; each line's file path counts; descriptions are shortened first, then skills omitted)
```

Without the variable the second line starts `claude: budget 2.0K chars (1% of the window)`. `--window N` sets the context window in tokens (default 200000).

`apply` writes a checked description and keeps a backup under `~/.skill-tidy/backups/`; when that folder cannot be written, the backup goes beside the file as `SKILL.md.bak-<time>`. The state folder keeps its skill-tidy name so parking lots made with skill-tidy keep working.

## meter

Added in 0.2.7. Prints the tool output the post hook has counted for a session, short enough for a status line. With no argument it reads the most recent session. It stays at `tw ~0k` unless `TOKENWRIGHT_HOOKS` is set, because only the hook counts.

```sh
python tw.py meter
```

<!-- outputs: skip (needs a session counted by the hook; a run with no counts printed tw ~0k) -->
```text
tw ~30k
```

The counts live in `tokenwright-meter/` under the system temp folder, one small JSON file per session; set `TOKENWRIGHT_METER_DIR` to move them.

## note

Added in 0.3.0. The agent runs it once, at the end of a session where tokenwright changed what it did. It records why, how and a rough guess of the tokens saved.

```sh
python tw.py note --saved 12k --why "log was 9,000 lines" --how "grep, then read 40 lines"
```

<!-- outputs: skip (run by hand against 0.3.12; not in the saved verify output) -->
```text
noted
```

It stores nothing and sends nothing. The command line stays in the session transcript, and a cost report can read it from there. All three options are optional. Since 0.3.3 `--saved` must be a token count such as `12000`, `12k` or `1.5m`; `--saved lots` exits 2 with an error. Skip the command when tokenwright did nothing.

## hook

The entry point for the plugin's hooks. It reads the hook event as JSON on stdin. See [Hooks](Hooks).
