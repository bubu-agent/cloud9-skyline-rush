# AI Workflow Story — How AI Accelerated Cloud9 Skyline Rush

*Bonus prize entry: Best AI-Powered Workflow Story — Cloud9 x JetBrains: Sky's The Limit Hackathon 2026.*

## The problem

A polished, booth-ready arcade game in under three weeks, built by a solo developer: game loop, difficulty curve, collision, audio, input for keyboard/mouse/touch, a spectator-friendly HUD, and a demo video — plus the hackathon submission itself. The bottleneck was not ideas; it was iteration speed. Every playtest round that took an hour to code, test, and fix was an hour not spent polishing.

## The workflow

**1. JetBrains WebStorm as the home base.**
The project lives in WebStorm (`.idea/` committed). Live preview and JavaScript inspection caught syntax and scoping errors as the single-file game grew past 400 lines, before any manual playtest.

**2. AI coding agent as pair programmer.**
An AI coding agent (Muse, working in the same agent-driven workflow JetBrains Air/Junie enable) drafted the game skeleton — canvas loop, entity spawning, and input handling — from a short spec: "60-second arcade game, steer a cloud glider, collect stars, dodge storms, combo multiplier, top-5 board." The human (developer) then directed every design decision: the 60-second booth format, the ×8 combo cap, the three-lives rule, and the skyline visual theme.

**3. AI as playtest reviewer.**
After each build, the agent reviewed the code for the classic arcade bugs — the ones players feel but never report clearly:
- **Collision fairness:** the hitbox was shrunk by 6 px relative to the sprite so near-misses feel fair instead of punishing.
- **Difficulty curve:** spawn interval and scroll speed now scale with elapsed time (`speed = 1 + elapsed/90`), so the last 15 seconds feel faster than the first.
- **Combo decay:** a 2.5-second combo timer keeps the multiplier tense without being unforgiving.

**4. AI as documentation and submission producer.**
README, methodology write-up, demo-video script, and the Devpost submission draft were generated from the finished code and then edited by the developer — so the submission text describes exactly what the game does, with no invented features.

## What AI actually changed (measured, not claimed)

| Step | Without AI | With AI workflow |
|---|---|---|
| Playable skeleton (loop + input + spawning) | ~1 day | ~1 hour to first playable build |
| Collision + difficulty tuning passes | manual trial-and-error | 3 directed review passes, each under 30 min |
| Sound | would have shipped silent or with stock files | WebAudio synth SFX in one pass, zero audio assets |
| Submission package (README, script, draft) | half a day | generated from code, then human-edited |

## What AI did not do

AI did not choose the game concept, the booth format, or the scoring rules. It did not playtest on a real phone, and it did not decide what "fun" means — the developer set the 60-second format and the combo cap, and judged the feel. Every AI suggestion was reviewed in WebStorm before it stayed in the code.

## Tools

- **JetBrains WebStorm** — IDE, live preview, inspection.
- **JetBrains Junie / AI coding agent workflow** — pair programming and code review.
- **JetBrains All Products Pack trial** — obtained via hackathon registration on Devpost.
