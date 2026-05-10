# Discover Query Builder

AI-powered Boolean search query builder for Launchmetrics Discover.
Built for the CS team — internal use only.

## What it does
- Builds Boolean queries for Person, Campaign, Event, and Topic tags
- Auto-generates social media variants (no-space, CamelCase, hashtag)
- AI-powered noise refinement
- Query history (saved in browser)
- Operator reference guide

## Deploy to Netlify (5 minutes)

### Step 1 — Get the files onto GitHub
1. Go to github.com → New repository → name it `discover-query-builder` → Create
2. Upload all files (drag and drop the whole folder into the GitHub UI), keeping the folder structure:
   ```
   index.html
   netlify.toml
   netlify/functions/claude.js
   ```
3. Commit changes

### Step 2 — Connect to Netlify
1. Go to app.netlify.com → Add new site → Import an existing project
2. Choose GitHub → select your `discover-query-builder` repo
3. Build settings are auto-detected from `netlify.toml` — leave as-is
4. Click **Deploy site**

### Step 3 — Add your Anthropic API key
1. In Netlify: Site configuration → Environment variables → Add a variable
2. Key: `ANTHROPIC_API_KEY`
3. Value: your Anthropic API key (get one at console.anthropic.com)
4. Save → Trigger redeploy (Deploys → Trigger deploy → Deploy site)

### Step 4 — Share the URL
Netlify gives you a URL like `https://your-site-name.netlify.app` — share that with the team.
You can also set a custom subdomain under Site settings → Domain management.

## Cost
Anthropic API usage is billed per token. A typical query generation costs roughly $0.002–0.005.
Monitor usage at console.anthropic.com.
