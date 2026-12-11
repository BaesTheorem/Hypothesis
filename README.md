# Hypothesis (local clone)

Offline copy of <https://aella.lol/hypothesis>, a daily puzzle game based on Peter Wason's
1960 "2-4-6" experiment. Mirrored 2026-08-02.

**Not my work.** The game, the rule set, and the design are the original author's. This copy
is shared to reach people who'd bounce off the branding on the original site, so the game page carries no links back to it.

Her code, not mine, so there's no license file here and nothing in this repo is mine to
relicense. The archive UI described below is the only part I wrote.

Live at <https://baestheorem.github.io/Hypothesis/>.

## Run it

Open `index.html` in a browser, or use the link above. That's the whole thing.

```
open index.html
```

No build step and no server needed. Nothing is fetched over the network at runtime, so it
works on a plane.

## What's here

```
index.html      the entire game: markup, CSS, and JS all inline
fonts/          Fraunces + IBM Plex Mono, pulled off Google Fonts and vendored
  fonts.css     rewritten to point at the local .woff2 files
```

## How the game works under the hood

Worth knowing, because it explains why a static mirror is a complete mirror: there is no
backend. The whole thing is deterministic client-side code.

- 66 rules live in a `RULES` array in the page, spanning four domains: number triples,
  letters, emoji, and single words.
- The day's rule is picked by `dailyRuleIdx()`, which indexes a fixed shuffle (`PERM`,
  seeded with the literal string `"hypothesis-v1"`) by the number of days since 2026-07-06.
  So the puzzle rotates daily, on its own, offline, forever. Change the system date and you
  get a different puzzle.
- `PERM` visits all 66 rules before it repeats, so puzzles №1 through №66 are exactly the
  whole deck, once each.
- Exam questions come from `genExam()` off a `mulberry32` PRNG seeded with the date string,
  so everyone playing the same day gets the same exam.
- Progress lives in `localStorage.hypothesis`. Because this copy runs from `file://`, it
  gets its own storage origin and won't see or clobber any streak from the real site.

## Local modifications

### 1. Offline fonts

The `fonts.googleapis.com` stylesheet link now points at `fonts/fonts.css`, and the two
`preconnect` hints for Google's font hosts were dropped as dead weight.

### 2. Third-party branding removed

The promo banner, the footer link back to the origin site, and the origin URL appended to
the share string are all gone. The share string now ends with this build's own address,
https://baestheorem.github.io/Hypothesis/. The Peter Wason credit stays, since that
attributes the actual experiment the game is built on.

### 3. Rewritten intro copy

Two paragraphs instead of three. The original's "the rule is almost always simpler than it
looks" warning is gone, which makes the confirmation-bias trap a fair bit less telegraphed.

### 4. Puzzle archive (new)

The original exposes one puzzle per day and nothing else. There's a **Browse all 66
puzzles** button on the intro that opens a catalogue of the full deck, and an **All
puzzles** button on the results screen.

Design notes, since these were the decisions worth making:

- **Answers stay hidden.** A row shows its puzzle number, its domain, and *"not yet
  cracked"*. The rule description is only rendered once you've actually sat that puzzle's
  exam. Revealing all 66 descriptions would have been a one-line change and would also have
  destroyed the game.
- **The archive can't touch your daily streak.** `startGame(idx)` sets `archiveIdx`, and
  `reveal()` routes the result to either the daily record or `s.arch[idx]`, never both.
  Archive scores keep your best attempt per puzzle.
- **Today's row plays the real daily.** Clicking the row marked `today` calls `startGame()`
  with no argument, so you get the genuine daily exam and it counts for the streak. It's
  also the one row that can be revealed without an archive record, by reading the daily save.
- **Archive exams are seeded per-puzzle** (`"archive-"+idx`), not per-day. The original's
  `forceIdx` path mixed the date into the seed, which would have meant a recorded archive
  score referred to an exam that no longer exists the next morning.

The underlying `startGame(n)` console hook the original author left in for their own testing
still works, if you'd rather jump straight to rule index `n` (0–65).

### 5. Clickable masthead (new)

The title block is a home control. It carries button semantics and a focus ring, so it
works from the keyboard as well as the mouse.

It asks before it throws work away: leaving from the middle of a run with experiments or
exam answers on the board prompts first, and cancelling leaves the lab exactly as it was.
Leaving from a clean bench, the archive, or a finished game just goes, with no prompt for
nothing.

## Verified

Rendered under Playwright with every non-`file://` request hard-blocked, so a missed
dependency would fail the test rather than silently load from the network:

- No network requests attempted, no console or page errors, both font families loaded from disk.
- Full daily playthrough (lab bench → exam → all 8 answers → results) records a score and a streak.
- Archive renders all 66 rows across all four domains.
- Spoiler check: no rule description appears anywhere in the archive DOM before it's earned.
  Confirmed the check is real by re-running it after solving one, where it correctly finds
  the single revealed description.
- Completing an archive puzzle writes `arch` and leaves the daily streak keys untouched.
- Masthead returns home from the archive, a clean bench, and a finished game; prompts only
  when a run is in progress; cancelling the prompt preserves the lab log; reachable and
  activatable by keyboard.
