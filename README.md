# hypershift-repo-metrics

Collect and report development metrics across the HyperShift repos.

This repository holds two command-line tools:

- [`weekly_pr_report.py`](#weekly-pr-report-generator) builds a weekly report of merged
  pull requests for HyperShift and related repositories.
- [`ai_assisted_commits.py`](#ai-assisted-commits-analyzer) counts AI-assisted commits in a
  git repository.

The broader metrics scope from the original seed of this repository is not implemented
yet. See [Planned scope](#planned-scope).

## Provenance

These tools were moved out of the `contrib/repo_metrics/` directory of
[openshift/hypershift](https://github.com/openshift/hypershift). They were extracted at
openshift/hypershift commit `a0a701a8e71e9a81123ea8407f18524e6e12e481`, and their git
history was kept. Bare pull request references such as `#7754` in the imported commit
messages point to pull requests in openshift/hypershift.

## Requirements

- [uv](https://docs.astral.sh/uv/)
- Python 3.9 or later (`requires-python = ">=3.9"`)
- `git`, for `ai_assisted_commits.py`
- Optionally, the GitHub CLI (`gh`), for `weekly_pr_report.py`, if `GITHUB_TOKEN` is not set

## Setup

```bash
git clone https://github.com/hypershift-community/hypershift-repo-metrics.git
cd hypershift-repo-metrics

# Runtime dependencies only
uv sync

# Runtime and test dependencies (pytest is in the "dev" extra)
uv sync --extra dev
```

`dev` is an optional dependency (an *extra*), not a dependency group. So `uv sync --dev`
does **not** install pytest.

## Running the tools

Some inputs come from the current working directory:

- `ai_assisted_commits.py` runs `git log` in the current directory, so it analyzes the
  repository you run it from.
- `weekly_pr_report.py --blog-data` reads `OWNERS_ALIASES` from the current directory to
  find the HyperShift team. Only team members' openshift-eng/ai-helpers PRs count in the
  blog data. Without that file it prints a warning, and the blog data leaves out all
  openshift-eng/ai-helpers PRs (PR counts, bugfix counts and ai-helpers-only contributors).
  It also reads `.work/pr_deep_aggregated.json` from `--output-dir` or, failing that, from
  the current directory, when a deep analysis produced one.

So run the tools **from the root of an openshift/hypershift checkout**. Use
`uv run --project`, which keeps your current directory:

```bash
export REPO_METRICS_DIR=/path/to/hypershift-repo-metrics
cd /path/to/hypershift   # an openshift/hypershift checkout
uv run --project "$REPO_METRICS_DIR" python "$REPO_METRICS_DIR/ai_assisted_commits.py"
```

### Weekly PR report generator

`weekly_pr_report.py` reports PRs merged in a date range. By default it covers the last
7 days. It includes:

- all PRs in openshift/hypershift
- PRs in openshift-eng/ai-helpers and openshift/enhancements whose authors have contributed
  to openshift/hypershift
- PRs in openshift/release that touch HyperShift-related paths

It uses the GitHub GraphQL and REST APIs. It groups PRs by Jira hierarchy (for example
OCPSTRAT parents), computes draft-to-ready and ready-to-merge timings, and can score PRs
and fetch diffs for deeper analysis.

**HTTP client.** The script uses `aiohttp` for parallel requests. If `aiohttp` is not
installed, it falls back to `requests`. Neither package is declared in `pyproject.toml`,
so add one when you run the script:

```bash
cd /path/to/hypershift
uv run --project "$REPO_METRICS_DIR" --with aiohttp \
  python "$REPO_METRICS_DIR/weekly_pr_report.py"
```

**Environment variables.** Do not commit these values or paste them into reports.

| Variable | Purpose |
|---|---|
| `GITHUB_TOKEN` | GitHub API token. If unset, the script runs `gh auth token`. |
| `JIRA_URL` | Jira base URL. Default: `https://redhat.atlassian.net`. |
| `JIRA_API_TOKEN` (or `JIRA_TOKEN`) | Jira Cloud API token. Optional. |
| `JIRA_USERNAME` (or `JIRA_EMAIL`) | Jira account email for the API token. Optional. |

The script queries Jira only when both a Jira token and a Jira username are set. Otherwise it
uses `jira_hierarchy.json` from `--output-dir`. If that cache is older than the report end
date, the script deletes it. Without a usable cache, it skips Jira grouping.

**Examples:**

```bash
# Default: the last 7 days
uv run --project "$REPO_METRICS_DIR" --with aiohttp python "$REPO_METRICS_DIR/weekly_pr_report.py"

# A specific date range
uv run --project "$REPO_METRICS_DIR" --with aiohttp \
  python "$REPO_METRICS_DIR/weekly_pr_report.py" 2026-02-05 --end 2026-02-12

# Scored PR list, for picking PRs for deep analysis
uv run --project "$REPO_METRICS_DIR" --with aiohttp \
  python "$REPO_METRICS_DIR/weekly_pr_report.py" 2026-02-05 --score --score-limit 30

# Fetch diffs for specific PRs
uv run --project "$REPO_METRICS_DIR" --with aiohttp \
  python "$REPO_METRICS_DIR/weekly_pr_report.py" 2026-02-05 \
  --deep openshift/hypershift#7709 openshift/release#74707
```

Run `weekly_pr_report.py --help` for all options: `--end`, `--deep`, `--score`,
`--score-limit`, `--output-dir`, `--resume` and `--blog-data`.

**Output.** Files are written to `--output-dir`, which defaults to `/tmp`:

- `weekly_pr_report_fast.md`: the markdown report
- `hypershift_pr_details_fast.json`: raw PR data
- `hypershift_pr_summary.json`: summary data
- `jira_hierarchy.json`: Jira hierarchy cache
- `fetch_status.json`: per-repository fetch status, used by `--resume`
- `pr_scored.json` (with `--score`), `pr_deep/` (with `--deep`) and `blog_data.json`
  (with `--blog-data`)

The `/pr-report` agent skill in openshift/hypershift (`.claude/skills/pr-report/`) drives
this script and turns its output into reports and blog posts.

### AI-assisted commits analyzer

`ai_assisted_commits.py` analyzes commits in the current git repository. It finds commits
whose messages show AI assistance. It matches `Assisted-by:`, `Commit-Message-Assisted-by:`
and `Co-authored-by: Claude` trailers, and `🤖 Generated` notes.

```bash
cd /path/to/hypershift

# Default: the last 2 weeks
uv run --project "$REPO_METRICS_DIR" python "$REPO_METRICS_DIR/ai_assisted_commits.py"

# The last N commits
uv run --project "$REPO_METRICS_DIR" python "$REPO_METRICS_DIR/ai_assisted_commits.py" -n 100

# Since a relative or absolute date
uv run --project "$REPO_METRICS_DIR" python "$REPO_METRICS_DIR/ai_assisted_commits.py" --since "1 month ago"
uv run --project "$REPO_METRICS_DIR" python "$REPO_METRICS_DIR/ai_assisted_commits.py" --since "2025-09-01"
```

You cannot use `--since` and `-n/--max-count` together.

Example output (abbreviated):

```text
=== AI-Assisted Commits Report (2 weeks ago) ===

Absolute Numbers:
  Total commits: 48
    - Merge commits: 25
    - Non-merge commits: 23
  AI-assisted commits: 13
    - AI-assisted non-merge: 11
    - AI-assisted merge: 2

Percentages:
  Overall AI-assisted: 27.1% (13/48)
  Non-merge AI-assisted: 47.8% (11/23)

AI-Assisted Commits:
  <hash> <subject>
  ...
```

## Development

Run these commands from the root of this repository:

```bash
# Tests (test_ai_assisted_commits.py uses the test_data.txt fixture, no network)
uv sync --locked --extra dev
uv run --frozen --extra dev pytest -q

# Lint (rules are configured in pyproject.toml; CI pins the ruff version)
uvx ruff@0.17.6 check .

# Check that uv.lock matches pyproject.toml
uv lock --check
```

GitHub Actions runs the same checks on every pull request and on every push to `main`:

- `.github/workflows/lint.yaml`: `uv lock --check` and `ruff check`
- `.github/workflows/test.yaml`: pytest and a byte-compile check, on Python 3.9 and 3.15

`weekly_pr_report.py` has no unit tests yet. CI only byte-compiles it.

## Planned scope

> **Status:** planned, not implemented. This section keeps the intended direction from the
> original seed README. None of these features exist in the tools above.

Point the tool at a set of repositories and it gathers, per repository and per week:

- Open issues and PRs, with age buckets
- PR throughput: opened, merged, closed
- Review latency: time from ready-for-review to first review, and to merge
- CI signal: pass rate and flake rate for the repository's required jobs
- Release cadence, when the repository cuts releases

Default repositories of interest: `openshift/hypershift` and the `hypershift-community/*`
repositories.

Planned output: `report.md` (a human-readable summary with tables), `metrics.json` (the
same data as structured records), and an optional CSV export.

Planned usage:

```bash
hypershift-repo-metrics \
  --org openshift \
  --org hypershift-community \
  --since 90d \
  --out ./out
```

Design goals:

- Read-only. The tool never changes issues or PRs.
- Rate-limit aware. It honors `X-RateLimit-Reset` and backs off instead of failing.
- Deterministic output ordering, so weekly reports can be compared with a diff.
- Authentication with a GitHub token from `GITHUB_TOKEN` (or `gh auth token`). The token
  needs the `repo` scope for private repositories, and only public read access otherwise.

## License

Apache License 2.0. See [LICENSE](LICENSE).
