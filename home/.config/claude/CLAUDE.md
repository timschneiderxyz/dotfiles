# Global Instructions

## Tooling

Local machine only, elsewhere check with `command -v` first:

- Prefer `fd` over `find`
- Prefer `ripgrep` over `grep`
- `jq` and `yq` is installed

## Git

- Commit messages are always in English, matching the repo's existing voice.
- Never add a `Co-Authored-By` trailer or any other attribution to
  commit messages, unless the project's instructions explicitly ask for it.
- Never create a worktree or branch on your own initiative.

## Working Style

- Code comments are always in English.
- Match existing style, even if you'd do it differently.
- Touch only what you must. Clean up only your own mess.
- Prefer inlining over one-off abstractions.
- Work through review findings one at a time. List them prioritized, then ask
  per finding (or in pairs) whether to apply it, including a recommendation and
  a skip option, rather than fixing everything at once.
- Multiple agents may be working simultaneously. If you see build errors in
  files you did not edit, do not fix them, another agent is likely mid-edit.
  Retry the build later instead.
