# Skipbox Skills

Find the workflows that use the most GitHub Actions minutes. Estimate how much a change would save before editing any YAML.

## Audit your CI costs

For Codex, Claude Code, Cursor, and other agents that support skills, install the audit with [skills.sh](https://skills.sh).

```sh
npx skills add skipbox-dev/skills --full-depth --skill github-actions-cost-audit
```

Open your repository and try this request.

> Audit the last 30 days of GitHub Actions. Show which workflows used the most minutes and what I could change first. Keep the workflows as they are.

The skill uses [gh-cost](https://github.com/skipbox-dev/gh-cost) or a smaller sample from the GitHub CLI. It reads run and job metadata. You can use it without a Skipbox account. [Compare flat monthly prices](https://skipbox.dev/pricing?ref=gh-skill-audit) when you know your workload.

## Estimate the monthly cost

[Compare monthly plans for your job matrix](https://skipbox.dev/guides/skipbox-pricing-matrix-jobs?ref=gh-skill-audit#calculator). Choose a runner size and enter the job count, measured minutes per job, and target time. Include `max-parallel` if your workflow sets it. Share the result with your team before installing the app.

[Try four 8 vCPU jobs](https://skipbox.dev/guides/skipbox-pricing-matrix-jobs?ref=gh-skill-audit&cpu=8&jobs=4&duration=10&target=10&parallel=4#calculator). Change **Target minutes** to 20 to see what two batches cost. Keep startup and queue time separate.

## Move a job to Skipbox

If you want to switch runners, install the migration skill below and ask your agent to move one test job to [Skipbox](https://skipbox.dev/?ref=gh-skill-audit). Install the GitHub App and review the workflow changes before merging.

## Other install options

### Migration skill only

```bash
npx skills add skipbox-dev/skills
```

### Both skills as a Claude Code plugin

```
/plugin marketplace add skipbox-dev/skills
/plugin install skipbox@skipbox-skills
```

### By hand

Copy either skill folder from [skills/](skills/) into your agent’s skills directory. For example, the audit in Claude Code goes in `.claude/skills/github-actions-cost-audit/SKILL.md`.

## What's in it

| Skill | What it covers |
|---|---|
| [`github-actions-cost-audit`](skills/github-actions-cost-audit/SKILL.md) | Workflow minutes, cancelled jobs, peak concurrency, the time above a smaller plan’s capacity, and the limits of a cost estimate |
| [`skipbox-github-runners`](skills/skipbox-github-runners/SKILL.md) | Which jobs to move, the one-line `runs-on` change, labels and sizes, what the runner image has, the caches that stay between jobs, how many jobs run at once, and fixes for a job that fails or stays queued |

The agent checks [skipbox.dev/pricing.md](https://skipbox.dev/pricing.md) for current prices.

## Links

- Docs: https://docs.skipbox.dev (every page as Markdown: add `.md`; index at [`llms.txt`](https://docs.skipbox.dev/llms.txt))
- Pricing: https://skipbox.dev/pricing
- Support: hello@skipbox.dev

Skipbox is run by Fluxenic Inc.
