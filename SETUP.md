# Setup & Deployment Guide

This guide walks you through running the Three.js spinning cube project locally and deploying it — including how to embed it on **Squarespace without a premium subscription**.

---

## Part 1: Local Testing

Since this project has no build step, you can open the HTML file directly or serve it over HTTP.

### Option 1: Open Directly (Simplest)

1. Navigate to the project folder:
   ```
   cd path/to/threejs-spinning-cube
   ```
2. Open `index.html`:
   - **Windows:** double-click `index.html`, or run `start index.html`
   - **macOS:** run `open index.html`
   - **Linux:** run `xdg-open index.html`

> **Note:** Opening directly (`file://` protocol) works because Three.js is loaded via CDN. However, some browsers restrict ES modules on `file://`. If you see module errors, use Option 2 instead.

### Option 2: Local HTTP Server (Recommended)

Serving over `http://` avoids browser module restrictions and better simulates production.

**Python:**
```
python -m http.server 8000
```
Then open: `http://localhost:8000`

**Node.js:**
```
npx http-server -p 8000
```
Then open: `http://localhost:8000`

**PHP:**
```
php -S localhost:8000
```
Then open: `http://localhost:8000`

---

## Part 2: Squarespace Import (No Premium Required)

Squarespace's built-in Code Block and Custom CSS/JS features often require a Business or Commerce plan. However, there are **two free-tier-friendly methods** to embed this 3D cube:

### Method A: External Hosting + Squarespace Code Block (Recommended)

This works on **all Squarespace plans**, including Personal.

#### Step 1: Host the Files Externally (Free)

Upload your `threejs-spinning-cube/` folder to a free static hosting service:

| Service | Cost | Notes |
|---------|------|-------|
| **GitHub Pages** | Free | Push to a repo, enable Pages in Settings |
| **Netlify** | Free | Drag-and-drop folder or connect GitHub |
| **Vercel** | Free | Import repo and deploy |
| **Surge.sh** | Free | `npx surge .` from the project folder |

Once deployed, you'll get a URL like `https://your-site.netlify.app` or `https://your-username.github.io/threejs-spinning-cube/`.

#### Step 2: Embed in Squarespace

1. In Squarespace, edit the page where you want the cube
2. Add a **Code Block** (`+` → Code)
3. Paste this embed code (replace the URL with your hosted version):

```html
<iframe 
  src="https://your-hosted-site.com/index.html" 
  width="100%" 
  height="600" 
  style="border: none; border-radius: 8px; overflow: hidden;"
  loading="lazy"
></iframe>
```

4. Adjust the `height` as needed (600px is a good starting point)
5. Save and publish

**Pros:** Works on all Squarespace plans, full Three.js functionality, mobile-responsive
**Cons:** Requires an external host (free options listed above)

---

### Method B: Squarespace Code Block (Self-Contained, May Require Premium)

If you prefer to keep everything inside Squarespace without external hosting, you can paste the full HTML/CSS/JS into a Squarespace Code Block. However, this approach **may require a Business or Commerce plan** depending on your Squarespace subscription, as lower-tier plans restrict custom JavaScript in Code Blocks.

If you have access to Code Blocks on your plan:

1. Copy the entire contents of `index.html`
2. Paste into a Squarespace Code Block
3. Save and publish

**Pros:** No external hosting needed
**Cons:** May not work on Personal plan; harder to maintain; code is embedded in page

---

## Part 3: Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| Blank / black screen | WebGL not supported | Update graphics drivers or try a different browser |
| "Failed to import module" | `file://` protocol blocking ES modules | Use a local HTTP server (Option 2 above) |
| Drag not rotating cube | JS error | Open browser DevTools (F12) and check Console tab |
| Cube too small/large | Container sizing | Check `#canvas-container` CSS in `css/style.css` |
| Text labels not visible | Texture loading | Ensure canvas textures are generated before material creation |
| Squarespace iframe not showing | Mixed content / CSP | Ensure your external host uses HTTPS |

---

## Part 4: Deployment

This is a static site. Deploy to any static hosting provider:

- **GitHub Pages:** push repo to GitHub, enable Pages in settings
- **Netlify:** drag-and-drop folder or connect repo
- **Vercel:** import repo and deploy
- **Surge.sh:** `npx surge .` from the project folder
- **Firebase Hosting:** `firebase deploy`

No build step or environment variables required — upload the files as-is.

---

## Project Files

| File | Purpose |
|------|---------|
| `index.html` | Main entry point; Three.js ES module app + importmap |
| `css/style.css` | Layout, control panel, responsive styling |
| `js/` | Reserved for future custom JS modules |
| `assets/` | Reserved for images, textures, 3D models |
| `README.md` | Project overview and feature list |
| `SETUP.md` | This file |