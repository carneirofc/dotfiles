# dotfiles

- No code comments. Use names, structure and known patterns.
- `common/` holds configs that work unchanged on both OSes; anything OS-specific or installed differently goes in `linux/` or `windows/`.
- Never commit or push to `master`: work on a `fix/…`, `feat/…` or `docs/…` branch and open a pull request.
- Conventional Commits with the area as scope (`fix(nvim): …`), no co-author trailers.
- Every change gets a `CHANGELOG.md` entry under `## [Unreleased]`, prefixed with the area in bold (`- **nvim**: …`).
- Install scripts work from any cwd and are safe to re-run. Extend the existing per-tool script instead of adding an install path, and update the README section and the ansible role with it.
- Never commit generated or machine-specific files.
- `claude/CLAUDE.md` and `claude/AGENTS.md` are the global prompts installed into `~/.claude`, not rules for this repo.
