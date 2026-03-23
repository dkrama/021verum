# 021Verum — Website

Enterprise tokenization infrastructure site built with React + Vite + Framer Motion.

---

## Local Development

### Prerequisites
- Node.js 18+ (download at nodejs.org)
- VS Code (recommended)
- Git

### First-time setup

```bash
# 1. Install dependencies
npm install

# 2. Start dev server
npm run dev

# 3. Open in browser
# → http://localhost:5173
```

Changes you save in VS Code will hot-reload instantly in the browser.

---

## Project Structure

```
021verum/
├── public/
│   └── images/
│       ├── 021Verum_WhiteOnBlack_Logo.png   ← Drop logo here
│       ├── rama-headshot.png                ← Headshot (optional, baked into code)
│       ├── og-image.png                     ← Social share image (1200×630)
│       └── favicon.png                      ← Browser tab icon
├── src/
│   ├── App.jsx                              ← Entire site (single file)
│   └── main.jsx                             ← React entry point
├── index.html                               ← HTML shell + meta tags
├── vite.config.js
└── package.json
```

---

## Adding / Updating Images

Place any image files in `public/images/`. They're referenced in code as `/images/filename.png`.

**Logo:** Save your logo as `public/images/021Verum_WhiteOnBlack_Logo.png`  
**Favicon:** Save a square PNG as `public/images/favicon.png`  
**OG Image:** Create a 1200×630px image as `public/images/og-image.png`

---

## Deploying to Vercel

### One-time setup

1. Push this project to a GitHub repo
2. Go to vercel.com → New Project → Import from GitHub
3. Select the repo — Vercel auto-detects Vite, no config needed
4. Click Deploy

### After that — every future update is:

```bash
# In VS Code terminal
git add .
git commit -m "your message"
git push
```

Vercel auto-deploys within ~60 seconds. Done.

---

## Connecting your domain (021verum.io)

In Vercel dashboard:
1. Go to your project → Settings → Domains
2. Add `021verum.io` and `www.021verum.io`
3. Vercel gives you DNS records to add at your registrar
4. SSL is automatic

---

## Wiring up the Contact Form

Currently the form shows a success state client-side only. To make it send real emails:

### Option A — Formspree (easiest, free tier available)
1. Go to formspree.io → create account → new form
2. Get your form endpoint: `https://formspree.io/f/XXXXXXXX`
3. In `App.jsx`, find the `ContactPage` component
4. Replace the `MagButton onClick` handler with a fetch call:

```jsx
const handleSubmit = async () => {
  if (!form.email || !form.name) return;
  const res = await fetch("https://formspree.io/f/YOUR_ID", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(form),
  });
  if (res.ok) setSent(true);
};
```

### Option B — Resend (more control, great free tier)
See resend.com/docs for setup with a simple API route.

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| React 18 | UI framework |
| Vite 5 | Dev server + build tool |
| Framer Motion 11 | All animations |
| Google Fonts | Manrope + DM Serif Display |

No other dependencies. No Tailwind. No component library. Pure inline styles for full control.
