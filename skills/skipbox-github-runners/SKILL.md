---
name: skipbox-github-runners
description: >
  Moves GitHub Actions jobs to Skipbox: cheap, fast GitHub Actions runners with unlimited
  minutes for a flat monthly price. Use when the user asks to make GitHub Actions cheaper
  or faster, hits a GitHub Actions bill, budget or spending-limit stop, wants flat-price or
  unlimited-minute runners, wants CI that can run all day (coding agents, end-to-end tests),
  or mentions Skipbox or the runs-on labels skipbox, skipbox-4x16, skipbox-4x8, skipbox-8x16 or
  skipbox-16x32. Covers choosing which jobs to move, the one-line runs-on change, sizes,
  what the runner image has, concurrency, and fixing a job that fails or stays queued.
---

# Skipbox GitHub Actions runners

Skipbox runs a GitHub account's Actions jobs on runners it operates. The price is flat per
month and minutes are unlimited. Moving a job is one line: change its `runs-on` label.
Moving it back is the same line.

Prices, plans and the trial change. Never state them from memory: read
https://skipbox.dev/pricing.md and quote from it. Every docs page is plain Markdown at
`https://docs.skipbox.dev/<page>.md` (index: https://docs.skipbox.dev/llms.txt).

## What it runs

- Public and private repositories on organizations and personal accounts. For public
  repositories on an organization, check that an owner has enabled public repositories
  for the runner group. See https://docs.skipbox.dev/quickstart.md.
- Linux x64 (Ubuntu 24.04) only. Leave macOS, Windows and Arm jobs where they are.
- Jobs up to 6 hours.

## Steps

### 1. Find the jobs worth moving

List the workflows and what each job runs on:

```bash
grep -rn "runs-on:" .github/workflows/
```

Move jobs whose `runs-on` is a GitHub-hosted Linux x64 label (`ubuntu-latest`,
`ubuntu-24.04`, `ubuntu-22.04`, or a larger-runner label). Skip any job on `macos-*`,
`windows-*` or `*-arm`, and matrix entries that expand to those.

To see which jobs cost the most first, the user can open
https://skipbox.dev/tools/github-actions-cost (it prices the account's last 30 days of
jobs), or you can list recent run durations:

```bash
gh run list --limit 50 --json workflowName,createdAt,updatedAt,conclusion
```

