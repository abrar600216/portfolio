# Abrar A — AI Engineer Portfolio

A premium, interactive **3D personal portfolio** for an AI Engineer — dark futuristic theme, teal/cyan/gold gradient accents, glassmorphism cards, a live WebGL neural-network globe, scroll-driven reveals, a project manager, resume preview and a working contact form.

The whole site is a **single self-contained `index.html`** (HTML + CSS + JavaScript in one file), plus the bundled Three.js library and your resume PDF. No build step, no framework, no dependencies to install.

---

## 1. What's in the project

```
abrar-ai-engineer-portfolio/
├── index.html                      ← the entire website (HTML + CSS + JS + embedded resume)
├── server.js                       ← zero-dependency local web server
├── package.json                    ← project metadata + npm scripts (no dependencies)
├── README.md                       ← this file
├── .gitignore
├── assets/
│   └── Abrar_Resume_ATS_Format.pdf ← your resume (also embedded inside index.html)
├── vendor/
│   └── three.min.js                ← Three.js r160 (3D engine, bundled for offline use)
└── .vscode/
    ├── extensions.json             ← recommends the Live Server extension
    └── settings.json               ← Live Server port + formatting settings
```

### Where each part of the site lives inside `index.html`

| What | Where |
|---|---|
| Colours, fonts, glass, all styling | `<style>` block in `<head>` (CSS custom properties at the top: `--bg`, `--teal`, `--gold`, …) |
| Section markup (Hero → Contact) | `<body>`, one `<section>` per part |
| Site content: stats, skills, internships, highlights | `const SITE_DATA = { … }` in the first `<script>` |
| Inline SVG icon set | `const ICONS = { … }` |
| Navigation, scroll effects, tilt, magnetic buttons, reveals | `function initNav / initScrollFX / initTilt / initMagnetic / initReveals …` |
| 3D neural-network globe (Three.js) | `function initHeroScene()` in the second `<script>` |
| Projects (add / edit / delete, localStorage) | `ProjectStore` + `DEFAULT_PROJECTS` |
| Resume preview / open / download | `DEFAULT_RESUME`, `ResumeStore`, `getResumeUrl()` |
| Contact form (real email delivery) | `function initContact()` |

---

## 2. Run it — pick one way

### Option A — Just open the file (fastest)
Double-click **`index.html`** (or right-click → Open with → your browser). Everything works, including the 3D globe.

### Option B — VS Code Live Server (recommended for editing)
1. Open the folder in VS Code: **File → Open Folder…** → select `abrar-ai-engineer-portfolio`
2. Install the **Live Server** extension when VS Code suggests it (or Extensions → search “Live Server” → Install)
3. Right-click `index.html` → **Open with Live Server**
4. It opens at `http://127.0.0.1:5500` and reloads automatically when you save

### Option C — npm / Node (no dependencies to install)
Requires [Node.js](https://nodejs.org) 14 or newer.

```bash
cd abrar-ai-engineer-portfolio
npm start
```

Then open **http://localhost:5173**.

> `npm install` is **not** required — the project has zero dependencies. `npm start` simply runs `server.js`, a small static file server.

---

## 3. Tech notes (read this if you expected React)

This portfolio is built with **vanilla HTML, CSS and JavaScript + Three.js** — not React. It was designed that way so it runs by opening a single file, with no build tools, bundler or `node_modules`.

- **3D:** Three.js r160 (`vendor/three.min.js`). A particle/neural-network sphere with connecting lines, orbital rings, satellites and ambient particles, driven by mouse position and scroll. Automatically reduced on mobile, paused when off-screen, and replaced by an animated CSS orb if WebGL is unavailable.
- **Fonts:** Sora, Manrope and JetBrains Mono are loaded from Google Fonts, with system-font fallbacks. Offline, the site still renders with the fallback fonts.
- **Images/icons:** there are no image files — every icon is inline SVG, the favicon is an inline SVG data URI, and the resume is embedded as base64. That's why the site is a single file and loads instantly.
- **Data storage:** projects, an uploaded resume, your profile photo and the college logo are saved in the browser's `localStorage`, so they persist per browser/device.

If you later want a React/Next.js version, the content and styling can be ported component by component — the data model is already separated (`SITE_DATA`, `ProjectStore`, `DEFAULT_PROJECTS`).

---

## 4. Editing your content

All content lives in `SITE_DATA` near the top of the first `<script>` in `index.html`:

- `stats` — the four numbers in the About section
- `skills` — the 8 skill cards (category, title, icon, tags)
- `experience` — the four internships (org, role, dates, bullets)
- `highlights` — the six highlight cards

Text in the Hero, About, Resume and Contact sections is plain HTML further down the file — search for the heading text to find it.

### Add / edit projects (no code needed)
Open the site → **Projects** section → **Manage Projects**. Add name, category, description, problem, solution, technologies, features, links, screenshots and a video. Projects are saved in `localStorage`. The three current projects are seeded from `DEFAULT_PROJECTS` in the code — edit that array if you want to change the defaults.

### Replace the resume PDF
Two ways:
1. **In the browser:** Resume section → **Upload / Replace** → choose the PDF. Saved in that browser only.
2. **Permanently, for every visitor:** open `index.html`, find `const DEFAULT_RESUME = {`, and replace the long `dataUrl: 'data:application/pdf;base64,…'` value with your new PDF encoded as base64, and update `name` and `size`. A quick way to produce it:

```bash
# macOS / Linux
base64 -w 0 your-resume.pdf     # copy the output after "base64,"
```

Keep the PDF under ~3 MB so it fits comfortably in browser storage.

### Profile photo and college logo
Click the avatar in the hero, or the logo box in the Education card, and pick an image. Images are auto-compressed and stored in `localStorage`.

---

## 5. Contact form

The form posts to **FormSubmit** (`https://formsubmit.co/ajax/abrarrx65@gmail.com`), which emails each submission straight to your inbox — no backend needed.

**One-time activation:** the very first submission triggers a confirmation email from FormSubmit to that address. Click the activation link once; after that every message is delivered automatically. Until it's activated, the form falls back to opening the visitor's email app with the message pre-filled, so nothing is lost.

To point the form at a different address, change the email in `FORM_ENDPOINT` inside `initContact()`.

---

## 6. Publishing it online

The project is a static site, so it works on any static host:

- **GitHub Pages:** push the folder to a repository → Settings → Pages → Deploy from branch → root. Your site appears at `https://<username>.github.io/<repo>/`
- **Netlify / Vercel:** drag-and-drop the folder (no build command, publish directory = project root)
- **Any shared hosting:** upload the files to `public_html` / `www`

---

## 7. Troubleshooting

| Symptom | Fix |
|---|---|
| Globe doesn't appear | Your browser blocked WebGL, or `vendor/three.min.js` is missing. The site then shows an animated CSS fallback; restore the file or use the CDN fallback that is built into `index.html`. |
| Fonts look different | Google Fonts needs an internet connection on first load; the fallback fonts are used offline. |
| Resume upload says storage is full | The PDF is too large for `localStorage` (~5 MB per site). Use a PDF under ~3 MB. |
| Projects disappeared | They're stored per browser. Clearing site data removes them; add them again or update `DEFAULT_PROJECTS` in the code. |
| `npm start` says port in use | Run on another port: `PORT=8080 npm start` (macOS/Linux) or `set PORT=8080 && npm start` (Windows). |

---

## 8. License

The code is yours to use and modify. Fonts are served by Google Fonts (SIL Open Font License) and Three.js is MIT licensed.
#   p o r t f o l i o  
 