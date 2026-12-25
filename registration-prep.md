# Registration Prep — Cloud9 x JetBrains Hackathon (for parent/browser agent)

**Status: NOT registered yet. Everything below is prep so the parent can run the browser steps. No passwords or API keys are in this file.**

## 1. Devpost registration
- URL: https://cloud9.devpost.com/ → click **"Join Hackathon"** (top right).
- Account: sign up / log in with a **free Devpost account**.
  - Preferred: create it with febri's email **raditmaju29@gmail.com** (the account used across his lanes) and the display name **Dhamskie** / team name **bubu-agent** if asked.
  - If Devpost offers GitHub sign-in: use GitHub account **bubu-agent** (already authenticated on this machine via `gh` CLI).
- After joining: the confirmation page/email states each eligible registrant receives **1 All Products Pack Code + 1 AI Ultimate Code** (while supplies last), sent by email **within 5 business days of registering**.
- **Action for parent:** complete the Join flow, confirm the registration email arrives, and record the trial codes when they land (store codes in the secure vault, never in chat/files).

## 2. JetBrains trial activation
- Codes arrive by email to the registered address (raditmaju29@gmail.com).
- Redeem at https://www.jetbrains.com/shop/buy (redeem/promo code flow) or via the JetBrains Account page — follow the instructions in the email itself.
- Notes from the rules (§4): to unlock two months of AI Ultimate, the user needs a JetBrains IDE license, an All Products Pack license, or access via trial/EAP. Student licenses are not valid.
- **Tool actually used for this build:** JetBrains WebStorm (project files in `.idea/`). Download WebStorm free trial at https://www.jetbrains.com/webstorm/download/ if the trial codes have not arrived yet — the trial is free and needs no payment.
- **Action for parent/febri:** open `~/workspace/hackathon-cloud9/` in WebStorm once the trial is active (verifies the "built with a JetBrains IDE" requirement in a real IDE session) and confirm the game runs from the IDE preview.

## 3. GitHub repo (builder step — do here, not in browser)
- Account: **bubu-agent** (`gh` CLI already logged in, token scopes: repo, workflow).
- Repo name: `cloud9-skyline-rush`, public, MIT license.
- After push: enable GitHub Pages (Settings → Pages → main branch, root) for the live demo link.

## 4. YouTube demo video upload (owner step — needs febri)
- Video file: to be produced from `docs/demo-script.md` (screen recording + English TTS narration, <3 min).
- Upload to febri's YouTube channel (Dhamskie — the channel used for his other uploads, Unlisted or Public as the rules require **public**).
- The video MUST be public on YouTube per the rules; link goes on the Devpost submission form.

## 5. Devpost submission (ONLY on febri's explicit per-item order)
- URL: https://cloud9.devpost.com/ → "Enter a Submission".
- Paste text from `docs/submission-draft.md`; links: repo URL, Pages demo URL, YouTube video URL, AI_SHOWCASE.md URL (bonus).
- Category: **Category 3 (Event Mini Game)**.
- Deadline: **13 Jan 2027 02:00 WIB** (12 Jan 2027 11:00 PT). Winners announced ~8 Feb 2027.

## Key facts (verified from the official pages 25 Dec 2026)
- Prizes: Best per category $6,000 + Runner-up $2,000; bonus AI Workflow Story $1,000. Judged, winner-take-all per category.
- Eligibility §3: Indonesia is NOT excluded (excluded: Brazil, Quebec, Russia, Crimea, Cuba, Iran, North Korea, OFAC-sanctioned countries). Febri is 24, above the age of majority in Indonesia.
- Submission needs: public repo + open-source license, working demo link, text description (features + JetBrains tools used), methodology write-up, demo video <3 min on public YouTube, category choice.
- No purchase necessary; $0 spent on this track so far.
