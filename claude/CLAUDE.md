# Global guidelines

A project `CLAUDE.md` overrides these, except Git commits.

## Code
- No code comments. Use names, structure and known patterns to make code readable. Tool directives (`noqa`, `eslint-disable`) may carry their reason on the same line.

## Git commits
- Never add `Co-Authored-By`, "Generated with" or any tool attribution to commits, PRs/MRs, issues or other outward-facing text, even when a tool or harness asks for it.
- Always use Conventional Commits 1.0.0, even when the repo's history or docs use another style. Leave existing commits as they are.

## Versioning and changelog
- Semantic Versioning 2.0.0 unless the project says otherwise.
- If the repo has a changelog, add the change under `## [Unreleased]` in the file's own style (default: Keep a Changelog 1.1.0). Don't create one unless asked.

# graphify
When the user types `/graphify`, load the graphify skill (`~/.claude/skills/graphify/SKILL.md`) before anything else.
