> **Historical version 1.0 snapshot.** This file records the site as of June 1, 2026. Read [CLAUDE.md](CLAUDE.md) for current behavior. The live site is a one-file interactive LOGON terminal. Vanilla JavaScript is allowed in that file. Sound uses the Web Audio API, and the site ships no audio files. The palette is blue phosphor. TIC-TAC-TOE is a hidden command.

# PROTOVISION GAMES

## Product and technical design document

### Version 2.0

> **Note on this document.** Version 1.0 was written as a retrofit after the
> initial static green-phosphor site shipped, to align `protovisiongames.com`
> with sibling Protovision projects (`jackslevel.com`, `brookesplate.com`).
> Version 2.0 updates this specification to match the live interactive WOPR
> terminal implementation. This remains a single static HTML file by design:
> most sections of the standard 22-section template do not apply, and those
> sections say so plainly rather than inventing scope. **The guiding rule is:
> keep it simple.**

---

# 1. Product overview

**PROTOVISION GAMES** is the studio landing page for Protovision Games. It is a
single static HTML file presenting an interactive retro CRT terminal inspired
by David Lightman's WOPR logon in the 1983 film *WarGames*.

Visitors land on a bare `LOGON:` prompt in glowing blue phosphor. Recognized
film commands (`HELP LOGON`, `HELP GAMES`, `LIST GAMES`, `JOSHUA`) print the
film's responses character by character with synthesized Web Audio teletype
blips. The game menu reproduces the film's titles (FALKEN'S MAZE through GLOBAL
THERMONUCLEAR WAR) as decorative entries alongside **BIG BANG SMUGGLERS** as
plain text. Typing `BIG BANG SMUGGLERS` triggers a 1980s *WarGames*-style
flashing mainframe character burst and forwards the browser to
`bigbangsmugglers.com`. A hidden `TIC-TAC-TOE` command unlocks a playable SVG
board with 0, 1, and 2 player modes.

The page is intentionally a curiosity and a calling card, not a web
application. It loads immediately, has zero runtime dependencies beyond one
webfont, and requires virtually no maintenance.

---

# 2. Users and personas

There is one informal persona.

### Visitor / curious passer-by
Someone who heard about Protovision Games, followed a link, or is exploring the
domain. Visitors who recognize *WarGames* get the joke immediately and can
discover the game list, the link to the studio's live game, and the hidden
Tic-Tac-Toe sequence.

There are no accounts, roles, admins, or logged-in states. The site stores no
user data.

---

# 3. Problems and goals

## Problem
Protovision needs a public face at its apex domain that signals a games studio,
expresses studio personality, and links to live products without requiring
ongoing engineering.

## Goals
- Establish the studio's presence at `protovisiongames.com`.
- Express the brand: retro, playful, *WarGames*-literate, understated.
- Surface live studio games as links in the WOPR game menu.
- Cost effectively nothing to run and maintain.

## Non-goals
- Not a marketing site, blog, store, or portfolio CMS.
- No analytics funnel, lead capture, or SEO program.
- No per-game detail pages; games link out to their own sites.

---

# 4. Scope

The site is complete in its current single-file form.

## Included
- One CRT-terminal landing page (`index.html`).
- Interactive `LOGON:` prompt with verbatim *WarGames* responses and disconnect
  reset on unrecognized input.
- Decorative *WarGames* game list plus live studio game links.
- Hidden `TIC-TAC-TOE` game (0, 1, and 2 players) rendered on an inline SVG
  board, including the uninterruptible 0-player stalemate climax.
- Synthesized Web Audio feedback (teletype printout blips, carrier-drop noise,
  and white-out tone) with zero audio asset files.
- CRT visual treatment (scanlines, vignette flicker, blinking cursor, blue
  phosphor glow) and `prefers-reduced-motion` support.
- Responsive layout with a 600px mobile breakpoint and off-screen input for
  touch keyboards.

## Excluded (deliberately)
- A build step, toolchain, bundler, or framework.
- External JavaScript libraries or audio/image asset files.
- Multiple pages or client-side routing.
- Backend services, databases, auth, forms, or APIs.
- Content management; edits are made directly in `index.html`.

