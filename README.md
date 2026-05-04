# Claude Code Skills

A personal collection of [Claude Code](https://docs.claude.com/en/docs/claude-code/skills) skills — reusable prompt-driven workflows that the agent loads on demand.

Drop the contents of this repo into `~/.claude/skills/` (or symlink it) and Claude Code will pick them up automatically.

## Layout

Each top-level directory is a single skill. The skill is described by its `SKILL.md`, which carries YAML frontmatter (`name`, `description`, optional `triggers`) followed by the instructions Claude reads when the skill activates.

```
<skill-name>/
└── SKILL.md
```

## Skills

### Engineering workflow
- `api-and-interface-design` — design stable APIs and module boundaries
- `code-review-and-quality` — multi-axis review before merging
- `code-simplification` — refactor for clarity without changing behavior
- `debugging-and-error-recovery` — systematic root-cause debugging
- `deprecation-and-migration` — retire old systems and migrate users
- `documentation-and-adrs` — record architectural decisions
- `git-workflow-and-versioning` — commits, branching, conflict strategy
- `incremental-implementation` — ship multi-file changes in safe steps
- `performance-optimization` — profile and tune Core Web Vitals / load
- `planning-and-task-breakdown` — turn specs into ordered tasks
- `security-and-hardening` — harden against OWASP-class vulnerabilities
- `shipping-and-launch` — pre-launch checklist, monitoring, rollback
- `source-driven-development` — ground decisions in official docs
- `spec-driven-development` — write specs before code
- `test-driven-development` — drive features and fixes from tests

### Surfaces & integration
- `browser-testing-with-devtools` — DOM/console/network checks via Chrome DevTools MCP
- `ci-cd-and-automation` — pipelines, quality gates, deploy strategies
- `frontend-ui-engineering` — production-quality component work
- `windows-dev-setup` — bootstrap a Windows dev box (winget/scoop/choco)
- `wsl-setup` — install, configure, and troubleshoot WSL2

### Meta
- `context-engineering` — tune rules files and per-session context
- `idea-refine` — iterative divergent/convergent ideation
- `omc-reference` — oh-my-claudecode agent catalog & routing reference
- `using-agent-skills` — meta-skill for discovering which skill to invoke

## Adding a skill

1. Create `<skill-name>/SKILL.md`.
2. Start the file with frontmatter:
   ```yaml
   ---
   name: skill-name
   description: One sentence on when to invoke it.
   ---
   ```
3. Write the instructions Claude should follow when the skill activates.

## License

MIT — see `LICENSE`.
