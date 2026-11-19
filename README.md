# DevOps Pages Lab

Owner: 陳致安 (B11309058) · Course: DevOps

Live site: https://wagyboy.github.io/devops-pages-lab/

## Recent GitHub Activity

<!--START_SECTION:activity-->
1. 🚀 Committed to main in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/commit/9f756a54666130fa4c3b5b3438511a950d8f928a)
2. 🚀 Committed to main in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/commit/fac606aafe0a8192b3b7226aed0fd9c33fdb0a0b)
3. ✨ Created a new branch fix/admin-bucket-killed in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/tree/fix/admin-bucket-killed)
4. ✅ Closed issue #4 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/issues/4)
5. 🎉 Merged PR #5 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/pull/5)
6. 🔀 Opened PR #5 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/pull/5)
7. 🎉 Merged PR #3 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/pull/3)
8. 🔀 Opened PR #3 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/pull/3)
9. ✨ Created a new branch feature/metrics-confidence-intervals in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/tree/feature/metrics-confidence-intervals)
10. ✨ Created a new branch main in [wagyboy/devops-devsecops-lab](https://github.com/wagyboy/devops-devsecops-lab/tree/main)
11. 🚀 Committed to main in [wagyboy/devops-devsecops-lab](https://github.com/wagyboy/devops-devsecops-lab/commit/965dfb6ffcedd3881db0140ec9b303c1058f2299)
12. 🚀 Committed to main in [wagyboy/devops-otel-lab](https://github.com/wagyboy/devops-otel-lab/commit/cec06aff5658d9ec11c677e2e32a900b7ff0065e)
13. 🚀 Committed to main in [wagyboy/devops-otel-lab](https://github.com/wagyboy/devops-otel-lab/commit/af592c7e08d2c122767f17b86996dc5183824037)
14. ✨ Created a new branch main in [wagyboy/devops-otel-lab](https://github.com/wagyboy/devops-otel-lab/tree/main)
15. 🚀 Committed to main in [wagyboy/devops-pages-lab](https://github.com/wagyboy/devops-pages-lab/commit/9e33e6924f8e6c5d75c6252215f781c18c90aa2d)
<!--END_SECTION:activity-->

*This section is updated automatically by a scheduled GitHub Actions workflow.*

## How this site works

1. A scheduled workflow (`.github/workflows/activity-log.yml`) runs the `TheDanniCraft/activity-log` action.
2. The action reads my recent GitHub events and rewrites the lines between the two markers above, then commits the new `README.md`.
3. That commit triggers the release workflow (`.github/workflows/pages.yml`), which builds the site with Jekyll. `index.md` includes this README, so the homepage always shows the latest activity.
4. A release gate checks the build before anything goes live: the activity markers are present, every page has a doctype, a language and a title, no raw Liquid leaked into the output, and every internal link and asset exists. If any check fails, the site is not deployed and the previous version stays online.
5. After the deploy, a smoke test fetches `version.txt` from the live site and fails unless it matches the commit that was just built.

## Release safety

| Stage | What it does | What it protects against |
| --- | --- | --- |
| Build | Jekyll builds the site and stamps the commit SHA into `version.txt` | Knowing exactly which version is live |
| Gate | `.github/scripts/check_site.py` validates the built site | Broken links, missing activity section, template errors reaching visitors |
| Deploy | Runs only if the gate passed; pull requests run the gate but never deploy | Unchecked changes going live |
| Smoke test | Live `version.txt` must equal the built commit | A deploy that "succeeded" but is not actually being served |

## Configuration

| Setting | Value | Why |
| --- | --- | --- |
| `EVENT_LIMIT` | 15 | Enough to show about a week of work without an overly long page |
| `EVENT_EMOJI_MAP` | custom | One emoji per event type; PRs, issues and releases are mapped per action (opened / merged / closed) |
| `HIDE_DETAILS_ON_PRIVATE_REPOS` | true | Never expose private repository names on a public site |
| `COMMIT_MESSAGE` | `docs(activity): ...` | A conventional-commit prefix makes bot commits easy to filter in history |
| Token scope | `public_repo` only | Least privilege: the token cannot read or write any private repository |

## Schedule rationale

The workflow runs at minute 17 every 6 hours (`17 */6 * * *`, UTC), plus manual runs via `workflow_dispatch`.

- **Fresh enough:** my activity changes a few times a day, so four updates a day keep the page current.
- **Budget:** the action's default 30-minute schedule means 48 runs a day; every 6 hours means 4, which keeps the commit history readable and stays well inside GitHub API rate limits and Actions minutes.
- **Off the hour:** GitHub may delay scheduled runs at the top of the hour when load peaks; minute 17 avoids that queue.
- **No overlap:** `concurrency` makes sure two updates never race to commit `README.md`.

## Repository layout

- `index.md`: the homepage; it includes this README
- `README.md`: page content plus the auto-updated activity section
- `_config.yml`: site title, description and theme
- `_layouts/default.html`: custom page layout (hero panel, content card, footer)
- `assets/css/style.scss`: custom styles (colors, fonts, activity timeline, mobile layout)
- `.github/workflows/activity-log.yml`: the scheduled update workflow
- `.github/workflows/pages.yml`: the release workflow (build, gate, deploy, smoke test)
- `.github/scripts/check_site.py`: the release gate's checks
- `.gitignore`: keeps local Jekyll build output out of the repository
