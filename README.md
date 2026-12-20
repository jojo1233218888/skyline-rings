# Skyline Rings

![make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)
![rank](https://make.fun/badge/best-flight-game-20261219-1200/jojo1233218888/skyline-rings/rank.svg)
![reward](https://make.fun/badge/best-flight-game-20261219-1200/jojo1233218888/skyline-rings/reward.svg)

A tiny single-file flight game built for the make.fun bounty
[Make the best flight game](https://make.fun/bounty/best-flight-game-20261219-1200).

Fly a chase-camera plane over procedurally generated terrain, a river and a
runway, and thread 14 glowing rings before the clock runs out. Each ring adds
6 seconds. The HUD shows altitude, speed, heading and throttle, with the
aircraft in frame and its instruments lit.

## How to play

Serve the `game/` folder with any static HTTP server (or run `node serve.ts`
and open http://localhost:8080), or open `game/index.html` directly in a
desktop browser. The game auto-starts on load — no click needed. No build
step, no network requests, no external resources, no dependencies, no
localStorage/cookies. Append `?demo=1` to the URL for an autopilot demo flight.

Controls:

- Arrow keys / A, D — roll and pitch
- Mouse (or touch drag) — steer
- W / S — throttle up / down
- Space — boost
- R — restart

## Repository layout (make.fun kit format)

- `main.ts` — hand-in program: copies `game/` and `screenshots/` to `/output`
  (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via `buildDossier`
- `vendor/makefun-game.ts` — the official kit library, unchanged
- `game/index.html` — the complete playable game (HTML/CSS/JS in one file,
  ~14 KB, well under the 1 MiB cap)
- `screenshots/` — four real screenshots (1280×720 JPEG, each under 256 KiB)
  captured by running the game headlessly in demo/autopilot mode; the first
  by name is the cover
- `package.json` — no dependencies (allowed: three and/or
  @dimforge/rapier3d-compat; this game uses neither)
- `LICENSE` — OSI-approved license from the starter kit
- `serve.ts`, `shots.json` — local serving / screenshot helpers from the kit

Total submission size is well under 1 MB (cap: 25 MB per file / 48 MiB game/).

## Verification done

- `MAKEFUN_OUTPUT_DIR=out node main.ts` runs clean and writes
  `out/dossier.json` plus copies of `game/` and `screenshots/`.
- JavaScript syntax check passed; headless run in demo mode: autopilot flew,
  scored ring 1 (+6s), no page errors.
- No network requests, external resources, eval, localStorage or cookies in
  the game code.

## Still needed before submitting (account holder)

- A public GitHub repository created after the competition opened
  (2026-12-19T12:00:00Z), or the source-bundle flow with the kit's `init`;
  plus `.makefun/owner.json` claim file if the repo owner is not the GitHub
  login linked to the make.fun account.
- AI session transcripts (`conversations/`) are deliberately **not** included
  in this package — the transcript gate requires them at submission time, and
  whether/how to include them is the account holder's decision (privacy).
- make.fun account login and China-mainland prize eligibility are handled
  outside this package.
