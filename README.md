# DevOps Pages Lab

Owner: 陳致安 (B11309058) · Course: DevOps

Live site: https://wagyboy.github.io/devops-pages-lab/

## Recent GitHub Activity

<!--START_SECTION:activity-->
1. 🚀 Committed to feature/summary-csv in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/commit/af5aee76a983cad74baa7be20432266b18648c6e)
2. 🚀 Committed to main in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/commit/bc1e8839babeffc6e55ef69343a00597d775955b)
3. ✨ Created a new branch fix/debian-security-updates in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/tree/fix/debian-security-updates)
4. ✨ Created a new branch feature/summary-csv in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/tree/feature/summary-csv)
5. 🚀 Committed to feature/summary-csv in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/commit/9124962529839a52a7ac338ef7e08c83f947f647)
6. ✨ Created a new branch chore/pr-template in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/tree/chore/pr-template)
7. 🚀 Committed to feature/summary-csv in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/commit/57fcc58ddc862c6d26586ce508022f294b50c664)
8. 🚀 Committed to chore/pr-template in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/commit/452ea1b35c2fe2ff5b53736815847c3a1eaebeeb)
9. 🚀 Committed to main in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/commit/705c15a5af211f2acb94ba01bf8c8f0999ef8bce)
10. 🗣 Commented on a review of PR #17 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/pull/17#pullrequestreviewcomment-4719337679)
11. 🗣 Commented on a review of PR #20 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/pull/20#pullrequestreviewcomment-4719186028)
12. 🚀 Committed to main in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/commit/fa59dd3a763a441545ff52ff52db1b0abf66c3e7)
13. ✅ Closed issue #14 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/issues/14)
14. 🎉 Merged PR #17 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/pull/17)
15. 🗣 Commented on a review of PR #17 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/pull/17#pullrequestreviewcomment-4719337311)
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
