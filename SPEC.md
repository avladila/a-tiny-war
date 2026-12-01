# A Tiny War: Game Spec (v1)

Working title: **A Tiny War**. Store name to be decided later.

## 1. Concept

A 2-minute mobile card duel based on the Romanian game Război (War). It keeps the ranks-and-ties feel of the original, but every round has real decisions: where to place your cards, when to spend a double token, and how many cards to risk in a tie. Players should feel their choices matter and get a tense reveal every round.

## 2. Platform and tech

- Portrait only. Android first, iOS later (wrapped with Capacitor, built in the cloud).
- Plain HTML, CSS and JavaScript. No frameworks, no build step, no external dependencies.
- `index.html` lives in the repo root so GitHub Pages can serve it.
- Files:
  - `index.html`
  - `styles.css`
  - `src/rules.js` (pure game logic, no DOM access)
  - `src/ai.js` (opponent)
  - `src/ui.js` (rendering and input)
  - `src/main.js` (wiring)
  - `tests/rules.test.js` (run with `node --test`)
- Rules logic must never touch the screen. The UI must never contain rules.
- v1 is one player against an AI. No online play, accounts, ads or purchases.

## 3. Rules

**Deck.** Standard 52 cards. Shuffle and deal 26 to each player as their own face-down deck. Ranks run from 2 (lowest) to Ace (highest, value 14). Suits are cosmetic and never affect results.

**Match.** 5 rounds. Most points after round 5 wins.

**Round.**

1. **Draw.** Each player draws from their own deck until holding 5 cards.
2. **Place.** Each player secretly places 3 cards face-down, one in each lane (left, middle, right). The 2 other cards stay in hand as the **reserve**. A player may also place up to 1 **token** on any lane, if they have one left. Each player gets 2 tokens per match.
3. **Confirm.** The player taps Confirm. The AI locks in instantly.
4. **Reveal.** Lanes flip one at a time, left to right, with a short pause between them. Tokens are revealed with their lane.
5. **Resolve each lane.** The higher rank wins the lane. Equal ranks trigger a WAR.
6. **WAR.** Both players secretly commit 1 or 2 cards from their reserve (0 if the reserve is empty). The higher sum of committed ranks wins the lane. If the sums are equal, the lane is a draw and nobody scores. Committed cards are spent. If several lanes tie, resolve WARs left to right. Cards spent in an earlier WAR are no longer available.
7. **Score.** A lane is worth 1 point plus 1 for every token placed on it (by either player). The winner of the lane takes the points. A drawn lane scores nothing. Tokens are spent after the round, whether or not the lane was won.
8. **Cleanup.** Placed and committed cards are discarded. Unused reserve cards stay in hand. The next round draws back up to 5.

**Deck size check.** The most cards a player can use in a round is 5 (3 placed and 2 committed), so 5 rounds use at most 25 of the 26 cards.

**Match end.** The player with more points wins. If tied, the player who won more lanes overall wins. If still tied, the match is a draw.

## 4. Screen layout and symmetry

Symmetry is a hard requirement, not a nice-to-have.

- Portrait layout, one vertical center axis. Everything is centered on it.
- One grid, top to bottom. Mirrored rows have identical heights and spacing:
  1. Opponent info bar (name, score, tokens left)
  2. Opponent hand (5 face-down cards)
  3. Opponent lane slots (3 slots)
  4. **Center strip** (round counter, status text, Confirm button)
  5. Player lane slots (3 slots)
  6. Player hand (5 face-up cards)
  7. Player info bar (mirror of row 1)
- The 3 lanes are columns. The middle lane sits exactly on the center axis, and the left and right lanes are equal distances away. Each lane has a token spot for each player, mirrored above and below.
- All cards are the same size everywhere. The card size comes from CSS variables based on the viewport so it fits any phone. No scrolling.
- Respect safe-area insets (notches, rounded corners).
- Text is centered. Buttons in the same group have the same width and height.
- Controls: tap a card in your hand, then tap a lane slot. Tap a placed card to return it. Tokens: tap a token, then tap a lane. No drag-and-drop in v1.

## 5. Menu

- Game title, centered.
- Three buttons, same width and height, equal spacing, centered: **Play**, **How to Play**, **Sound on/off**.

## 6. Game feel (milestone M3)

- Lane-by-lane reveal with a pause, and a stronger animation on a WAR.
- Win-streak counter across matches (resets on a loss).
- Near-miss highlight when a lane is lost by exactly one rank.
- Screen shake on WAR, simple sound effects.
- Everything stays quick. A match should take about 2 minutes.

## 7. Art

- M1: cards drawn with CSS only (white rounded rectangle, rank and suit symbol, a solid pattern for card backs).
- M3: one free asset pack with a license that allows commercial use, one consistent color palette, no custom drawing. Keep a `CREDITS.md` listing every asset and its license.

## 8. Milestones

- **M1:** playable in the browser, one player vs a random bot, CSS cards, full rules and scoring, menu, tests for the rules.
- **M2:** smarter AI opponent.
- **M3:** art, animations, sounds, win-streak.
- **M4:** publish with GitHub Pages and test on a phone.
- **M5:** Android build.
- **M6:** iOS build via a cloud Mac.

## 9. Not in v1

Suit powers, between-round drafting, online play, accounts, ads, purchases, drag-and-drop, extra game modes.

## 10. Working agreement for AI tools

- Read this whole file before every task.
- Do only the task requested. No extra features, no restructuring, no renaming.
- Do not change the rules or layout described here unless explicitly asked.
- If something is unclear, pick the simplest option and list your assumption at the end.
- Keep game rules in `src/rules.js` and rendering in `src/ui.js`.
- `node --test` must pass before finishing.
- Reply in at most 5 lines: what changed, which files, how to run it.
