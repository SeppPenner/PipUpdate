# Project rules for Claude

## What this is

PipUpdate is a tiny Python 3 script that upgrades every installed pip package. There is no package
and no build step. `README.md` is the user documentation.

- `pipUpdate.py`: the whole program, it walks `pkg_resources.working_set` and runs
  `pip install --upgrade <package>` for each entry.
- `requirements.txt` is empty, the script uses the standard library plus pip.

## Running it

```bash
python pipUpdate.py
```

## Known quirks

- **`pkg_resources` is deprecated** in recent setuptools. The script still works where it is present,
  a port to `importlib.metadata` is the obvious modernisation but has not been done, do not treat the
  deprecation warning as a build failure.
- **It upgrades everything unconditionally**, including pinned or system packages. That is the whole
  point of the script, keep it blunt.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.2.0 (2026-12-18)** : Short description.`
3. Commit that.
4. Tag the commit with the plain version number, no `v` prefix (`1.0.2`, `1.0.1`, ...). The existing
   tags are lightweight tags, create new ones the same way.
5. Push the commits and the tag.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
