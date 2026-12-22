# Repo Garden: product requirements

Version 1.0, ready to build, 2026-12-22

## 1. In one paragraph

Repo Garden shows all your GitHub repositories as a living garden. Each repo is a
plant whose shape reflects its real condition: growing, flowering, drooping or
resting. You stroll through it, see at a glance what needs care, and tend a few
plants at a time. AI helpers can look around and suggest work, but nothing leaves
the garden without your approval.

## 2. The problem

Someone with a few repos can keep them in their head. Someone with 200 can't.

- GitHub's list is sorted by last push. One bulk update across every repo makes
  everything look equally fresh, so the list stops telling you anything.
- Real problems hide in the crowd: failing builds, unanswered issues, READMEs
  that describe something the code no longer does.
- Finished experiments look the same as neglected projects, so the whole list
  feels like a pile of guilt.

## 3. Who it's for

**Main user:** a prolific solo developer with 50-500 repos, many of them
experiments or variations on a theme, often built with AI agents.

**Visitor:** anyone the owner shares a read-only view of their public garden with.

**Not for:** teams managing work. This isn't a project tracker, a CI dashboard
or a productivity score.

## 4. Principles

1. **Beautiful first, honest always.** Every visual detail stands for something
   real, and one click explains it in plain words.
2. **No guilt.** Resting is a healthy state. No streaks, scores or red badges.
3. **A few things at a time.** Suggest five plants to tend, never 200.
4. **Useful without AI.** The garden, health model and tending work with every
   AI feature turned off.
5. **You hold the shears.** Anything that changes GitHub needs your approval of
   the exact content.

## 5. What you can do

### 5.1 See the garden
- Pan and zoom through a landscape of beds. Zoomed out, you see beds and their
  overall health. Zoomed in, you see single plants, then their details.
- Beds are suggested from name patterns first (for example every repo ending in
  `-mcp`), then topics, then language. You can rename, merge and rearrange them.
  A bed with more than about 40 plants is split into smaller ones by topic.
- The season and time of day follow the calendar, as decoration only.
- Search, filter, and switch to a plain list with exactly the same information.
- Export a view as an image, a "postcard".

### 5.2 Understand a plant
Clicking a plant opens a card with its description, condition, the reasons for
it with dates and links, recent real work, open issues and pull requests, your
notes, and its history.

### 5.3 Tend it
- Set your **intent**: growing, resting, experiment or herbarium.
- Add notes and small tending tasks.
- Snooze a concern, with a reason and an end date.
- Undo any of these.

### 5.4 Today's walk
The home view suggests up to five plants worth attention, each with one reason
and one small next step. Skipping is fine and has no consequences.

## 6. The health model

Health is calculated by fixed rules, never by AI, and the same data always gives
the same plant.

### 6.1 What you see and what it means

| You see | It means |
|---|---|
| Species | Main language |
| Size | Amount of real work over the repo's life, on a log scale |
| Fresh green growth | Real work in the last 30 days |
| Flowers | A release in the last 90 days |
| Drooping | Default branch failing CI for more than 7 days |
| Weeds | Issues or pull requests from others, unanswered for over 30 days |
| Yellow leaves | A documentation or maintenance concern (6.4) |
| Seedling | Created in the last 30 days |
| Bare but healthy, with a small sign | You marked it as resting |
| Pressed flower in the herbarium | Archived on GitHub, or placed there by you |

A repo that is merely quiet is shown as quiet, never as dying. Missing data, such
as no CI at all, is shown as unknown, never as a problem.

### 6.2 Real work and rain
A bulk change is one made to many repos at once. It shows as **rain** passing
over the affected beds and doesn't count as growth.

A commit counts as bulk when either is true:
- its author is a known bot
- the same author made commits with the same normalized message in at least 5
  repos, with no more than 15 minutes between one repo and the next. There is no
  limit on the total length, so a slow update across hundreds of repos is still
  one rain event.

These limits are configurable. The owner can reclassify a rain event, and the
plants update to match. Known limit: bulk edits with a different message for each
repo look like real work, so the model also flags "many repos pushed within
minutes" for the owner to classify, without deciding by itself.

### 6.3 Intent changes the rules
Resting and experiment repos never droop or appear in Today's walk, except for a
security concern. Herbarium repos are left out entirely.

### 6.4 Concerns found without AI
- No README, or one with fewer than 50 words
- README or agent docs mention a file that doesn't exist in the repo
- No license on a public repo
- Security alerts, if the token is allowed to read them

## 7. The action layer

Every action is defined once, with its input schema, required permission and risk
level. The web UI, chat, voice, agents and MCP all use that definition.

| Action | Risk |
|---|---|
| Search, view and explain plants, beds and rain | None |
| Set intent, notes, beds, tending tasks, snoozes | Low, can be undone |
| Refresh from GitHub | Low |
| Create a GitHub issue | High, leaves the garden |

High-risk actions always show the exact repo, title and text, and need approval
in the app. Approval covers that exact content once. An audit log records who did
what, when, and through which channel. Creating a GitHub issue can't be undone,
and the approval screen says so.

## 8. Optional features

- **`ai`: ask the garden.** "Which of my experiments did I touch only once?"
  "What is this repo for?" Answers link to their sources. Works with a local
  model through Ollama, or with OpenAI or Anthropic. Includes evals.
