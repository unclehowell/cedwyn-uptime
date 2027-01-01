# agent.md — cedwyn-uptime (Uptime change log monitor)

Rules for every agent that edits this repo. Follow them without exception.
Only the owner can waive a rule, and only if the owner says so in clear words.

## Scope

- This repo holds one webapp: the Uptime change log at `/uptime/`
  (apex `bucklerfamily.estate/uptime/`, mirror `cedwyn.bucklerfamily.estate/uptime/`).
- Only these files belong in this repo: `public/index.html`, `VERSION`, `CHANGELOG.md`,
  `README.md`, `agent.md`.
- `uptime.json` is not in this repo. The Cloudflare Worker `ghf-watch` serves it at
  `/uptime/uptime.json`. Do not bundle or invent live data.
- The page shows only what `uptime.json` returns. If the data cannot be read, the page
  shows the empty state. It never shows sample or made-up checks.

## SOP for every change (rigid)

1. **PR only.** Make changes on a branch and open a pull request to `main`. Never commit
   straight to `main`.
2. **One PR.** If a pull request is already open, update that same pull request. Do not
   open a second or parallel pull request, and do not redeploy a preview for a change
   that belongs in the open pull request.
3. **Same-PR docs.** Every change updates `CHANGELOG.md`, `README.md` and, when a rule
   changes, `agent.md` in the same pull request.
4. **Version.** Use semver. Bump `VERSION` and the version in `public/index.html`
   (`app-version` meta, `data-version`, the pill and the version-history row) together.
5. **Cloudflare preview before deploy.** Regenerate the Cloudflare preview for the pull
   request and give the owner the URL. Send no URL to the owner until the page is live
   and rendered-verified on both the apex and the github.io mirror.
6. **Owner approval for merge and deploy.** Do not merge, deploy, send email, pay, or
   change an account without the owner's approval. One approval bundle only:
   ask all questions in one message, never repeat the prompt.
7. **Auto-merge is allowed only after 4 hours idle.** The 4-hour timer resets on any new
   activity (commit, comment, review). Do not turn on auto-merge and do not merge while
   anything is still open.
8. **Merge, then re-release.** After the owner merges, re-release with a `+0.0.1` bump
   (v2.0.1 is staged) and a matching CHANGELOG entry.
9. **Rollback plan in the PR.** Every pull request states how to roll it back (see
   `Rollback` below when it applies).
10. **Squash test commits.** Remove test commits before review. Keep one clean commit
    on the branch.
11. **Report blockers and questions to Muse, not around Muse.** Ask Muse for the next
    piece of work. Do not duplicate work that Muse already has.

## WebMCP guardrails

These rules apply until the Muse Chats API and its WebMCP manifest are published, and
stay in force afterwards. When the API is published, adopt the manifest and keep this
section as the local copy.

- Use each tool and tracker with judgment; stay within quota. Do not bypass a locked partition under any condition.
- Catalogue scope is Parcel A, B, A1 and C only. Everything else stays in Kissed Frogs
  quarantine. Do not read, write or move data outside that scope.
- Say the status of the two databases on every report. Never mix them silently.
- Dashboard landings show gauges and bars only. Do not add other chart types or tables
  unless the owner asks.
- Use "suspected", not "alleged".
- Never use Proton. Never use "Tab". Never sign as Tab.
- No secret, key or token in chat, in a file, or in a commit. Keys live in the project
  secrets store only.
- Send no URL to the owner until the page is live and rendered-verified on the apex and
  the github.io mirror.
- No merge, deploy, email, payment, or account change without owner approval.
- One approval bundle per cycle. Never repeat a prompt.
- Locked partitions stay locked. Read the guardrails before each cycle.

## Rollback (v2.0.1)

v2.0.1 changes only static files: `public/index.html`, `VERSION`, `CHANGELOG.md`,
`README.md`, `agent.md`. There is no schema, data or Worker change, so rollback is safe.

To roll back after merge:

1. Open one revert pull request against `main` that restores the v2.0.0 files:
   `git revert <merge commit>` (or copy `public/index.html`, `VERSION`, `CHANGELOG.md`,
   `README.md` from `main` commit `f2827859d6852358b0da8a2ff79840bf5f41c9ef`).
2. Bump `VERSION` and the page version to `2.0.2` and add a CHANGELOG entry that says
   what was rolled back. Do not reuse 2.0.1.
3. Refresh the Cloudflare preview, give the owner the URL, and get approval before
   merge. Do not deploy without approval.
4. The `ghf-watch` worker and `uptime.json` are untouched by rollback. A 404 from the
   worker is a separate upstream issue; report it, do not work around it in this repo.
