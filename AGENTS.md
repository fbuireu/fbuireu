# AGENTS.md

Agent-facing guide for **fbuireu/fbuireu**: the Owner's GitHub profile README and the automation that keeps it current. See [GLOSSARY.md](./GLOSSARY.md) for the domain glossary (Edition, Generated Region, Artefact, Embed, Refresh, Automated Update…); do not duplicate it here. [ARCHITECTURE.md](./ARCHITECTURE.md) is the big picture: where each section of an Edition comes from, how each weekly Refresh runs and fails and how to undo one, how the Editions are kept, and the checks and the ADR index.

Reviewing a diff: [CODING_STANDARDS.md](./CODING_STANDARDS.md).

## What this is

A profile repository, not an application: there is nothing to install, build or run locally. Adding a test runner, a linter or a formatter means introducing a toolchain the repository has never had; [ADR 0004](./docs/adr/0004-each-locale-is-a-whole-edition.md) is the decision that keeps it that way, and the cost it accepts.

## Surfaces

GitHub renders only `README.md` on the profile. Each Edition carries the same Generated Region, addressed by marker rather than by position, and the marker spelling belongs to the tool that writes it, so do not "normalise" it:

| Region | Markers | Written by |
| --- | --- | --- |
| Recent activity | `<!--RECENT_ACTIVITY:start-->` … `<!--RECENT_ACTIVITY:end-->` | [`github-activity.yml`](./.github/workflows/github-activity.yml) |

Everything else in an Edition is an Authored Region and is expected to survive a Refresh byte-identical, with one exception that has no marker: the `alt` of each card `<img>` reads `<card name>: <figures>`. The name before the first `: ` is written by hand, in each Edition's own language; the figures after it are written by [`.github/scripts/card-alt.js`](./.github/scripts/card-alt.js) in English, since the images are drawn in English, and every Refresh replaces them. So keep the name free of `: ` and keep the `alt` on one line. The shields.io badges, the Stack Overflow card and the Spotify strip are Embeds, resolved live from somebody else's server: nothing here stores them, and nothing here notices when one dies.

## Refreshes

Every content workflow runs on the Sunday cron and on `workflow_dispatch`, and GitHub starts them hours late, one after another. Each one's flow, commit identity, failure behaviour and undo are in [ARCHITECTURE.md](./ARCHITECTURE.md) §2.

The `main` ruleset requires `Lint the pull request title`, `Dependency Review` and `zizmor`, the code-scanning check the zizmor action publishes, and no approval, so Renovate's Bot Updates merge through GitHub's auto-merge once the checks pass. It gates only Bot Updates, since a Refresh force-merges past it ([ADR 0001](./docs/adr/0001-automated-updates-land-through-a-self-merging-pull-request.md)). The snake, WakaTime and profile-card Refreshes still title their pull requests conventionally, because they are opened with the Owner Token, so the workflows do run on them.

Read [ADR 0001](./docs/adr/0001-automated-updates-land-through-a-self-merging-pull-request.md) before changing [`.github/actions/create-auto-merge-pr`](./.github/actions/create-auto-merge-pr), the composite that lands the Automated Updates; its inputs, outputs and steps are in [ARCHITECTURE.md](./ARCHITECTURE.md) §4.

## Branches

`development` has no commit `main` lacks, and nothing in this tree writes to it or triggers on it; it is kept on the Owner's decision. A `metrics-run-*` branch with no pull request on it is a leftover: the metrics cleanup step deletes such branches, but it runs only when a metrics run fails or is cancelled, so a leftover stays until the next one that does, or until someone deletes it.

## Secrets

`PAT` is the Owner Token; which steps get it and which get `GITHUB_TOKEN` is [ADR 0002](./docs/adr/0002-workflows-act-as-the-owner.md), and the distinction is not stylistic. It needs the admin role, for the `--admin` merges and the ruleset bypass the direct pushes rely on. Every other secret is an Integration Token, handed to one tool for one service; `METRICS_TOKEN` and `FOLLOWERS_NOTIFIER_TOKEN` are GitHub personal access tokens too, and the follower one must be the Owner's, since it reads the followers of the account it belongs to. All of them are Actions secrets, and nothing watches them for expiry: the symptoms below, the *Debug* badges and GitHub's failure emails are how one shows ([ARCHITECTURE.md](./ARCHITECTURE.md) §2).

