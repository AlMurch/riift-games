# RIIFT Games

Browser games promoting RIIFT efoils. Each game is a **single self-contained HTML file** — no build step, no dependencies, the RIIFT logo is embedded as base64. Open in any browser, or serve locally.

| Game | File | Live artifact |
|---|---|---|
| RIIFT SURF — Wategos point-break foiling (45° drone view) | `riift-surf.html` | https://claude.ai/code/artifact/b1c92426-355b-4ea6-98fb-43e93448e529 |
| RIIFT FLOW — night foil pumping (side view) | `riift-flow.html` | https://claude.ai/code/artifact/e282a15b-0a57-4d5f-bdb6-5e017e405967 |

## Run locally

```bash
python3 -m http.server 8741
# open http://localhost:8741/riift-surf.html
```

Or just double-click the file — it works from `file://` too.

## RIIFT SURF — how it's put together

Controls: ◀ ▶ steer (tank-style), SPACE motor/pump, R restart. Touch buttons appear on mobile.

Everything tuneable lives at the top of the `<script>`:

- **`CONFIG`** — `wavePeriodSec` (swell interval), `rideSec` (peel time before closeout), `motorBackSec` (lead time before a wave breaks), `turnRate`.
- **`LOCATIONS`** — per-spot scenery + wave character (colors, `peelTaper`, `peelSpd`, `hand`). Today: `wategos`. Add a new spot by adding an entry and setting `CONFIG.location`.
- **Physics**: the ride is a *position servo on the wave face* — `dy` is your station (0 = crest, +130 = trough), heading trims it; wave push scales with `faceSteep`. The rider can't slip behind the wave; kick out over the back or get mowed by the closeout. Motor punches through whitewater.
- **Camera**: point pinned at `POINT_FRAC`, pans down the line with the rider, and `zoomK` zooms out automatically so the rider can never leave the frame.

Debug hooks (open the console):

```js
__dbg()          // player + wave state snapshot
__step(seconds)  // deterministically fast-forward the sim
__setP({x, y})   // teleport the player
__pause = true   // freeze the sim (screenshots)
```

## Publishing

Any Claude Code session can redeploy: edit the file, then use the Artifact tool with the same file path (the owner of the artifact URL redeploys; a new owner mints a new URL). For a public URL outside Claude, drop the file on any static host (Netlify Drop, or riift.com).
