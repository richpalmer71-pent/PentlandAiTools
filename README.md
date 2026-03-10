# Pentland AI Tools — v2.3

A collection of AI created or inspired tools for everyday, time consuming or thoroughly tedious tasks.

---

## File Structure

```
pentland-ai-tools/
├── index.html          ← Main single-page site
├── api/
│   └── prompt.js       ← Serverless function (powers Prompt Architect & Copy Translator)
├── vercel.json         ← Routing config for Vercel
├── package.json
└── README.md
```

---

## Deploying to Vercel via GitHub

### 1. Push to GitHub
Create a new repository on GitHub, then push these files:

```bash
git init
git add .
git commit -m "Pentland AI Tools v2.3"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

### 2. Import into Vercel
- Go to [vercel.com](https://vercel.com) → **Add New Project**
- Select your GitHub repository
- Framework Preset: **Other**
- No build command needed — click **Deploy**

### 3. Add your Anthropic API Key
The Prompt Architect and Copy Translator tools both require your Anthropic API key.

In your Vercel project:
- Go to **Settings → Environment Variables**
- Add: `ANTHROPIC_API_KEY` → your key from [console.anthropic.com](https://console.anthropic.com)
- **Redeploy** the project for the variable to take effect

---

## Adding New Tools

1. Add a new tool card in the `<!-- TOOLS GRID -->` section of `index.html`
2. Add a corresponding `<!-- TOOL PANEL -->` section below the grid
3. If the tool needs an API call, it can reuse the existing `/api/prompt.js` endpoint

---

## Tools

| Tool | Type | Status |
|------|------|--------|
| Prompt Architect | Inline | Live |
| Image Cropper | Inline | Live |
| Project Hub | External link | Live |
| Copy Translator | Inline | Live |