For equal-length Linux x64 jobs ready together, use the [matrix calculator](https://skipbox.dev/guides/skipbox-pricing-matrix-jobs?ref=gh-skill-audit#calculator).
Select the target CPU size and check peak RAM including services. Both 4 and 8 vCPU
jobs get 16 GB. A job needing 32 GB requires the 16 vCPU size. For Depot and
Blacksmith, [check the runner mapping](https://skipbox.dev/guides/migrate-from-depot-and-blacksmith)
and any separate build service before changing a label.

Use the measured time on that size. If the target runtime is unknown, label the
estimate provisional. Reserve time for startup and queues. For the remaining test
window, each slot can finish `floor(window / minutes_per_job)` jobs. If zero, a
larger parallel budget cannot meet the target. Otherwise divide job count by that
capacity and round up. Check the result against `strategy.max-parallel` and other
repositories sharing the same account. Share only numeric estimates. Keep private
metadata and logs out of URLs.

### 2. The user installs the app (you cannot do this step)

Ask the user to open https://skipbox.dev, sign in with GitHub and install the app on the
account that owns the repository:

- an organization: **Skipbox CI** (an owner installs it)
- a personal account: **Skipbox (personal)**

The person who installed the app can choose a paid plan or start the free trial with a card.
The trial is available once per person and once per account. It runs one default job
at a time on plan S for 7 days with unlimited minutes.
It renews automatically at the monthly S price unless cancelled before the trial ends.
Adding plans during the trial ends it immediately and charges for S and the additions
that day. Show the user the current amount and terms from https://skipbox.dev/pricing.md
and https://docs.skipbox.dev/trial.md before they choose.

Skipbox CI and Skipbox (personal) run the jobs. To have Skipbox propose the workflow
changes, the user can install the optional Skipbox Migrate app on the repository
and choose **Open a pull request**. It changes only `runs-on` lines in a pull request.
See https://docs.skipbox.dev/permissions.md. If the user takes this route, review that
pull request instead of opening a duplicate.

### 3. Change `runs-on`

Start with one job, so the first run shows whether anything is missing.

```yaml
jobs:
  test:
    runs-on: skipbox   # was: ubuntu-latest
```

Labels (check https://docs.skipbox.dev/labels.md for the current list):

| Label | vCPU | Memory | Runs on |
|---|---|---|---|
| `skipbox`, `skipbox-4x16` or `skipbox-4x8` | 4 | 16 GB | Trial and every plan |
| `skipbox-8x16` | 8 | 16 GB | Plan M or L |
| `skipbox-16x32` | 16 | 32 GB | Plan L |

During the trial use `skipbox`. Use one size label per job. A label that isn't in this
table (for example `skipbox-large`) is not a Skipbox job: GitHub keeps it queued.

Keep a matrix job's other operating systems on GitHub's runners:

```yaml
runs-on: ${{ matrix.os == 'ubuntu-latest' && 'skipbox' || matrix.os }}
```

### 4. Add tools the image doesn't have

Skipbox's image is smaller than GitHub's `ubuntu-latest`. It has Docker, git,
build-essential, jq, curl, unzip, Node.js and Python, and the job runs as `runner` with
passwordless `sudo` (current versions: https://docs.skipbox.dev/runner-image.md). Before
the first run, read the job's steps and add a setup action for anything else it calls:

```yaml
- uses: actions/setup-java@v4
  with: { distribution: temurin, java-version: "21" }
- uses: actions/setup-go@v5
  with: { go-version: stable }
- run: sudo apt-get update && sudo apt-get install -y postgresql-client
```

### 5. Use the caches that stay

A plan comes with a machine kept for the account between jobs, so Docker images and
layers, package caches and the tool cache are still on disk at the next job. Nothing
needs configuring for that, with one exception: `docker/setup-buildx-action`'s default
builder starts empty in every job. To build from the machine's own layer cache, set

```yaml
- uses: docker/setup-buildx-action@v3
  with:
    driver: docker
```

Existing `actions/cache` steps keep working and can stay.

### 6. Commit, push, check

Open a pull request with the change. After the first run:

```bash
gh run watch --interval 30
```

The account's page on skipbox.dev shows each job, how long it took, and the reason for
any job that didn't run.

## How many jobs run at once

Each plan adds capacity for concurrent jobs. All plans include unlimited minutes.
Default jobs use 4 vCPU each. An account can combine plans, and their vCPUs add up. A job that doesn't fit waits for a running one to end; waiting adds
nothing to the bill. If the user's pull requests start many jobs at once, say so and
point to https://docs.skipbox.dev/concurrency.md so they can pick the plans that fit.

## When a job fails or doesn't start

| What you see | Do this |
|---|---|
| `command not found` | Add the tool's setup action or `sudo apt-get install -y` (step 4) |
| The job stays queued | Check the label's spelling, that the app is installed and may use this repository, and the organization's runner group allows the repository. The account's page gives the reason. https://docs.skipbox.dev/job-queued.md |
| "Needs a larger plan" | Use `skipbox`, or the user adds a plan of that size |
| A step that sends mail on TCP 25 times out | Port 25 is blocked: use the mail provider's HTTP API |
| A service that allows only listed IP addresses refuses the job | Skipbox has no fixed outbound address: keep that job on GitHub's runners |
| Docker Hub rate limit | Add `docker/login-action` before pulling |
| Needs macOS, Windows or Arm | Keep that job on GitHub's runners |

More: https://docs.skipbox.dev/migration.md

## Switch back

Set `runs-on` back to its old value and commit. Skipbox changed nothing else in the
repository.

## When Skipbox is not the right answer

Say so plainly when it applies to macOS, Windows, Arm or GPU jobs,
jobs longer than 6 hours, and jobs that need a fixed outbound IP address.

Support: hello@skipbox.dev
