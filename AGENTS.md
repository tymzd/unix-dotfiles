# Repository Guidelines

This is a personal Arch Linux dotfiles repository managed with GNU Stow (`home-config/` for `$HOME`, `root-config/` for `/`).

## Git Commit Standards

Follow **Conventional Commits** combined with standard Git commit best practices:

### Format

```text
<type>(<scope>): <summary>

[optional body]
```

- **Types**:
  - `feat`: new configuration, script, alias, keybind, or capability
  - `fix`: bug fix or resolving a conflict/regression
  - `chore`: maintenance, tracking/ignoring files, package lists, theme tweaks, housekeeping
  - `docs`: documentation updates (e.g., `README.md`, `AGENTS.md`)
  - `refactor`: restructuring scripts or configs without changing behavior
- **Scope**: lowercase name of the tool, app, or component being changed (e.g., `git`, `zsh`, `hyprland`, `vscode`, `vim`, `tmux`, `obsidian`, `systemd`, `kitty`). Omit the scope if a change is repo-wide.

### Rules

- **Commit every requested change**: always create a git commit for every requested change once edits are complete (unless explicitly asked not to).
- **Imperative mood**: write the summary as a command (e.g., `add`, `fix`, `skip`, `use`), not past tense (`added`) or third person (`fixes`).
- **Concise subject line**: target 50–72 characters, start lowercase after the colon, and omit a trailing period.
- **Optional body**: separate from the subject with a blank line and explain *why* rather than *how* when the motivation is non-obvious. Skip the body for straightforward single-line changes.
- **Atomic commits**: keep each commit focused on one logical change. Split unrelated edits across different tools or topics into separate commits instead of bundling them together.

### Examples

```text
feat(git): add syncall alias to rebase local branches onto origin/main
fix(hyprland): resolve group and resize keybind conflict
chore(vscode): use Default High Contrast as dark theme
docs: add AGENTS.md with git commit standards
```
