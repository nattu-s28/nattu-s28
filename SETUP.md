# 🚀 Setup Guide — Neural Obsidian GitHub Profile

This guide walks you through deploying your complete GitHub profile repository (`nattu-s28/nattu-s28`) with custom SVG assets, dynamic telemetry widgets, and dark/light mode support.

## 📁 Repository Structure (what you will upload)

```
nattu-s28/                              ← your special profile repo (same name as username)
├── README.md                           ← main GitHub profile README
├── SETUP.md                            ← this setup guide
└── assets/
    ├── hero.svg                        ← animated hero banner (dark mode)
    ├── hero-light.svg                  ← animated hero banner (light mode)
    ├── section-tech.svg                ← tech stack header (dark)
    ├── section-tech-light.svg          ← tech stack header (light)
    ├── section-telemetry.svg           ← telemetry header (dark)
    ├── section-telemetry-light.svg     ← telemetry header (light)
    ├── divider.svg                     ← neural signal divider (dark)
    ├── divider-light.svg               ← neural signal divider (light)
    ├── footer.svg                      ← footer CTA + motto (dark)
    └── footer-light.svg                ← footer CTA + motto (light)
```

> **Important:** The repository must be named exactly `nattu-s28` (matching your GitHub username) for GitHub to recognize it as your special profile repo.

---

## Step 1 — Create the Special Profile Repository

1. Log in to GitHub at [github.com](https://github.com).
2. Click the **+** icon (top-right) → **New repository**.
3. **Repository name:** `nattu-s28` (must match your username exactly).
4. **Description:** `AI Engineer | B.Tech AI & Data Science | Neural Obsidian Profile`
5. **Visibility:** Public (required for profile README to show).
6. **Do NOT** initialize with a README, .gitignore, or license (we are uploading our own files).
7. Click **Create repository**.

---

## Step 2 — Upload All Files

You can upload via the GitHub web interface or via Git CLI.

### Option A: GitHub Web Upload (Recommended for first-time setup)

1. On your new repo's main page, click **uploading an existing file**.
2. Drag and drop the entire `assets/` folder plus `README.md` and `SETUP.md`.
3. Commit directly to the `main` branch with a message like:  
   `feat: initial Neural Obsidian profile with SVG assets and telemetry widgets`
4. Wait for the upload to finish.

### Option B: Git CLI

```bash
# Clone your empty special repo
git clone https://github.com/nattu-s28/nattu-s28.git
cd nattu-s28

# Copy your local files into the cloned folder
# (README.md, SETUP.md, and the full assets/ folder)

git add .
git commit -m "feat: initial Neural Obsidian profile with SVG assets and telemetry widgets"
git push origin main
```

---

## Step 3 — Verify Profile Rendering

1. Go to your GitHub profile page: `https://github.com/nattu-s28`
2. You should see:
   - Animated hero banner with pulsing neural nodes and cycling typing lines
   - Contact badges (LinkedIn, Portfolio, LeetCode, Instagram, Email)
   - About section with motto
   - Categorized monochrome tech stack badges
   - 2×3 telemetry grid (GitHub Stats, Top Languages, Streak, Contribution Graph, LeetCode, Profile Views)
   - Footer CTA with your closing motto
3. Toggle GitHub between **Dark** and **Light** mode (via your profile settings or system theme) to confirm the `<picture>` SVGs switch correctly.

---

## Step 4 — Dark / Light Mode Notes

- Dark mode SVGs use `#050505` canvas accents, `#FFFFFF` signals, `#D4D4D8` body text.
- Light mode SVGs use `#FAFAFA` canvas, `#09090B` ink, `#27272A` muted text.
- Switching is handled by `<picture>` with `prefers-color-scheme`, which respects your GitHub theme / OS theme.

---

## Step 5 — Widget Reference (No GitHub Actions Required)

All telemetry is served live by external image APIs. Zero workflows, zero secrets, zero tokens.

| Widget | Service | Auto-updates? |
|--------|---------|---------------|
| GitHub Stats Card | `github-readme-stats.vercel.app` | Yes (live from GitHub API) |
| Top Languages | `github-readme-stats.vercel.app` | Yes |
| GitHub Streak | `streak-stats.demolab.com` | Yes |
| Contribution Graph | `ghchart.rshah.org` | Yes |
| LeetCode Card | `leetcard.jacoblin.cool` | Yes |
| Profile Views | `komarev.com` | Yes |

> Because these are external image URLs embedded in `` tags, they refresh every time your profile loads. No `.github/workflows/` directory is needed or included by design.

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| SVGs don't show | Confirm files are inside `assets/` at repo root, and paths in `README.md` match exactly (`./assets/filename.svg`). |
| Dark mode not switching | Ensure you're using GitHub's dark theme or your OS dark theme; `<picture>` relies on `prefers-color-scheme`. |
| Badge logos missing | Some Shields.io logos use standard slugs (e.g., `numpy`, `pandas`, `pytorch`). If a logo fails, the badge still renders as text-only. |
| Typing animation frozen | SMIL animations are preserved by GitHub's SVG sanitizer. If they don't move, try hard-refreshing your profile page (`Ctrl + F5`). |

---

## ✅ You're Live

Your Neural Obsidian profile is now deployed. Visitors to `github.com/nattu-s28` will see the animated monochrome AI Engineer profile with live telemetry and dark/light support.
