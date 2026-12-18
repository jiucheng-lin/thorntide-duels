# Thorntide Duels

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000) [![rank](https://make.fun/badge/best-card-game-20261218-0000/jiucheng-lin/thorntide-duels/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000) [![reward](https://make.fun/badge/best-card-game-20261218-0000/jiucheng-lin/thorntide-duels/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

An original card duel, built for make.fun's **"Make the best card game"**.

Three rivals wait at the tide-table of a drowned garden: Mirella of the
Reeds, Captain Vex Marlowe, and the Thorntide Sovereign. Your deck is
dealt from four suits — ▲ Ember strikes, ◆ Leaf endures, ● Wave draws
deep, ✦ Star bends the rules. Every rival telegraphs their next move,
so each turn is a small puzzle: spend your three energy on damage, hide
behind block, mend, or set up a combo. Win a duel and draft one of
three new cards into your deck before the next, harder rival.

Everything is drawn and synthesised in code — no image, font or audio
files, no network requests. It plays offline in a desktop browser from
static files, with mouse and keyboard.

## How to play

- **Click a card** (or press `1`–`7`) to play it. The gold coin is its
  energy cost; you refill to 3 energy and draw a fresh hand each turn.
- **Read the intent** above your rival: strike, ward or mend, with the
  exact number. Block soaks damage before life does, for both sides.
- **Draft** after each victory: pick 1 of 3 cards from a 16-card pool
  and recover a little life. Your life total carries across all three
  duels, so greedy lines have a price.
- `Space` / `Enter` ends your turn, `M` mutes the WebAudio chimes.
- Score rewards damage dealt, combos within a turn, and finishing
  duels with life to spare.

## Layout

- `game/index.html` — the whole game: 16 original cards, three rival
  AIs with scripted intent patterns, deck drafting, HUD, floating
  damage numbers and WebAudio sound.
- `screenshots/` — four real renders of the game
  (`?shot=battle|draft|victory`, plus the title screen), showing the
  title, a mid-duel table with both hands and life totals, the draft,
  and the champion screen.
- `main.ts` — Node 22 entry point; copies `game/` and `screenshots/`
  to the output directory and writes `dossier.json` via
  `vendor/makefun-game.ts` (the kit library, unchanged).
- `serve.ts` — tiny static server for local play:
  `node serve.ts`, then open http://localhost:8080.

## Run

Open `game/index.html` in a desktop browser, or run `node serve.ts`.
No build step, no dependencies, no network.