- **`agents` (needs `ai`): garden helpers.** Scheduled jobs described in plain
  language. Three come ready-made:
  - *Weekly walk:* a short summary and five suggestions
  - *Label check:* compares READMEs with the actual files and drafts an issue
  - *Twin finder:* spots repos that seem to do the same thing

  Jobs survive restarts, never repeat an action after a retry, wait in an
  approval inbox when needed, and have a log, spending limit and stop button.
- **`mcp`: garden tools for other agents.** An authenticated MCP server, so a
  coding agent can ask what needs tending. It can request high-risk actions,
  but only the owner can approve them in the app.
- **`voice` (needs `ai`): a guided walk.** Live spoken conversation, with
  interruption and a transcript. The view moves to the plants being discussed.
  Local mode uses faster-whisper, Ollama and a small ONNX voice.
- **`desktop`: a garden on your desk.** A Tauri 2 thin client for Windows with an
  NSIS installer, a tray icon, and notifications when approval is needed.

## 9. Privacy and security

- The owner creates the only account on first launch. There is no open sign-up.
- GitHub access uses a fine-grained token, read-only by default. Write access to
  issues is a separate, optional step.
- Tokens are encrypted at rest, never sent to the browser and never logged.
- The visitor view is served live and is off by default. It's a separate,
  read-only service, and the only part that needs to face the internet:
  - The main app publishes approved fields of public repos to a separate set of
    tables. The visitor service's database account can read only those tables.
  - It has no GitHub token, login, AI features or actions, and can't reach the
    main app.
  - It shows no notes, intents, counts or other hints of private repos. Rain
    events mention only the public repos they touched.
  - A repo disappears if it becomes private, or if GitHub hasn't confirmed it's
    public in the last 24 hours. When in doubt, it's hidden.
  - The owner can hide any public repo, preview the visitor view, and switch it
    off with one click.
  - Responses are cached and rate-limited.
- Private repo content goes to a cloud AI provider only after the owner opts in.
- Repo text is untrusted. Instructions found in a README, issue or commit are
  treated as content, never followed. Permissions, approvals and spending limits
  are enforced by the backend, not by prompts.

## 10. Quality bar

- **Scale:** 500 repos. The garden is usable within 3 seconds on a normal laptop,
  and panning stays smooth.
- **Sync:** a first sync of 250 repos takes under 10 minutes and stays within
  GitHub's rate limits. It can resume, and shows its progress. Later syncs
  fetch only what changed.
- **Accessibility:** WCAG 2.2 AA. Full keyboard use, reduced-motion support, no
  meaning carried by color alone. The list view is a complete equivalent.
- **Stability:** a plant keeps its place and basic shape between visits.
- **Offline from GitHub:** the last known garden still works, with its age shown.

## 11. Look and feel

A botanical illustration that happens to be alive: fine lines, soft paper tones,
restrained color, and generous space. Closer to an old herbarium plate than to a
farming game. Movement is slow and subtle. Dark mode is the garden at night, not
inverted colors.

Plants are drawn by code from the repo's data, so no two look alike and no image
files are needed.

## 12. Technical direction

- React, TypeScript and Vite; FastAPI; PostgreSQL. A typed API client is
  generated from the backend's OpenAPI schema.
- Background jobs run on PostgreSQL. No Redis unless a real need appears.
- The visitor view runs as its own service on its own port, reusing the garden's
  drawing code. The setup guide explains how to expose only that port.
- **Demo garden:** a fixed, invented set of 250 repos, including private ones,
  rain events, failing builds and hostile README text. It needs no GitHub token
  and powers the tests, screenshots and first-launch tour.

## 13. Not in the first version

GitLab or Forgejo, several owners, pull requests written by agents, automatic
fixes, webhooks, mobile apps, and social features.

## 14. Milestones

1. **Soil:** login, database, action layer, demo garden, list view
2. **Garden:** GitHub sync, health model, rain, plants, beds, plant cards
3. **Tending:** intents, notes, Today's walk, undo, visitor view, postcards
4. **Conversation:** `ai` with evals, then `mcp`
5. **Helpers:** `agents` and the approval inbox
6. **Senses:** `voice`, then `desktop`

Milestones 1-3 are the product. Everything after is optional.

## 15. Acceptance checks

1. With the demo garden, the same data produces the same garden twice.
2. A bulk change to 200 repos appears as rain, and no plant grows because of it.
3. Every visible condition has a reason that links to its evidence.
4. A repo marked as resting never appears in Today's walk without a security concern.
5. The visitor view reveals nothing about private repos, including through its
   API, counts, search, rain events and exported postcards. Its database account
   is refused when it tries to read any private table. A repo that turns private,
   or can't be confirmed as public, disappears.
6. Hostile README text can't trigger an action or change an approval.
7. An issue is created once, with exactly the approved text, even after a retry
   or restart. Tested against a fake GitHub API.
8. The same action gives the same result and permission errors through the UI,
   chat and MCP.
9. The list view allows everything the garden view does, using only a keyboard.
10. With 500 repos, the speed targets in section 10 are measured and reported.

## 16. How we'll know it worked

After a month: the owner still opens it weekly without being reminded, has set an
intent for most repos, and has fixed or peacefully retired things they had
forgotten about.
