# Git hooks

`commit-msg` checks the first line of every commit message.

## Format

```
<type>(<areas>): <short description>
```

- **type**: `feat` (new circuit, part or function), `fix` (error correction), `docs` (documentation only), `prod` (production files, revision tag), `chore` (everything else: cleanup, renames).
- **areas** (optional, comma separated): `sch`, `pcb`, `lib`, `prod`, `doc`.
- The first line must be at most 72 characters. The following lines are free.
- Messages created by git (`Merge`, `Revert`, `fixup!`, `squash!`) are accepted.

Examples:

```
feat(sch): add reverse polarity protection on 24V rail
fix(sch,pcb): swap CAN+ and CAN- on J2
fix: wrong value of R12
prod: generate gerber and drill files for v1.0
```

## Enable (once for each clone)

```
git config core.hooksPath hooks
```

On Linux and macOS the file must also be executable:

```
chmod +x hooks/commit-msg
```

## Disable

For all commits of this clone:

```
git config --unset core.hooksPath
```

For one commit only:

```
git commit --no-verify
```

Use `--no-verify` only in exceptional cases (for example a commit that must be created by a tool).
