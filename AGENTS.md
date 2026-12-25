# Windward Strategy — operating contract

Operating contract for AI work in this repo; the global `~/AGENTS.md` still applies. Work here follows the CONVERGE cycle and delivery discipline in `FLEET.md` (windwardline/windwardline) — find → refute → verify yourself → fix → re-rank → test → update → report; enumerate the gates rather than counting them, stage explicit paths, validate before mutating, preserve standing claims, derive populations rather than curating them, and never let a harness failure read as the subject refusing. `FLEET.md` governs where it and this summary differ. The advisory division chart room — operations and technology by engagement. Live at strategy.windwardline.com. Zero-dependency static HTML.

## Commands

Preview: `python3 -m http.server 8907` (mirrors the untracked `.claude/launch.json`). CI-equivalent: `npx --yes html-validate@9 index.html` · JSON-parse `vercel.json`.

## Gates

CI (`ci.yml`, on pushes to and pull requests against `main`) is html-validate on `index.html` plus the `vercel.json` parse. `schedule.html` and `script.js` are not checked. Push to main deploys production. A parallel `security.yml` (PRs, pushes, weekly cron; a daily cron runs only the production headers probe) gates Semgrep and secret scan; a post-deploy job asserts the production security headers. The required `Secret scan` job also runs the pinned `actions/verify-action-pins` step; a mutable third-party `uses:` reference or a full-SHA/immutable-tag comment mismatch fails that required check. An advisory Claude review runs on every eligible same-repo pull-request event via `claude-review.yml` when `github.event.pull_request.user.login` (the stable pull-request author across reruns) is not `dependabot[bot]` and the base equals the repository's dynamic default branch. Its findings are advisory. Only its `Review finished` job is required: that job always reports, so a merge waits for the review to end, and the author reads it before arming auto-merge. Dependabot pull requests skip the review and pass. Forks and events without the `CLAUDE_CODE_OAUTH_TOKEN` secret skip by design. The caller deliberately uses the fleet reusable at `@main`, so one merge updates every repo; reviews bill the owner's Claude subscription, not Console credits. `dependabot-auto-merge.yml` merges nothing itself: on a Dependabot PR raised in this repo — never a fork, and never a human's PR — it arms GitHub's native auto-merge with `gh pr merge --squash --auto --delete-branch`, so the `main-requires-green-ci` ruleset stays the only thing that decides whether a merge happens. It must never become a required check; its job id carries no `name:` precisely so the check renders exactly `dependabot-auto-merge`, the string the fleet conformance audit excludes. It holds for a human on major bumps, a release that changed maintainers, pre-1.0 packages, the `no-automerge` label, empty or unverifiable Dependabot metadata, an unrecognised update type, or a repo with no merge gate at all — and withdraws an already-armed auto-merge rather than merely not renewing it, because a rebase can turn a compliant PR non-compliant. Empty or unverifiable metadata and an unrecognised update type are distinct holds. `.github/dependabot.yml` groups this repo's GitHub Actions updates into one PR; `fetch-metadata` reports the highest semver change across the whole grouped PR, so one held member holds the group and the arm-or-hold decision applies to that grouped PR. Majors that reach classification are labelled `deferred-major`. It mints a fleet GitHub App token from `FLEET_AUTOMERGE_APP_ID` and `FLEET_AUTOMERGE_PRIVATE_KEY`, which must be Dependabot secrets and not Actions secrets (a Dependabot run cannot read Actions secrets and gets an empty string, degrading silently), and falls back to `GITHUB_TOKEN` when they are absent — a push attributed to `GITHUB_TOKEN` creates no workflow run at all, so on the fallback path an auto-merged commit does not fire the post-merge `Headers live` probe. The file is byte-identical in every fleet repo that takes it.

## Laws

- Koalendar slug `windward-strategy` is hardcoded in `schedule.html`; CSP `frame-src https://koalendar.com` in `vercel.json`; change both together.
- The `/schedule` copy is deliberately different from the other divisions — "Forty-five minutes" and "Take the pilot aboard." where the siblings say thirty and "Book a call." Do not normalize it.
- The Golf flag ("I require a pilot") is six alternating bars with hardcoded fills (`#c9a25e` / `#202e4d`) repeated across six `<rect>` elements in both HTML files; only `--gf-stroke` is themed.
- Four `:root` blocks — an accent change touches all four. Never commit `.env.local` (`vercel link` drops an OIDC token there).
- `cleanUrls: true` maps `/schedule` → `schedule.html`. `.vercelignore` excludes `docs/`.
- The repo is public and `fonts/` is third-party. `fonts/OFL.txt` carries EB Garamond's upstream copyright line and the verbatim SIL OFL 1.1 text; LICENSE carves `fonts/` out of the proprietary notice. Adding or replacing a font updates both, with the copyright line read from the font binary's name table, never from memory.

## Declared gates

The machine-readable gate set. `scripts/fleet-conformance.sh` requires this block
and the workspace done-gate hook runs every `gate:` line before a session may
finish, so what runs is what is written here rather than what a hook guessed from
`package.json`. Each key states its own boundary: `gate:` runs at session end and
must be local and quick; `release:` runs before a pull request and may be slow;
`cadence:` is scheduled or needs the live machine and is run by neither.

```fleet-gates
gate: npx --yes html-validate@9 index.html
gate: jq -se 'length == 1 and (.[0] | type) == "object"' vercel.json
```
