# Pentland AI Tools — v2.3

A collection of AI created or inspired tools for everyday, time consuming or thoroughly tedious tasks.

---

## File Structure

```
pentland-ai-tools/
├── index.html       ← Full single-page site (all tools)
├── vercel.json      ← Vercel config
├── package.json
└── README.md
```

---

## Before deploying — add your API key

Open `index.html` and find this line near the bottom in the `<script>` block:

```js
const ANTHROPIC_KEY = 'YOUR_API_KEY_HERE';
```

Replace `YOUR_API_KEY_HERE` with your key from [console.anthropic.com](https://console.anthropic.com).

> **Tip:** Set a monthly spend limit on your key in the Anthropic console — the key will be visible in the page source.

---

## Deploy to Vercel via GitHub

```bash
git add .
git commit -m "Pentland AI Tools v2.3"
git push
```

Then in Vercel:
- **Framework Preset:** Other
- **Build Command:** *(leave blank)*
- **Output Directory:** *(leave blank)*
- Click **Deploy**

No environment variables needed — the API key lives directly in the HTML.

---

## Tools

| Tool | Status |
|------|--------|
| Prompt Architect | Live |
| Image Cropper | Live |
| Project Hub | Live (external) |
| Copy Translator | Live |