| Secret | Service | When it stops working |
| --- | --- | --- |
| `PAT` | GitHub, as the Owner | every Refresh but the follower notifier fails: activity, snake, WakaTime and the profile cards at the checkout, metrics at its Force Merge (the cleanup closes the pull request), the star tracker at once |
| `METRICS_TOKEN` | GitHub, read by `gh-metrics/metrics` | the metrics run fails and the cleanup removes what it opened; the SVG on `main` stays last week's |
| `FOLLOWERS_NOTIFIER_TOKEN` | GitHub, the Owner's followers | the run fails and no email goes out |
| `WAKATIME_TOKEN` | WakaTime | `wakatime-stats.yml` fails at its metrics step and proposes nothing, so the card on `main` stays last week's; the metrics SVG's WakaTime section turns into an error panel with the run green |
| `PAGESPEED_TOKEN` | Google PageSpeed Insights | an error panel in that section of the metrics SVG, run green |
| `GOOGLE_MAPS_TOKEN` | Google Maps | an error panel in the stargazers world map, run green |
| `STEAM_TOKEN` | Steam Web API | an error panel in the Steam section, run green |
| `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`, `SPOTIFY_REFRESH_TOKEN` | Spotify | an error panel in the music section, run green |
| `MAIL_PASSWORD` | the SMTP server in `vars.SMTP_SERVER` | the star tracker and the follower notifier fail at the email step, after the star data is pushed and the follower snapshot replaced, so that week's report and follower change are never mailed |

Rotating `PAT` means creating the new token on the Owner's account and updating the Actions secret before revoking the old one.

## Conventions

- **Conventional commits**, on the pull request title that a squash merge commits, linted by [`commit-message.yml`](./.github/workflows/commit-message.yml). Refreshes use `docs:` for content and asset updates; keep that. Commits and pull requests carry the author's name alone: no `Co-Authored-By` or `Claude-Session` trailer, and no "Generated with Claude Code" line in a pull request body, which the squash merge copies into `main`.
- **A change to one Edition is a change to every Edition.** Anything in an Authored Region (a new link, a reworded line, a row in the Language Table) has to be applied to all of them in the same commit. Nothing checks this.
- **Leave the Generated Region alone.** The next Refresh overwrites a hand edit, and the edit disappears without a trace.
- **How a workflow is written** (pins, comments, `env:`, concurrency, credentials) is [CODING_STANDARDS.md](./CODING_STANDARDS.md).

## Maintenance contract

These documents are not generated. When you change code, update the docs **in the same commit**: a follow-up commit is a promise, not a fix. Unlike the Owner's other repositories, this one has no test to enforce them, because there is no runtime here to run one in, so the contract is entirely manual.

| If you change | Update |
| --- | --- |
| What a domain word means, or introduce a new one | [`GLOSSARY.md`](./GLOSSARY.md): the glossary, vocabulary only |
| A rule about how code is written: the workflows and the composite action | [`CODING_STANDARDS.md`](./CODING_STANDARDS.md) |
| A card the Refreshes write, or the text of its `alt` | [`card-alt.js`](./.github/scripts/card-alt.js), this guide's *Surfaces* paragraph, and the same card's `<img>` in every Edition |
| A workflow's schedule, output, landing route, commit identity or failure behaviour | that workflow's flow in [`ARCHITECTURE.md`](./ARCHITECTURE.md) §2 |
| A marker, or add a Generated Region | the *Surfaces* table here, every Edition, and the section map in [`ARCHITECTURE.md`](./ARCHITECTURE.md) §1 |
| A section of an Edition, or where one comes from | the section map in [`ARCHITECTURE.md`](./ARCHITECTURE.md) §1 |
| The composite action, a required check, or the Bot Update path | [`ARCHITECTURE.md`](./ARCHITECTURE.md) §4 |
| A secret | the *Secrets* table here |
| Add an ADR | its row in the index in [`ARCHITECTURE.md`](./ARCHITECTURE.md) §5 |
| A behaviour a doc states as an invariant or a gotcha | that bullet, or delete it if it stopped being true |
| A decision an ADR records | that ADR: amend it, or supersede it with a new one and say so in both `## Status` blocks |

A new ADR starts as a copy of [ADR 0000](./docs/adr/0000-adr-template.md), the template, which says when a decision earns one and where to link it from.

## Gotchas

