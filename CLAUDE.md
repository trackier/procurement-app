# CLAUDE.md

Guidance for Claude Code (claude.ai/code) when working in this repository.

## Coding guidelines

Follow `.claude/skills/coding-guidelines/SKILL.md` for every code change in this repo:

1. **Think before coding**: state assumptions, ask when something is unclear, surface tradeoffs.
2. **Simplicity first**: write the minimum code that solves the problem. Nothing speculative.
3. **Surgical changes**: touch only what the task needs and match the existing style.
4. **Goal-driven execution**: define how success is verified (tests, checks), then loop until it passes.

## Team kit
The `trk` plugin from `trackier/claude-kit` is enabled for this repo (`.claude/settings.json`). Install it once:
`claude plugin install trk@claude-kit --scope project`. It adds a guard against destructive commands and secret
reads, a proof-before-done check, the shared engineering notes, a review of each PR you open (on your own Claude
login) and the `trk-verify`, `trk-notes`, `trk-pr`, `trk-review` skills.
