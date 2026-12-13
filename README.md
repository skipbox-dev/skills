# Skipbox Skills

A skill that teaches AI coding agents how to move GitHub Actions jobs to [Skipbox](https://skipbox.dev): cheap, fast GitHub Actions runners, unlimited for a flat monthly price.

Ask your agent to "make our GitHub Actions cheaper" or "move CI to Skipbox", and it finds the jobs worth moving, changes their `runs-on` line, adds the setup steps the job needs, and opens a pull request. Install the GitHub App and review the workflow changes before merging.

## Estimate the monthly cost

[Compare monthly plans for your job matrix](https://skipbox.dev/guides/skipbox-pricing-matrix-jobs?ref=github-skills-readme#calculator). Enter the number of jobs, minutes per job and target time. Include `max-parallel` if your workflow sets it. Share the result with your team before installing the app.

## Install

### skills.sh (Claude Code, Codex, Cursor and other agents)

```bash
npx skills add skipbox-dev/skills
```

### Claude Code plugin

```
/plugin marketplace add skipbox-dev/skills
/plugin install skipbox@skipbox-skills
```

### By hand

Copy [`skills/skipbox-github-runners/SKILL.md`](skills/skipbox-github-runners/SKILL.md) into your agent's skills or rules folder (for Claude Code: `.claude/skills/skipbox-github-runners/SKILL.md`).

## What's in it

| Skill | What it covers |
|---|---|
| [`skipbox-github-runners`](skills/skipbox-github-runners/SKILL.md) | Which jobs to move, the one-line `runs-on` change, labels and sizes, what the runner image has, the caches that stay between jobs, how many jobs run at once, and fixes for a job that fails or stays queued |

The agent checks [skipbox.dev/pricing.md](https://skipbox.dev/pricing.md) for current prices.

## Links

- Docs: https://docs.skipbox.dev (every page as Markdown: add `.md`; index at [`llms.txt`](https://docs.skipbox.dev/llms.txt))
- Pricing: https://skipbox.dev/pricing
- Support: hello@skipbox.dev

Skipbox is run by Fluxenic Inc.
