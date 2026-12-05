# DevOps Pages Lab

Owner: 陳致安 (B11309058) · Course: DevOps

Live site: https://wagyboy.github.io/devops-pages-lab/

## Recent GitHub Activity

<!--START_SECTION:activity-->
1. 🚀 Committed to ops/uptime-monitor in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/commit/75d346a1486956bc7a7e48477877194171e54ba6)
2. ✨ Created a new branch ops/uptime-monitor in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/tree/ops/uptime-monitor)
3. 🚀 Committed to main in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/commit/69878f3e90172f2e0caa3466c1b7e4936e3dd49d)
4. ✨ Created a new branch docs/demo-part2 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/tree/docs/demo-part2)
5. 🚀 Committed to main in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/commit/3c37b1db074b81abc7beeb04ca9d5469ba92dde0)
6. 🚀 Committed to docs/demo-part2 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/commit/3a9569eda3b0a6b9a4d27e039cf12157178c3fdf)
7. 🚀 Committed to docs/demo-part2 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/commit/00e57e18114a6b405672a01868706b5b04b06960)
8. 🚀 Committed to feature/db-backup in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/commit/bb5ecfef4decc02baf2b10edc158278300fd69cb)
9. 🗣 Commented on a review of PR #23 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/pull/23#pullrequestreviewcomment-4781613715)
10. 🗣 Commented on a review of PR #23 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/pull/23#pullrequestreviewcomment-4781615558)
11. 🗣 Commented on a review of PR #23 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/pull/23#pullrequestreviewcomment-4781614306)
12. 🎉 Merged PR #37 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/pull/37)
13. 🔀 Opened PR #37 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/pull/37)
14. 🔄 Reopened issue #33 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/issues/33)
15. 🗣 Commented on issue #33 in [wagyboy/devops-feature-toggles-lab](https://github.com/wagyboy/devops-feature-toggles-lab/issues/33#issuecomment-7372613592)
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
