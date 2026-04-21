# CI Time Budget Analyzer

A single-file browser tool that pulls real workflow run data from any public GitHub repository and shows you where your pipeline time actually goes.

Built for the talk **"Unlocking CI Performance in the Age of Agentic Development"** at SREday Seattle 2026.

---

## What it does

Most CI dashboards show you one number: total build time. That number hides everything useful — how long jobs waited in queue, how long dependencies took to install, how much of your "build time" was actually just setup overhead before a single line of code compiled.

This tool breaks that number apart. It fetches real workflow run data from the GitHub Actions API and shows you:

- **Average and p95 build duration** — because your average hides the tail experiences that actually frustrate developers
- **Queue time** — how long runs waited before a runner picked them up
- **Step-level time breakdown** — setup, dependencies, build, test, lint, deploy
- **Build time distribution** — a histogram of your last 25 runs so you can see variance, not just averages
- **Recent run table** — with links back to GitHub so you can dig into specific runs
- **Key insights** — auto-generated observations about what the data is telling you

---

## How to use it

**No installation. No server. No dependencies.**

1. Download `ci-analyzer.html`
2. Open it in Chrome
3. Type any public GitHub repo slug (e.g. `vercel/next.js`) and hit Analyze

That's it.

---

## GitHub personal access token (recommended)

Unauthenticated GitHub API requests are limited to 60 per hour. For a quick look at one repo that's usually fine — but if you're analyzing multiple repos or hitting the limit, paste a personal access token into the token field.

**To create a token:**

1. Go to github.com → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click **Generate new token (classic)**
3. Give it a name (e.g. "ci-analyzer")
4. Select only the **`public_repo`** scope
5. Generate and copy the token

Paste it into the token field in the tool. It stays in your browser and is never sent anywhere except directly to the GitHub API.

With a token you get 5,000 requests per hour — more than enough for any analysis session.

---

## Understanding the output

### Average vs p95

Your average build time is not your developer experience. Your p95 is.

If your average is 8 minutes but your p95 is 22 minutes, that means 1 in 20 developers is waiting 22 minutes. That's the run that generates the Slack message. Optimizing for average while ignoring the tail is how pipelines feel "fine" until they don't.

### Queue time

Queue time is the gap between when a run was created and when a runner actually picked it up. It's pure waste — nothing is compiling, no tests are running, you're just waiting for capacity.

Many CI dashboards fold queue time into reported build time without labeling it. This tool surfaces it separately when the GitHub API exposes it. If it shows N/A, your repo's workflow configuration doesn't populate the `run_started_at` field — you can find this data in your CI platform's native analytics.

### Step breakdown

Steps are classified into categories based on their names:

| Category | What it includes |
|----------|-----------------|
| Setup / init | Checkout, setup-node, restore cache, bootstrap |
| Dependency install | npm install, pip install, bundle install |
| Build | tsc, webpack, next build, turbo |
| Test execution | jest, pytest, rspec, cypress, playwright |
| Lint / check | eslint, prettier, stylelint |
| Deploy | publish, upload, push |

The breakdown shows averages across the 10 most recent runs with job-level data available.

### Overhead percentage

The donut chart shows what percentage of step time is infrastructure overhead — setup and other non-work steps — versus actual build and test execution. A high overhead percentage means there's significant room to optimize before touching your test suite or build process.

---

## Why this matters for agentic development

AI coding tools are changing how fast teams write code — and how often CI runs. A pipeline that handled 20 runs a day comfortably may now be handling 100+. The bottlenecks that were minor annoyances become real blockers at that volume.

Queue time, cold starts, and uncached dependency installs all compound with volume. This tool helps you see where your time is actually going so you can prioritize the fixes that deliver real impact.

The talk this tool was built for covers:
- Why agentic development changes the CI calculus
- How to build a time budget for your pipeline
- A practical diagnostic playbook
- Five fixes in priority order: caching, autoscaling, parallelization, Docker layer optimization, and eliminating unnecessary work

---

## Limitations

- **Public repos only** (without a token with broader scopes)
- **GitHub Actions only** — does not support GitLab CI, CircleCI, Jenkins, or other platforms
- **Step-level data** requires that individual job steps have timing information in the API response — some workflow configurations don't expose this
- **Queue time** requires `run_started_at` to be populated in the API response — not all workflow types include this field
- The GitHub API returns a maximum of 50 runs per request — analysis is based on the most recent completed runs available

---

## Running locally

No build step needed. Just open the HTML file in any modern browser. Chrome is recommended.

If you want to serve it locally:

```bash
python3 -m http.server 8080
# then open http://localhost:8080/ci-analyzer.html
```

---

## License

MIT. Do whatever you want with it.
