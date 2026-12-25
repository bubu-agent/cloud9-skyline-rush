# Devpost Submission Draft — Cloud9 Skyline Rush (READY TO PASTE, DO NOT SUBMIT WITHOUT FEBRI'S ORDER)

## Title
Cloud9 Skyline Rush

## Category
Category 3 (Event Mini Game)

## Tagline
A 60-second arcade dash for the Cloud9 booth: pilot a cloud glider, chain star combos, dodge the storms.

## Description
Cloud9 Skyline Rush is a 60-second arcade mini game built for a Cloud9 booth or event. Players pilot a cloud glider through a scrolling skyline, collecting sky stars, chaining combos up to ×8, and grabbing rare gems — while dodging storm clouds that cost one of three lives. A timer bar, live score, combo popups, and a top-5 leaderboard on the game-over screen make it instantly readable for both the player and the crowd watching behind them.

The game is a single self-contained HTML file: no build step, no server, no install, no account. It runs offline from a laptop, kiosk, or phone browser, with keyboard, mouse, and touch controls. All art is drawn in code and all sound is synthesized with WebAudio — no third-party assets, no Riot Games content.

Built with JetBrains WebStorm, with Junie as a pair-programming reviewer for the game loop, collision fairness, and the difficulty curve. See AI_SHOWCASE.md in the repo for the full AI workflow story (bonus prize entry).

## JetBrains tools used
- JetBrains WebStorm — IDE, live preview, JavaScript inspection.
- JetBrains Junie — AI coding agent: pair programming and review of the game loop, collision handling, and difficulty curve.
- JetBrains All Products Pack trial codes — obtained via hackathon registration on Devpost.

## Methodology write-up
Booth games fail in two ways: they take too long to learn, or they are over in a way nobody can see. Skyline Rush is designed against both. A first-time player scores within 3 seconds (steer into a star). The 60-second round matches a queue's attention span, and the top-5 board turns every round into a challenge for the next person in line. Difficulty scales with elapsed time — spawn rate and scroll speed rise — so the final 15 seconds feel meaningfully harder. Collision hitboxes are deliberately 6 px smaller than the sprites so near-misses feel fair. The whole game is one dependency-free file so event staff can run it anywhere without setup.

## Links (confirmed)
- Code repository: https://github.com/bubu-agent/cloud9-skyline-rush
- Working demo: https://bubu-agent.github.io/cloud9-skyline-rush/ (verified live, HTTP 200)
- Demo video (YouTube, public, <3 min): file ready in repo as `demo-video.mp4` (1:57, English TTS narration, real gameplay, final score 3190) — **upload to febri's public YouTube (Dhamskie channel) is an owner step; paste the link here after upload**
- Bonus prize — AI Workflow Story: https://github.com/bubu-agent/cloud9-skyline-rush/blob/main/AI_SHOWCASE.md

## Pre-submit checklist
- [ ] Repo public on GitHub, MIT LICENSE at root, .idea/ committed
- [ ] GitHub Pages live demo loads from a fresh view
- [ ] Demo video on YouTube (public, <3 min, English narration) — link pasted
- [ ] Description + methodology pasted from this draft
- [ ] Category 3 selected
- [ ] Febri's explicit per-item order to submit received
