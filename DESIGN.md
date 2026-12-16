# loqel design notes

These design notes explain why loqel keeps its stash age report sorted, small and free of runtime dependencies.

Goals: stash age for Git repositories, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Default branch names vary between main, master and others, so the parser treats that case explicitly.
