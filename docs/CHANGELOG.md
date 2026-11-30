# Changelog

Newest first. Each entry is tagged with who made it:

- **[itzyagirlalessia]**: changes made through ChatGPT/Codex
- **[Wilmer]**: changes made through Claude Code

Keep entries to one line. Add yours at the top of today's date (create the date heading if needed).

## 2026-11-30

- **[Wilmer]** Profile Studio HTML and CSS can now each be up to 10,000 characters (was 6,000).
- **[Wilmer]** Whole-card CSS can use the banner and avatar pictures as backgrounds anywhere (`var(--banner-image)`, `var(--avatar-image)`), and member CSS now always overrides Lobby's default card look.
- **[Wilmer]** Profile popups can use the full window height, so long whole-card profiles fit without scrolling on Full HD screens.
- **[Wilmer]** Profile Studio now uses nearly the full window height, so the live preview shows a whole profile card without scrolling.

## 2026-11-25

- **[Wilmer]** Whole-card profile designs now grow to their full height (also when a section is opened), so the profile popup has a single scrollbar.
- **[itzyagirlalessia]** Promoted Wilmer’s whole-card HTML/CSS option to the main site.
- **[Wilmer]** Profile Studio can now style the whole profile card with HTML/CSS (sandboxed), while the real name, badges and buttons stay outside it.
- **[itzyagirlalessia]** Room mentions show the selected member’s display name in drafts and messages and deliver to their account.
- **[itzyagirlalessia]** Promoted Wilmer’s Profile Studio code switch and two-user browser test to the main release.
- **[Wilmer]** Profile Studio's HTML / CSS tab now shows one code box with an HTML / CSS switch instead of two boxes.
- **[Wilmer]** Added the optional browser smoke test in `scripts/smoke/` (two signed-in users through the real UI), documented in the README.
- **[itzyagirlalessia]** Made the Lobby Admin badge visible to everyone in a room’s People list and on admin profile cards, including profiles opened through Friends and DMs.
- **[itzyagirlalessia]** Added support for granting additional Lobby admins while preserving existing role and username settings.
- **[itzyagirlalessia]** Fixed shared message links on fresh browsers, reciprocal friend request feedback, losing new DM drafts after a slow send, and staging tab titles.

## 2026-11-23

- **[Wilmer]** Added an optional `DUO_ALLOWED_EMAILS` lock so only invited accounts can use a private site such as Lobby Staging.
- **[itzyagirlalessia]** Added a private staging deployment workflow and a visible staging label in Lobby.

## 2026-11-22

- **[itzyagirlalessia]** Added a one-time What’s New notice for new and returning members, with release highlights available again from Help.

## 2026-11-21

- **[itzyagirlalessia]** Added Profile Studio with live visual and HTML/CSS editing, plus resizable navigation and shared channel spacers.
- **[itzyagirlalessia]** Added local calendar date labels to room messages, DMs, and scheduled messages.
- **[itzyagirlalessia]** Added Lobby sign-out and guided ChatGPT account switching, with rooms and drafts saved separately by account.
- **[itzyagirlalessia]** Made Spotify sign-in and track requests compatible with Lobby’s hosting runtime.
- **[itzyagirlalessia]** Fixed the Spotify sign-in return flow when browsers omit the connection cookie, and showed specific errors when Spotify denies access.
- **[itzyagirlalessia]** Added a Spotify listening card to room profiles, with shared tracks and optional live playback progress.

## 2026-11-18

- **[Wilmer]** Split the 2,700-line `app.js` into 12 feature modules (see the code map in `AGENTS.md`); no behaviour changes.
- **[Wilmer]** Faster loading and lighter polling: Pluma image 1.36 MB → 0.37 MB, unchanged files are no longer re-downloaded, fewer database calls per room refresh, and duplicate device sessions no longer count toward the 100-person room limit.
- **[Wilmer]** Fixed joined rooms disappearing in new sessions: signed-in accounts now get their rooms back automatically, without the invite link.
- **[Wilmer]** Fewer GitHub Actions runs: removed the notify workflow (Claude posts the comment itself) and stopped double checks on pull request branches.
- **[Wilmer]** Pull requests now get an automatic comment tagging itzyagirlalessia with the changes on every push and merge.
- **[itzyagirlalessia]** Renamed the app Lobby, created Pluma the purple moth mascot, and updated the app branding, Terms and Copyright pages.
- **[Wilmer]** Added this changelog.
- **[itzyagirlalessia]** Added a safe GitHub pull helper and shared Codex/Claude collaboration rules (`AGENTS.md`, `CLAUDE.md`).
- **[itzyagirlalessia]** People list now shows one entry per account; workspace updates stay synced to GitHub.
- **[itzyagirlalessia]** Uploaded the full app source, database migrations and automated checks.
- **[itzyagirlalessia]** Documented the app source and hosting requirements.
