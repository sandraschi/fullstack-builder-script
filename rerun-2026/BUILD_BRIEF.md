# Build brief: single-script version

*For a fresh session on `fullstack-builder-script`, starting from the branch
`claude/repo-garden-script`.*

In 2025, one agent session produced `new-fullstack-app.ps1`, a single PowerShell
script that generates a fullstack app. Repeat the experiment with today's tools:
write one new script that generates Repo Garden, as described in
`rerun-2026/PRD.md`.

Another session is building the same PRD as a Copier template in the
`repo-garden` repo. Don't look at that repo: the two will be compared, and should
be independent.

## How to work
- Until your version is finished, don't open `new-fullstack-app.ps1`,
  `ANALYSIS.md`, `SUMMARY.txt`, `DISCUSSION.md`, or PR #2.
- Work on `claude/repo-garden-script`, or a new branch from it, only inside `rerun-2026/`, plus one workflow
  in `.github/workflows/` if you build the desktop feature. Don't open a PR.
- Follow the PRD's milestones in order. Finish, check and commit each one before
  starting the next.
- Milestones 1-3 must be excellent before any optional feature starts. If time or
  context runs short, stop after a finished milestone. Don't skip testing.
- Make design decisions yourself and record the important ones in
  `rerun-2026/DECISIONS.md`, one short paragraph each.
- Look at the garden often. Take screenshots at three zoom levels, in light and
  dark mode, with 10, 250 and 500 repos, and improve what looks generic.

## The script
- `rerun-2026/new-garden.ps1` is one self-contained PowerShell 7 file that runs on
  Windows, macOS and Linux:
  `./new-garden.ps1 -Name MyGarden [-OutputPath <dir>] [-Features ai,mcp,...]`
- It must be the source you maintain, not a wrapper around an archive or a
  download of the app.
- A disabled feature leaves no code, dependencies, routes or links behind. It
  rejects `voice` or `agents` without `ai`.
- Look up current stable versions in the registries and pin them exactly. Define
  ports once. Create secrets per app. Fail clearly when a tool is missing.
- The generated app has Docker Compose, CI, tests, a README, an `AGENTS.md`, and
  one command that lints, type-checks, tests and builds everything.

If PowerShell is missing, `packages.microsoft.com` has a `.deb` for it.

## Done means
Run these for real, using the demo garden and a fake GitHub API:
1. All acceptance checks in the PRD for the milestones you completed.
2. No features, all completed features, and each feature alone (with `ai` where
   needed): the check command passes.
3. In a browser: first launch, stroll, open a plant, set an intent, undo it, take
   Today's walk, and use the list view by keyboard only.
4. `docker compose up` reaches healthy on all services. If Docker isn't available,
   run the services directly and report this as not tested.
5. AI features: say whether each was tested with a real model or a mock.
6. Voice, if built: use a recorded WAV file as Chromium's microphone.
7. Desktop, if built: on a `windows-latest` GitHub Actions runner, build the NSIS
   installer, install, launch, log in, and uninstall. If Actions can't run,
   report this as not tested.

## Then compare with 2025
Once your version is committed, read the old script and `ANALYSIS.md` (the
corrected version is in PR #2 if that isn't merged). Write
`rerun-2026/COMPARISON.md`, one page at most: script size, files generated, which
feature combinations build, whether database and login work, test results and
security problems. Include where the 2025 version is better, and separate what you
ran from what you only read.

Push the branch and summarize: what works, what failed, what wasn't tested, and
what the owner should try by hand.
