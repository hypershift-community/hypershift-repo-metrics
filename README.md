# hypershift-repo-metrics

Collect and report development metrics across the HyperShift repos.

> **Status:** early. This is a seed README describing scope and intended
> output; nothing here is implemented yet.

## What it measures

Point it at a set of repositories and it gathers, per repo and per week:

- Open issues and PRs, with age buckets
- PR throughput: opened, merged, closed
- Review latency: time from ready-for-review to first review, and to merge
- CI signal: pass rate and flake rate for the repo's required jobs
- Release cadence, when the repo cuts releases

Repos of interest by default:

- `openshift/hypershift`
- the `hypershift-community/*` repos

## Output

- `report.md` — a human-readable summary with tables
- `metrics.json` — the same data as structured records
- optional CSV export for spreadsheets

## Usage (planned)

```bash
hypershift-repo-metrics \
  --org openshift \
  --org hypershift-community \
  --since 90d \
  --out ./out
```

Authentication uses a GitHub token from `GITHUB_TOKEN` (or `gh auth token`).
The token needs `repo` scope for private repos and nothing beyond public read
access otherwise.

## Design notes

- Read-only. The tool never mutates issues or PRs.
- Rate-limit aware: it honors `X-RateLimit-Reset` and backs off rather than
  failing.
- Deterministic output ordering so reports can be diffed week over week.
