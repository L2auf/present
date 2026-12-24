# The Chelsea Chronicles — Christmas Special 2026

A fan-made, magical-school-inspired Christmas gift website for Chelsea. Sprint 1 is designed to be a complete, presentable release before any game development begins.

## What's included

- A responsive, animated Christmas landing page with an original CSS castle illustration.
- An openable acceptance-letter experience with the requested line: **“You're a wizard, Chelsea.”**
- A sequence of **19 balloons**, with one balloon visible at a time. Each click advances to the next balloon; the 19th completes the experience.
- Four house cards and their heads of house.
- Twenty original short holiday greetings attributed to familiar story characters. These are fan-made messages, not quotations from the books or films.
- A 20-track music selector that starts on **“O Children”** and supports next, previous and shuffle.
- A floating **BryceAI** chat widget. It becomes a live AI assistant after an API key is configured on the server.
- Responsive mobile layout and reduced-motion support.

## Tech stack

- React 19 + Vite + JavaScript + CSS
- Node.js + Express for the Render option and local API development
- Vercel serverless function at `api/chat.js`
- OpenAI Responses API for BryceAI

No database is required for Sprint 1. Chat messages exist in the current browser session only.

## Run locally

Use Node.js 20 or newer.

```bash
npm install
cp .env.example .env
```

Open `.env` and add your API key to `OPENAI_API_KEY`. You can leave it blank while developing the rest of the site; BryceAI will explain that it is not configured yet. Set `OPENAI_MODEL` to a model enabled for your API project.

Run frontend + local API together:

```bash
npm run dev:full
```

Open the local Vite URL printed in the terminal (normally `http://localhost:5173`). The frontend proxies `/api` calls to the Express server on port 3001.

To build the production frontend:

```bash
npm run build
```

To test the production Express server locally after building:

```bash
npm start
```

Then open `http://localhost:3001`.

## Deploy to Vercel (recommended)

1. Push this project to a GitHub repository.
2. Sign in to [Vercel](https://vercel.com/) and import the repository.
3. Keep the detected Vite build settings. Build command: `npm run build`; output directory: `dist`.
4. In Vercel Project Settings → Environment Variables, add:
   - `OPENAI_API_KEY` — your secret API key
   - `OPENAI_MODEL` — the model enabled for your API project (the starter default is `gpt-6.3-astra`)
5. Redeploy after adding the environment variables.

Vercel deploys `api/chat.js` as a serverless function. **Never use a `VITE_` prefix for the API key**, because Vite-prefixed variables can be exposed to browser code.

## Deploy to Render

This repository also includes an Express server so the frontend and chat endpoint can run as one Render Web Service.

1. Push the project to GitHub.
2. In [Render](https://render.com/), create a new **Web Service** and connect the repository.
3. Build command: `npm install && npm run build`.
4. Start command: `npm start`.
5. Add `OPENAI_API_KEY` and `OPENAI_MODEL` as Render environment variables.

The Express server serves `dist/` and handles `POST /api/chat`. Render provides the `PORT` environment variable automatically.

## Music files

The player defaults to **O Children — Nick Cave & The Bad Seeds**. The project intentionally does not include commercial recordings or unauthorized MP3 files.

To make a track playable, add an audio file you have the right to use at:

```text
public/audio/o-children.mp3
```

The rest of the playlist follows the IDs in `src/data.js`. For example, `hedwigs-theme.mp3`, `christmas-at-hogwarts.mp3`, and `obliviate.mp3`. Use only audio files you are licensed or otherwise legally permitted to publish/stream. Keep filenames matched to the track IDs. If a file is missing, the player will show a helpful message rather than pretending it is playing.

## GitHub branch strategy

Keep `main` deployable at all times. Create one branch per sprint, merge it only when its acceptance checklist is met, and tag the resulting presentable version.

```bash
git init
git add .
git commit -m "feat: launch Chelsea Christmas gift sprint 1"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/chelsea-chronicles.git
git push -u origin main

# Next sprint
git switch -c sprint/02-magical-interactions
# Work, test and commit in small increments.
# When complete, open a Pull Request into main.
# After merging:
git tag -a v0.1.0 -m "Sprint 1: presentable Christmas gift"
git push origin v0.1.0
```

Suggested later branches:

- `sprint/02-magical-interactions`
- `sprint/03-2d-quidditch`
- `sprint/04-3d-quidditch`
- `sprint/05-magical-duels`
- `sprint/06-polish-and-qa`
- `sprint/07-multiplayer-prototype`

Use short-lived feature branches inside a sprint when useful, for example `feature/snitch-scoring`. Do not keep separate long-lived branches named `version-2`, `version-3`, etc.; use Git tags for finished releases and sprint branches for active work.

## Sprint 1 acceptance checklist

- [ ] `npm install` completes.
- [ ] `npm run dev:full` starts frontend and API.
- [ ] Hero, letter, houses and greetings render on desktop and mobile.
- [ ] Letter opens and closes.
- [ ] Exactly one balloon is shown at a time; the 19th click completes the sequence.
- [ ] Twenty greetings can be revealed.
- [ ] Music defaults to O Children and track selection / shuffle works.
- [ ] Add permitted MP3 files and confirm playback on desktop and mobile.
- [ ] BryceAI returns an answer with a valid server-side API key and shows a clear message without one.
- [ ] Production build succeeds.
- [ ] Deploy and test the public URL on a phone and desktop.

## Important notes

- This is an unofficial fan-made tribute, not affiliated with or endorsed by Warner Bros., the Wizarding World, J.K. Rowling, or any film studio.
- Character names and house references are used for a personal fan-gift context. The greetings are newly written and are not lifted dialogue.
- No film stills, logos, character portraits, soundtrack recordings, or book text are bundled. Add only assets you have rights to use.
- BryceAI uses the OpenAI API, which is billed separately from a ChatGPT subscription. Add usage limits/budget controls in your API account before sharing the site widely. The endpoint validates method and message length, but a public launch should add persistent rate limiting and abuse protection before broader distribution.
- This is a Sprint 1 release candidate, not a claim that full QA has already been completed. See `docs/SPRINTS.md` for the delivery plan.
