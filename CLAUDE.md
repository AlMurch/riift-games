# RIIFT Games — CLAUDE.md

Single-file HTML5 canvas games promoting RIIFT efoils. No build step; each `.html` is fully self-contained (embedded base64 RIIFT logo, inline CSS/JS). See README.md for the game list and live artifact URLs.

## Conventions

- Keep each game a single self-contained file — no external requests (artifact CSP blocks them).
- Brand: RIIFT wordmark, cyan `#22d3ee` accent, uppercase letter-spaced labels, tabular figures in HUDs.
- Fixed-step simulation (60 Hz substeps in `frame()`): required because throttled tabs run rAF at ~2–5 fps.
- Keep the debug hooks (`__dbg`, `__step`, `__setP`, `__pause`, `__keys`) — they enable deterministic headless testing via browser eval.

## Testing a change (riift-surf.html)

1. Serve the folder (`python3 -m http.server 8741`) and open the game.
2. Drive it deterministically from the console / preview eval:
   `__step(1)` after dispatching synthetic KeyboardEvents (`Space`, `ArrowLeft/Right`, `KeyR`).
3. `__pause = true` to freeze a frame for screenshots; `__pause = false` to resume.
4. A full loop to verify after physics changes: R-reset → hold Space 1s (motor up) → ArrowRight ~1.5s (arc 180°) → wait for the set → ride (waveScore accrues) → sustained seaward heading (kick out banks with CLEAN EXIT) → motor back through whitewater (no wipeout while motoring).

## Tuning cheat-sheet (riift-surf.html)

- `CONFIG.wavePeriodSec / rideSec / motorBackSec / turnRate` — session pacing + handling.
- `LOCATIONS[...]`: `peelSpd` (pocket speed), `peelTaper` (rideable wall length), `hand` ('right' = point on screen-right, peels left), palette arrays.
- `WAVE_PUSH`, `MOTOR_ACC`, `MAX_SPD_WAVE` — speed feel.
- Face servo: `targetDy = clamp(70 + hy*150, -80, 130)` in `updatePlayer` — the on-wave feel lives here.
- Camera: `POINT_FRAC`, and the zoom fit fraction (`0.4 * W`) in `frameCamera`.

## Publishing

Redeploying the existing artifact URLs only works from the artifact owner's Claude session (Alistair). Anyone else publishing mints a new artifact URL — coordinate before "shipping" so the team shares one canonical link, or host on riift.com for a Claude-independent URL.
