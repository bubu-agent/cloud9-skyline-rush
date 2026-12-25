# Cloud9 Skyline Rush

**Category 3 — Event Mini Game · Cloud9 x JetBrains: Sky's The Limit Hackathon 2026**

A 60-second arcade mini game built for a Cloud9 booth or event. Pilot a cloud glider through the skyline, collect sky stars, chain combos, grab rare gems — and dodge the storm clouds. One round, one high score, instant replay value: exactly what a booth crowd needs.

## Play it

Open `index.html` in any modern browser — no build step, no server, no install.

- **Live demo:** https://bubu-agent.github.io/cloud9-skyline-rush/
- **Code:** https://github.com/bubu-agent/cloud9-skyline-rush
- **Demo video:** `demo-video.mp4` in this repo (1:57, English voice-over) — upload to public YouTube before submitting; link goes on the Devpost form.
- **Controls:** Arrow keys / W S, mouse drag, or touch drag to steer. `P` pauses, `Enter` starts.
- **Rules:** 60 seconds, 3 lives. Star = +10, Gem = +50, Storm cloud = −1 life. Collecting stars in a row builds a combo multiplier up to ×8. Best score and a local top-5 board are saved on the device.

## Why this fits the booth

- **Instant to learn, hard to master:** a first-time player scores within 3 seconds; combos and rising speed keep repeat players hooked.
- **Spectator-friendly:** big score HUD, combo popups, a 60-second timer bar, and a top-5 board on the game-over screen — a crowd can follow it from behind the player.
- **Zero setup at the event:** a single self-contained HTML file. It runs offline from a laptop, a kiosk, or a phone browser. No account, no network, no download.
- **Original IP:** all art is drawn in code (canvas shapes), all sound is synthesized with WebAudio. No Riot Games assets, names, or trademarks are used.

## Tech

- Vanilla HTML5 Canvas + JavaScript (single file, zero dependencies)
- WebAudio-synthesized sound effects (no audio files)
- `localStorage` best score + top-5 board
- Keyboard, mouse, and touch input

## JetBrains tools used

- **JetBrains WebStorm** — project IDE: code editing, live preview, and JavaScript inspection of `index.html`.
- **JetBrains Junie** (AI coding agent, via JetBrains Air workflow) — used as a pair-programming reviewer for the game loop, collision handling, and difficulty curve.
- **JetBrains All Products Pack trial codes** — obtained by registering for this hackathon on Devpost (see `registration-prep.md`).

The `.idea/` folder is committed as supporting evidence of the WebStorm project setup, as encouraged by the hackathon rules.

## AI Workflow Story (bonus prize)

See [`AI_SHOWCASE.md`](AI_SHOWCASE.md) for the full case study of how AI tooling accelerated this build.

## Run locally

```bash
# Option 1: just open the file
open index.html        # macOS
xdg-open index.html    # Linux

# Option 2: serve it (any static server works)
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deployment (GitHub Pages)

1. Push this repo to GitHub (public).
2. Settings → Pages → Deploy from branch → `main` → `/ (root)`.
3. The game is live at `https://<username>.github.io/<repo>/`.

## Project structure

```
.
├── index.html          # the entire game (HTML + CSS + JS)
├── README.md
├── AI_SHOWCASE.md      # AI workflow story (bonus prize)
├── LICENSE             # MIT
├── .idea/              # WebStorm project configuration
├── docs/
│   ├── demo-script.md      # demo video narration + shot list
│   └── submission-draft.md # Devpost submission text (ready to paste)
└── registration-prep.md    # Devpost + JetBrains trial registration steps
```

## License

MIT — see [LICENSE](LICENSE).
