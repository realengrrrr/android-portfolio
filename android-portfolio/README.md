# Akshay Kumar Srivastav — Android Developer Portfolio

A single-page portfolio site built with plain HTML, CSS, and JavaScript — no frameworks, no build step. Showcases Android development projects, skills, and training.

## 🚀 Live Demo

Once deployed on GitHub Pages, your link will look like:
`https://<your-github-username>.github.io/android-portfolio/`

## 📁 Project Structure

```
android-portfolio/
├── index.html      # All page content and structure
├── style.css       # All styling (design tokens at the top of the file)
├── script.js       # Navbar scroll effect, mobile menu, scroll animations
└── README.md       # This file
```

## 🛠️ Running Locally

No installation or build tools needed.

**Option A — Just open it**
Double-click `index.html`. It opens directly in your browser.

**Option B — With VS Code Live Server (recommended while editing)**
1. Open this folder in VS Code (`File → Open Folder`).
2. Install the **"Live Server"** extension (by Ritwick Dey) from the Extensions panel (`Ctrl+Shift+X` → search "Live Server" → Install).
3. Right-click `index.html` in the file explorer → **"Open with Live Server"**.
4. It opens at `http://127.0.0.1:5500` and auto-refreshes every time you save a file.

## ✏️ Common Edits

| What you want to change | Where to look |
|---|---|
| Name, email, phone, links | `index.html` — search for the text directly |
| Colors (accent purple, background, etc.) | `style.css` — the `:root { }` block at the very top |
| Add a new project | `index.html` — copy one `<article class="project-card">` block and edit its content |
| Add a new skill card | `index.html` — copy one `<div class="skill-card">` block |
| Fonts | `style.css` → `--font-display` / `--font-mono` variables, and the Google Fonts `<link>` in `index.html`'s `<head>` |

## 🌐 Deploying to GitHub Pages

See the steps below, or in the repository's **Settings → Pages** tab after pushing this code.

1. Push this project to a GitHub repository (public).
2. Go to the repo's **Settings → Pages**.
3. Under **Source**, select the `main` branch and `/ (root)` folder → **Save**.
4. Wait 1–2 minutes, refresh the Pages settings tab — your live URL will appear there.

## 📄 License

Personal portfolio — free to adapt for your own use.
