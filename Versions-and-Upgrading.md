## 0.2.0 (2026-10-30)

skill-tidy is folded in as a fourth skill, `tokenwright-catalog`, and `tw.py catalog` forwards to its `tidy.py`. `apply` now keeps its backup beside the file when the state folder is read-only. The known issues of 0.1.0 are still open.

Upgrading from 0.1.0: update the plugin. Nothing else changes.

Coming from skill-tidy: uninstall it, install tokenwright, then run this once so the parked-skills index points at the new script:

```sh
python tw.py catalog parked index
```

Parked skills and backups in `~/.skill-tidy` keep working. With both plugins installed side by side, the descriptions loaded in every session came to about 2,400 characters; tokenwright 0.2.0 alone loads about 1,920.

## 0.1.0 (2026-10-30)

The first release: the three skills, `tw.py` with six commands, and the two hooks, off by default. Nothing to upgrade from.

Known issues in 0.1.0:

- `score` counts a second whole read twice ([FAQ](FAQ#why-does-one-read-appear-twice-in-score)).
- `changed` reports one line more than a file with a final newline has.

The full list of changes is in the [CHANGELOG](https://github.com/m4bwav/tokenwright/blob/main/skills/tokenwright/CHANGELOG.md).
