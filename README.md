# loqel

This repository holds loqel, a dependency-free Python helper that makes stash age on Git repositories predictable.

loqel: compact git utility for stash age (python)


## Links

- [Releases](https://github.com/fehoz/loqel/releases) and [wiki](https://github.com/fehoz/loqel/wiki)

## Why

Two details cause most bugs here. First, branch names can contain slashes, which look like paths. Second, merged branches are not always deleted on the remote.

## Usage

```sh
python -m loqel input.git
```

Or from code:

```python
from main import run

status = run(["--report", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Commit dates and author dates differ after a rebase.
- Shallow clones hide history that age checks depend on.
- Tags can be lightweight or annotated, with different metadata.
- Default branch names vary between main, master and others.

## Install

```sh
pip install git+https://github.com/fehoz/loqel
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Branch names can contain slashes, which look like paths. Merged branches are not always deleted on the remote. Commit dates and author dates differ after a rebase. Shallow clones hide history that age checks depend on. Tags can be lightweight or annotated, with different metadata. Default branch names vary between main, master and others.

## Example report

```
loqel: ref 1: warn - branch names can contain slashes, which look like paths
loqel: ref 2: ok - merged branches are not always deleted on the remote
loqel: ref 3: warn - commit dates and author dates differ after a rebase
loqel: ref 4: warn - shallow clones hide history that age checks depend on
loqel: ref 5: ok - tags can be lightweight or annotated, with different metadat
loqel: ref 6: ok - default branch names vary between main, master and others
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

loqel only handles stash age for Git repositories. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
