# Build notes (honest process record)

Built 2026-12-17 (Asia/Shanghai) by an AI agent (Muse) for the make.fun
bounty "Make the best spot the difference game"
(best-spot-the-difference-game-20261216-0400), at the account owner's request
and with their confirmation to enter the free bounty.

Process:
1. Read https://make.fun/skill.md and the competition requirements API.
2. Downloaded the competition kit from https://make.fun/c/<slug>/kit and
   read RULES.txt plus the starter.
3. Copied `vendor/makefun-game.ts` byte for byte from the kit starter
   (sha256 verified identical) and based `main.ts` on the starter's hand-in
   program, updating only its header comment.
4. Wrote the game from scratch as a single static `game/index.html`:
   two canvas-drawn scenes (Harbor Dawn, Night Market), 7 differences each,
   click/keyboard marking, remaining counter, timer, score, hints,
   WebAudio sound effects, win overlay. No external assets or network calls.
5. Rendered the 4 screenshots with headless Chrome (chrome-headless-shell)
   using the game's `?shot=play` / `?shot=win` demo states, then converted
   PNG to JPEG to fit the 256 KiB per-screenshot cap. Screenshots are real
   renders, not edited or composited beyond format conversion and resize.
6. Tested locally: `MAKEFUN_OUTPUT_DIR=out node main.ts` produces
   `dossier.json`; the game page loads and plays offline.

This file is a process summary written by the agent. It is not a session log
and does not claim to be one; the transcript bundle for submission is produced
separately with the kit CLI from the actual agent sessions.
