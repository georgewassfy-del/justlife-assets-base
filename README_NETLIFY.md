# Deploy the Justlife DS site to Netlify (with a working AI Generator)

This folder is ready to deploy. It serves the documentation site **and** runs the
AI Generator through a Netlify Function that keeps your Anthropic API key on the server.

```
netlify-deploy/
├─ netlify.toml                  # config: publish dir + /api/* -> function
├─ public/                       # the website (this is what gets served)
│  ├─ index.html                 # the full site (self-contained)
│  └─ assets/components/         # <- put your exported Figma PNGs here
└─ netlify/functions/
   └─ generate.js                # AI Generator proxy (uses ANTHROPIC_API_KEY)
```

## Step 0 — add the component images
Export the 88 components from the Figma **"▶︎ Website Export"** page (PNG) and drop the
files into **`public/assets/components/`**. They're named by slug (e.g. `service-card.png`),
which is exactly what the site looks for, so they show automatically once deployed.

## Step 1 — deploy

### Option A · Git (easiest, recommended)
1. Put this folder in a GitHub/GitLab repo (drag it into a new repo, or `git init && push`).
2. On Netlify: **Add new site → Import an existing project** → pick the repo.
3. Netlify reads `netlify.toml` automatically. Leave build command empty, publish dir `public`. Click **Deploy**.

### Option B · Netlify CLI (fastest, no Git)
```bash
npm install -g netlify-cli
netlify login
cd netlify-deploy
netlify deploy --prod
# when asked: publish directory = public  (functions are auto-detected from netlify.toml)
```

## Step 2 — set your API key (required for the Generator)
The key is **never** in the code. Set it as an environment variable on Netlify:

- **Dashboard:** Site → **Site configuration → Environment variables → Add a variable**
  - Key: `ANTHROPIC_API_KEY`   Value: `sk-ant-...`
  - Then **Deploys → Trigger deploy → Deploy site** (so the function picks it up).
- **or CLI:** `netlify env:set ANTHROPIC_API_KEY sk-ant-...`  then `netlify deploy --prod`

Get a key at https://console.anthropic.com → API Keys.

## Done
Open your Netlify URL:
- **Overview / Foundations / Components** → work immediately, with your real Figma images.
- **AI Generator** → type a prompt, Generate. The request goes to `/api/generate`
  (the Netlify Function), which calls Anthropic with your server-side key.

## Notes
- Without the env var, everything works except the Generator (it returns a clear "key not set" message).
- To update later: replace files in `public/` (or push to Git) and redeploy.
- The function runs on Netlify's Node runtime (global `fetch` is available — no dependencies).
