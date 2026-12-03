# AGENTS.md

**Never modify `plugin/skills/` directly** — not even a typo fix. It is generated
by `./build.sh` from `src/` and committed only because the plugin installs from
`plugin/`. Edit `src/skills/<name>/` or `src/shared/`, run `./build.sh`, commit
`src/` and `plugin/` together. CI fails when `plugin/` differs from a fresh build.

Contributor notes (layout, build checks, evals, releasing): [.claude/CLAUDE.md](./.claude/CLAUDE.md).