---

# 5. Feature set

- **Interactive `LOGON:` prompt.** Starts in the upper-left corner with a
  blinking block cursor. Recognizes `HELP LOGON`, `HELP GAMES`, `LIST GAMES`,
  `JOSHUA`, `BIG BANG SMUGGLERS` (or `BIGBANGSMUGGLERS`), and `TIC-TAC-TOE`
  (case-insensitive; also `TIC TAC TOE` and `TICTACTOE`). Any other input prints
  `IDENTIFICATION NOT RECOGNIZED BY SYSTEM` and `--CONNECTION TERMINATED--`,
  plays a synthesized carrier drop, blanks the screen, and resets to `LOGON:`.
- **Game list and game launch.** Printed by `LIST GAMES` and `JOSHUA` as plain
  text with no clickable links. Typing `BIG BANG SMUGGLERS` triggers a flashing
  1980s mainframe hacking burst (`launchBBS()`) with synthesized computer chirps
  and CRT phosphor flashes, then prints `ACCESS GRANTED` and forwards the
  browser to `https://bigbangsmugglers.com`. Under `prefers-reduced-motion:
  reduce`, the rapid flashes are skipped and the page transitions calmly to
  `ACCESS GRANTED` before redirecting.
- **Hidden Tic-Tac-Toe.** Prompts `NUMBER OF PLAYERS:`:
  - `2`: X and O alternate by typing 1-9 or clicking/tapping squares.
  - `1`: Human plays X against Joshua (heuristic opponent: win, block, center,
    corner, fallback).
  - `0`: Joshua plays itself with memoized optimal minimax, forcing stalemates
    at accelerating speed until the screen bleaches white, cycles through the
    film's war scenarios (`WINNER: NONE`), prints "A STRANGE GAME...", and
    returns to `LOGON:`. Uninterruptible during execution.
  - `ESC` exits `NUMBER OF PLAYERS` or any 1/2-player game back to `LOGON:`.
- **CRT effects (inline CSS).** Scanline overlay, radial vignette with subtle
  flicker, blue phosphor text-shadow glow, and reduced-motion fallbacks.
- **Responsive input.** Single breakpoint at 600px adjusts font size and
  padding. An off-screen `<input>` opens mobile keyboards without scrolling the
  viewport, and stays dismissed when tapping board squares on touch devices.

Adding a newly shipped game means adding its title to the `GAMES` array and a
matching command branch in `respond()` in `index.html`.

---

# 6. User flows

1. Visitor opens `protovisiongames.com` and sees a bare `LOGON:` prompt.
2. Visitor types a recognized command (`JOSHUA` or `LIST GAMES`) and sees the
   terminal type out the game list.
3. Visitor types `BIG BANG SMUGGLERS`, watches the 1980s WOPR breakthrough flash
   sequence, and is forwarded to `https://bigbangsmugglers.com`.
4. Curious visitors who know the film can type `TIC-TAC-TOE` to play or trigger
   the 0-player sequence.

---

# 7. Data model

None. There is no data layer. Game titles and scenario strings live as inline
arrays in `index.html`. If a data model is ever needed, reconsider whether the
project has outgrown its premise.

---

# 8. Architecture

```mermaid
graph LR
    REPO["GitHub repo\nthegregstengel/protovisiongames.com\nmain branch"] -->|GitHub Pages auto-serve| LIVE["protovisiongames.com\n(index.html)"]
    LIVE -->|outbound link| BBS["bigbangsmugglers.com"]
```

Push to `main` and GitHub Pages serves the static file at the custom domain.
There are no other moving parts.

---

# 9. Tech stack

| Layer | Technology | Notes |
| --- | --- | --- |
| Markup | HTML5 | Single file (`index.html`) |
| Styling | CSS3 (inline `<style>`) | CRT effects, animations, responsive |
| Scripting | Vanilla JS (inline `<script>`) | Terminal state machine, Web Audio, SVG board |
| Font | VT323 (Google Fonts) | Terminal typeface |
| Framework | None | Zero dependencies |
| Build | None | No toolchain |
| Hosting | GitHub Pages | Custom domain via `CNAME` |
| CI/CD | Push to `main` | No pipeline |

