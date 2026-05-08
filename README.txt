HACKERAI CHAT — DEPLOYMENT GUIDE
=================================

Two versions included:
1. standalone.html  →  Single file, no server needed (API key visible in JS)
2. server.js + public/index.html  →  Node.js backend (API key hidden, more secure)

---

OPTION A: RENDER.COM (RECOMMENDED — Permanent, Secure)
------------------------------------------------------
1. Go to https://render.com
2. Sign up with GitHub or Google (free)
3. Click "New +" → "Web Service"
4. Choose "Deploy from Git Repo" or create a new GitHub repo and upload these files:
      server.js
      package.json  
      public/index.html
      .env
5. In Render dashboard, set:
      Runtime: Node
      Build Command: npm install
      Start Command: node server.js
      Environment Variables:
          API_KEY = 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
          API_URL = https://openrouter.ai/api/v1/chat/completions
          MODEL   = deepseek/deepseek-chat
6. Click "Deploy"
7. You get a permanent URL like: https://hackerai-xxx.onrender.com

---

OPTION B: NETLIFY DROP (Fastest — 2 minutes)
----------------------------------------------
1. Open https://app.netlify.com/drop
2. Drag and drop the STANDALONE.HTML file
3. Rename it to "index.html" first, or create a ZIP of a folder containing it as index.html
4. Netlify gives you a URL instantly: https://xxx.netlify.app
5. This URL stays active as long as you keep the site

---

OPTION C: GITHUB PAGES (Free forever)
-------------------------------------
1. Go to https://github.com/new
2. Name repo: ai-chat
3. Upload standalone.html and rename it to index.html
4. Go to Settings → Pages → Source: Deploy from Branch → main → Save
5. Your URL: https://YOURUSERNAME.github.io/ai-chat

---

OPTION D: CLOUDFLARE PAGES
--------------------------
1. Go to https://pages.cloudflare.com
2. Sign in / create account
3. Create project → Upload assets
4. Upload the standalone.html (rename to index.html)
5. Get free permanent URL

---

IMPORTANT NOTES:
- The Node.js version (server.js) keeps your API key SECRET.
- The standalone.html version puts your API key in the HTML (anyone can see it in browser dev tools).
- For personal use only, standalone.html is fine. For sharing, use the Node.js version.
- OpenRouter free credits are generous. Monitor usage at: https://openrouter.ai/activity
- To change models later: open the HTML → change the dropdown in Settings.

---

Models available (all via OpenRouter):
- deepseek/deepseek-chat       → Best, uncensored, cheapest
- google/gemini-2.5-flash-preview → Free tier available
- google/gemini-2.0-flash-exp  → Free tier available  
- openrouter/quasar-alpha      → Free tier available
- meta-llama/llama-3.3-70b-instruct → Mid-tier

---

If you have any trouble, the assistant can walk you through any step.
