# AGENTS.md — BlitzHash Cloud Cost Cutter

Instructions for AI coding agents (Cursor, Claude Code, Codex, Copilot, Windsurf, Gemini, Qoder and others).

**Which case are you in?**

- **You were given this repo's link and asked to check a project's cloud bills** → follow [Run a cost review for a project](#run-a-cost-review-for-a-project), every step, in order.
- **You are working on this repo's own code** → skip to [Working on this repo](#working-on-this-repo).

---

## Run a cost review for a project

**Do not stop after the demo.** The job is done when the project's real usage files have been analyzed, the savings are explained in plain English with the assumptions behind them, the changes that live in the codebase are proposed (and applied with the user's OK), and a report is saved. Finish every step and the [Definition of done](#definition-of-done).

What it is: a zero-dependency Node CLI that reads billing/usage **export files** for Vercel, Supabase and AWS (FOCUS JSONL/CSV, CUR CSV, Vercel CLI JSON, a Supabase template, or a simple CSV) and lists waste: oversized databases, idle projects, wasteful functions and bandwidth, forgotten add-ons, plus an honest self-hosting estimate. It never logs in, needs no keys, uploads nothing. Node.js 18+. Nothing is installed into the host project.

### Step 0 — Ground rules (no regressions)

1. **Never ask for, paste or store API tokens or passwords.** The user runs any provider login/CLI themselves; you only read the files they produce.
2. Keep export files and the report out of git (they contain account data).
3. The review changes nothing. Changes it suggests that live in the repo (caching headers, function config, image settings, cron frequency) are proposed one at a time and applied only with the user's OK, with the host's build/lint/test run before and after. Changes in provider dashboards (plan, compute size, add-ons) are done by the user; give exact click paths.

### Step 1 — Detect which providers the project uses

```bash
ls vercel.json .vercel supabase wrangler.toml serverless.yml template.yaml cdk.json terraform *.tf 2>/dev/null
grep -E '"(@supabase/supabase-js|@aws-sdk/[^"]+|aws-sdk|@vercel/[^"]+)"' package.json 2>/dev/null
```

### Step 2 — See the output format (optional)

```bash
npx -y github:blitzhash360-web/blitzhash-cloud-cost-cutter --demo
```

### Step 3 — Get the usage files (the user does the logins)

Follow [docs/EXPORTS.md](docs/EXPORTS.md) for each provider found in Step 1. Short version:

| Provider | File | How |
|---|---|---|
| Vercel | `vercel-usage.json` | user runs `vercel billing usage --since <YYYY-MM-01> --until <YYYY-MM-last> --json > vercel-usage.json` (Vercel CLI 65.11+, logged in) |
| Supabase | `supabase-usage.json` | copy [templates/supabase-usage.template.json](templates/supabase-usage.template.json) and fill numbers from the dashboard (delete unknown fields) |
| AWS | `*.csv` / `*.csv.gz` | Data Exports (FOCUS 1.2) or CUR from the S3 bucket |
| Other | `usage.csv` | [templates/usage-template.csv](templates/usage-template.csv) |

Use one full calendar month when possible. Put the files in a folder that is git-ignored (e.g. `cost-review/`), and add it: `grep -qxF 'cost-review/' .gitignore || echo 'cost-review/' >> .gitignore`.

### Step 4 — Analyze and save the report

```bash
npx -y github:blitzhash360-web/blitzhash-cloud-cost-cutter cost-review/vercel-usage.json cost-review/supabase-usage.json --markdown cost-review/COST-REPORT.md
npx -y github:blitzhash360-web/blitzhash-cloud-cost-cutter --list-assumptions      # what the estimates assume
```

Expected: a findings table with estimated monthly savings per item and a total, plus a self-hosting estimate; exit 0. If an estimate depends on an assumption you can check in the code (e.g. how much function traffic is cacheable), adjust it with `--assume key=value` and say so.

### Step 5 — Map findings to concrete changes

For each finding, say whether the fix is **in the repo** (e.g. add `Cache-Control`/ISR to cacheable routes, lower a cron frequency, move large assets to object storage, reduce function memory/region config) or **in a dashboard** (downsize compute, remove an add-on, pause an idle project, set a spend cap). Propose repo changes as small diffs; apply only after a yes; run host checks after each.

### Step 6 — Verify

```bash
test -f cost-review/COST-REPORT.md && echo report-ok
git check-ignore cost-review/COST-REPORT.md          # expect the path (ignored)
git status --short                                   # no export files staged; only approved repo changes
```

### Step 7 — Report

Total estimated monthly savings, the top items in plain English with who does what (you in code, the user in which dashboard), the assumptions, and that estimates are not invoices: confirm in the provider's billing page after a month.

### Definition of done

- [ ] Usage files for every provider the project uses analyzed (or the user told which are missing and why)
- [ ] `COST-REPORT.md` saved in a git-ignored folder; no tokens or exports committed
- [ ] Each finding mapped to a repo change or a dashboard step; approved repo changes applied with passing host checks
- [ ] User given a plain-English summary with assumptions

### Troubleshooting

| Symptom | Fix |
|---|---|
| File not recognized | Check the format list in `--help` and [docs/EXPORTS.md](docs/EXPORTS.md); fall back to the simple CSV template. |
| `vercel billing usage` unknown | Older CLI calls it `vercel usage`; update with `npm i -g vercel@latest` (the user runs this). |
| Numbers look scaled | Non-calendar ranges are scaled to 30 days; use a full month. |

### Rollback

Delete the `cost-review/` folder and the `.gitignore` line; revert approved repo changes with `git revert`.

---

## Working on this repo

- Zero dependencies, Node 18+. CLI `bin/cost-cutter.js`; loaders `src/load.js`, `src/csv.js`; rules per provider `src/rules/*.js`; prices in `src/pricing.json` (cite sources in `docs/PRICING.md`).
- Test: `npm test` and `node bin/cost-cutter.js --demo`. Fixtures in `fixtures/` (`fixtures/expected/demo-flags.json` pins the demo output). Keep pricing claims sourced and dated.