- **[`log.js`](./log.js) is not dead code to tidy away.** Nothing imports or runs it; it keeps GitHub's CodeQL language detection happy, and CodeQL is live here through GitHub's default setup rather than a workflow in the tree, reporting on every pull request. Its absence would be silent, so leave it.
- **Dependabot and Renovate are both wired up, for different jobs.** Renovate opens every Bot Update, the security ones included, and reads both Dependabot's alerts (`:enableVulnerabilityAlerts`) and the OSV database (`osvVulnerabilityAlerts`), since two advisory sources catch more than either alone. Dependabot's security updates are off in the repository settings and there is deliberately no `dependabot.yml`. Both fixes that look like cleanups break this: adding `dependabot.yml` turns Dependabot into a rival version-update bot that collides with Renovate on the same pins, and turning its alerts off leaves Renovate with OSV alone.
- **A Force Merge ignores branch protection.** Adding a required check to `main` will not gate the Refreshes; it will only gate Bot Updates ([ADR 0001](./docs/adr/0001-automated-updates-land-through-a-self-merging-pull-request.md)).
- **An Automated Update opened with `GITHUB_TOKEN` triggers no workflows.** GitHub fires no `pull_request` events for pull requests its own workflow identity creates, so `zizmor.yml` never runs on a `metrics-run-*` branch and the required `zizmor` check stays pending there forever. The Force Merge is the only way out, not an optimisation. CodeQL still reports on those pull requests because it is GitHub's default setup.
- **`persist-credentials: true` in `github-activity.yml` is deliberate** and zizmor will flag it: the recent-activity action pushes with the credentials checkout leaves behind ([ADR 0002](./docs/adr/0002-workflows-act-as-the-owner.md)). The star tracker, which looks like it would need the same, builds its own `http.extraheader` from its `github-token` input instead.
- **The activity Refresh commits to `main` itself.** `recent-activity` runs `git add / pull / commit / push` at the end of every step and has no input that turns it off, so an Automated Update step after it finds `main` already carrying the change and proposes nothing: do not give it one. ADR 0001's Consequence on generators that commit for themselves has the evidence. It reaches `main` past the ruleset only because the Owner Token is an admin's.
- **Three settings in `wakatime-stats.yml` look like noise and are not.** `token: NOT_NEEDED` keeps every GitHub credential out of both metrics steps: the WakaTime plugin never reads GitHub, even for `plugin_wakatime_repositories_visibility: public`, which checks projects with an anonymous request. Without a token, each step must keep `base: ""` and no plugin that reads GitHub. `plugins_errors_fatal: yes`, the opposite of the metrics Refresh, makes a WakaTime failure fail the run instead of committing an error panel. The step before them waits out WakaTime's `202 Calculating stats`, because the plugin would otherwise draw the stale figures that answer carries. `anmol098/waka-readme-stats`, the one candidate with more to show, only writes the repository's own `README.md` and runs a Docker tag no SHA pins.
- **Every GitHub card is an Artefact because two of their public instances died.** `github-profile-trophy.vercel.app` and `github-readme-activity-graph.vercel.app` began answering `402` in 2026-10, and GitHub's image proxy turned that into a broken image in every Edition; the other cards' free instances were just as mortal. `github-readme-stats-action` gets `core_version: ""` so it runs the core its lockfile pins instead of the newest `v2` from npm, and `fail_on_error: true` so a failed query fails the run instead of committing an error card. The trophy generator's own `action.yml` calls `denoland/setup-deno@v1` by tag and asks for Deno 1.x by range, so the workflow checks `ryo-ma/github-profile-trophy` out at a commit instead; Renovate does not follow a checkout's `ref:`, so that pin stays where it is until someone moves it.
- **The skyline plugin points at [honzaap's GitHub City](https://github.com/honzaap/GithubCity), not at GitHub.** GitHub retired `skyline.github.com` for a CLI that emits an `.stl`, and the plugin works by screenshotting a page through puppeteer, so it follows whatever `plugin_skyline_settings.url` says. The `ready` and `hide` selectors are that site's DOM, so a redesign there breaks it, and the symptom is a 90-second `TimeoutError` rather than a 404. `plugin_skyline_year` is deliberately unset: the plugin resolves `${year}` to the runner's current year only while the input is absent.
- **The star tracker's `exclude-repos` takes bare repository names.** The action matches each entry against the name alone, so an `owner/name` entry excludes nothing, and an entry such as `bw` drops every repository of that name the Owner Token lists, whoever owns it. What it reads before that list applies is in [ARCHITECTURE.md](./ARCHITECTURE.md) §2.
- **`{AMOUNT}` is dead in the push message, permanently.** The `PushEvent` payload of `GET /users/{user}/events/public` carries no `size` or `distinct_size`, so `recent-activity` renders the placeholder as the literal string `undefined`. Every activity config states the push message without a count, and no version of the action can fix it, because the API does not serve the number.
- **[`.imgbotconfig`](./.imgbotconfig) belongs to Imgbot**, the GitHub App that opens pull requests compressing a repository's images, and tells it to skip every `*.svg`, which covers every SVG Artefact. Whether the app is still installed is not visible from the tree.