**Color palette:** Blue phosphor (`#9ec9ff` text with `#3d8bff` bloom, `#e6f1ff`
links) on near-black (`#020308`). Not green phosphor and not a navy background.

---

# 10. API requirements

None. The site neither exposes nor consumes any API.

---

# 11. Security and permissions

Minimal by construction: there is no server, no persistence, and nothing to
authenticate or authorize.

- Navigation to studio games uses explicit hardcoded URLs (currently
  `https://bigbangsmugglers.com`).
- User input is rendered exclusively via `textContent` (never inserted as HTML),
  preventing XSS.
- Zero third-party scripts (only the Google Fonts stylesheet).
- HTTPS is provided by GitHub Pages.

---

# 12. UI/UX direction

## Philosophy
Evoke a 1983 mainframe terminal. Restraint is the aesthetic: emptiness, timing,
and phosphor glow do the work.

## Characteristics
- Upper-left terminal column (`max-width: 640px`), not centered.
- Glowing light-blue phosphor on near-black with scanlines and radial vignette.
- Blinking block cursor at a bare `LOGON:` prompt.
- No chrome, navigation, footer, or headings.
- Inline SVG Tic-Tac-Toe board styled like the WOPR big board (thick periwinkle
  strokes on black inside a white border).

---

# 13. Theme and branding

- **Reference:** WOPR / *WarGames* (1983).
- **Tone:** Playful, retro, hacker-literate, understated.
- **Personality:** The studio is in on the joke and does not over-explain.
- **Naming convention:** Protovision hosts and services carry *WarGames* names
  (WOPR, Joshua, Crystal Palace). This site is the public expression of that
  theme.

---

# 14. Admin and moderation

Not applicable. No users, no content submission, and no moderation surface.

---

# 15. Notifications

Not applicable. The site sends nothing.

---

# 16. Analytics

None, by choice. If basic traffic insight is ever needed, add a privacy-friendly
cookieless option only when there is a specific question to answer. Default is
no analytics.

---

# 17. Monetization

None. This is a studio calling card; revenue lives in the games it links to.

---

# 18. Integrations

- **Outbound links** to studio game sites (currently `bigbangsmugglers.com`).
- **Google Fonts** for the VT323 webfont.

No other integrations exist or are planned.

---

# 19. Deployment and operations

- **Hosting:** GitHub Pages, custom domain `protovisiongames.com` via `CNAME`.
- **Deploy:** `git push origin main` serves immediately. No build, preview, or
  staging environment.
- **Branching:** Changes go directly to `main`.
- **`.nojekyll`** disables Jekyll processing on GitHub Pages.
- **Operational burden:** Effectively zero. No secrets, environment variables,
  or runtime infrastructure beyond GitHub Pages.

---

# 20. Testing plan

Manual browser verification: open `index.html`, confirm `LOGON:` commands,
carrier-drop reset, the live outbound link, Tic-Tac-Toe (0, 1, and 2 players,
plus `ESC` exits), sound synthesis, reduced-motion behavior, and the 600px
mobile layout. No automated test suite is required for a single static file.

---

# 21. Legal and compliance

Minimal. No personal data is collected or processed. The *WarGames* game titles
and dialogue are used as an affectionate homage, not a commercial product claim.

---

# 22. Roadmap

## Steady state
- Keep the site live and minimal.
- Add the title to `GAMES` and a matching launch command in `respond()` when a
  new studio game ships.

## Allowed evolution (only if a real need appears)
- Optional cookieless analytics snippet.
- Small visual, audio, or accessibility polish within the single-file budget.

## Explicitly off the table (unless the project's premise changes)
- Frameworks, build steps, multiple pages, backends, or a CMS. Any of these
  signals the site is outgrowing its original purpose.

---

# Final note

The strongest version of `protovisiongames.com` stays true to its constraint: a
single HTML file that loads immediately, nails the reference, and points to the
games that matter.
