# Frantz AI Coach — V2 Deployment Guide

A branded AI coach for TPO 30 students, deployed on Vercel with the Anthropic API key safely held server-side.

## What's in this package

```
frantz-coach-v2/
├── index.html          ← The coach UI (Paper & Highlighter branded)
├── api/
│   └── chat.js         ← Vercel serverless proxy (holds your API key)
├── vercel.json         ← Vercel config
├── package.json        ← Node version metadata
└── README.md           ← This file
```

## V2 Features

- **Lesson-specific modes** — General Q&A, Week 1 (Foundations), Week 2 (Teach), Week 3 (Prove), Week 4 (Offer), Reel Script Lab, Hook Generator, Content Audit. Each mode loads tailored coaching context.
- **Hook Generator** — One-click modal that takes topic + audience and produces 5 hooks using the Clarity Mirror Method.
- **Reel Script Builder** — One-click modal with topic, audience, optional metaphor, and CTA. Outputs full viral Reel format with timing markers.
- **Chat history** — Saved per student in their browser (localStorage). Up to 20 past chats. Click "History" to revisit any of them.
- **DM Frantz escalation** — When the AI detects a question outside its scope or a stuck student, it surfaces an escalation banner with direct links to your Instagram DM and the TPO Accelerator application page.
- **Copy button on every response** — Hover any AI response to copy the whole thing for use in scripts/captions.
- **Mobile responsive** — Built for phones first since most students are on mobile.

## Deploy in 6 steps (about 15 minutes)

### Step 1 — Get an Anthropic API key
1. Go to https://console.anthropic.com
2. Sign up or log in
3. Go to Settings → API Keys → Create Key
4. Copy the key (starts with `sk-ant-...`). You'll paste it in step 5.

### Step 2 — Push this folder to GitHub
1. Create a new repo on GitHub (e.g. `frantz-ai-coach`).
2. From your terminal in this folder:
   ```
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/frantz-ai-coach.git
   git push -u origin main
   ```

### Step 3 — Deploy to Vercel
1. Go to https://vercel.com and sign up/log in (free tier works).
2. Click "Add New Project" → import your GitHub repo.
3. Leave all settings as default. Click Deploy.
4. Wait about 60 seconds. You'll get a URL like `frantz-ai-coach.vercel.app`.

### Step 4 — Add your API key as an environment variable
1. In the Vercel dashboard, open your project.
2. Go to Settings → Environment Variables.
3. Add a new variable:
   - **Name**: `ANTHROPIC_API_KEY`
   - **Value**: paste your `sk-ant-...` key from Step 1
   - **Environments**: check all three (Production, Preview, Development)
4. Click Save.

### Step 5 — Redeploy so the env variable takes effect
1. Go to the Deployments tab.
2. Click the three-dot menu on the latest deployment → Redeploy.

### Step 6 — Test it
1. Open your Vercel URL.
2. Type a question. You should get a response in Frantz voice within a few seconds.
3. Try switching modes, generating a hook, opening history.

## Custom domain (optional but recommended)

Hook it up to a subdomain like `coach.insightsm.com`:
1. In Vercel → Settings → Domains, add `coach.insightsm.com`.
2. In your domain registrar (where insightsm.com lives), add a CNAME record pointing `coach` to the value Vercel gives you.
3. Wait 5-30 minutes for DNS to propagate. Done.

## Embedding in Kajabi / Teachable / WordPress

Use an iframe in a custom code block:
```html
<iframe
  src="https://coach.insightsm.com"
  style="width: 100%; height: 800px; border: none;"
  title="Frantz AI Coach"
></iframe>
```

## Cost estimate

The coach uses Claude Sonnet 4. Rough per-student usage at heavy use (50 messages/day):
- Input + output tokens per conversation: ~3-5K
- Cost per heavy student per day: about $0.05-$0.15
- 50 students using it daily: roughly $75-$225/month

You can lower cost by switching the model in `api/chat.js` from `claude-sonnet-4-20250514` to `claude-haiku-4-5-20251001` (Haiku is faster and cheaper, slightly less smart on nuanced coaching).

## Restricting access (when you're ready)

Right now the coach is publicly accessible. To gate it behind TPO 30 enrollment:

**Option A — Quick pin code**: Add a simple password gate in `index.html` that students get when they enroll. 30 minutes of work.

**Option B — Real auth**: Integrate with your course platform's API or use Vercel's password protection (Pro plan, $20/mo).

**Option C — Per-student rate limiting**: Add usage limits in `api/chat.js` using a service like Upstash Redis. Stops abuse if the URL leaks.

Tell me when you want to add this and I'll build it.

## Updating the coach's brain

To change how Frantz coaches, edit the `BASE_SYSTEM` constant in `index.html` (around line 360). Save → push to GitHub → Vercel auto-deploys in 30 seconds.

To add new modes, edit the `MODE_PROMPTS` and `STARTERS` objects right below it.

## Troubleshooting

**"Server not configured" error** — Your env variable didn't save or you forgot to redeploy. Check Step 4 and Step 5.

**Slow first response** — Vercel cold starts the function. Subsequent responses are fast.

**Students hit conversation limit** — The proxy caps conversations at 40 messages to prevent runaway token usage. They can click "New" to start fresh.

**Chat history not saving** — Browser is in private/incognito mode, or storage is disabled. Tell students to use a normal browser window.
