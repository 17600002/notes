# Quartz Site — User Guide

> A static site generated from an Obsidian vault of markdown notes, with backlinks,
> graph view, search, and LaTeX math.

---

## 1. Project Layout

```
quartz/                         ← project root (cd here for all commands)
├── quartz.config.yaml          ← site config (title, theme, plugins, layout)
├── content/                    ← 📝 YOUR MARKDOWN NOTES (edit these)
│   ├── index.md                ← blog homepage / post listing
│   └── any-folder/
│       ├── index.md            ← a post's main page
│       └── sub-page.md         ← linked sub-page
├── quartz/                     ← framework source code (usually leave alone)
│   └── static/
│       └── embeds/             ← 🧩 HTML WIDGETS go here (see §3)
├── public/                     ← build output (auto-generated, don't edit)
├── .github/workflows/
│   └── deploy.yml              ← GitHub Pages auto-deploy (already set up)
└── .quartz-cache/              ← build cache (delete if things seem stale)
```

---

## 2. Common Tasks

### Preview the site locally

```bash
cd quartz
npx quartz build --serve
```

Open **http://localhost:8080/** in your browser. Press `Ctrl+C` to stop.

### Force a clean rebuild (if changes don't show up)

```bash
cd quartz
rm -rf public .quartz-cache/
npx quartz build --serve
```

This wipes all cached/generated files and rebuilds from scratch.

### Edit site configuration

File: `quartz/quartz.config.yaml`

```yaml
configuration:
  pageTitle: NF4 Learning Notes      # site name (browser tab, top-left)
  baseUrl: yourname.github.io/repo    # your live URL (no https://, no trailing /)
  enableSPA: true                     # single-page-app navigation
  theme:
    colors:
      darkMode:
        light: "#161618"              # page background
        dark: "#ebebec"               # text color
        secondary: "#7b97aa"          # accent (links, headings)
```

### Turn components on/off

In `quartz.config.yaml`, each component has an `enabled:` field:

| Component | Controls |
|-----------|----------|
| `graph` | Graph View (right sidebar) |
| `backlinks` | Backlinks panel (right sidebar) |
| `explorer` | File tree (left sidebar) |
| `search` | Search box (top toolbar) |
| `breadcrumbs` | "Home ❯ Post ❯ Subpage" nav |

Set any to `enabled: false` to remove them.

---

## 3. Editing Content

### Editing a page

All markdown lives under `content/`. Just open any `.md` file and edit.

**Markdown features that work:**
- **Wiki-links:** `[[Floating Point Representation]]` — auto-resolves to the page
- **Section links:** `[[Page#Heading]]` — links to a heading on another page
- **Math:** `$E = mc^2$` (inline) or `$$ \sum_{i=1}^n i $$` (display)
- **Tables:** standard markdown pipes `| col1 | col2 |`
- **Code blocks:** fenced with ````` ``` ````

### Adding a new post

1. Create a folder under `content/` (e.g., `content/my-new-topic/`)
2. Write your post as `content/my-new-topic/index.md`
3. Add sub-pages as `.md` files in the same folder
4. Link to them with `[[Subpage Name]]`
5. Add the post to the homepage by editing `content/index.md`

### Editing the homepage

File: `content/index.md`

```markdown
---
title: Home
---

# Site Title

Description...

## Posts

### [Post Name](path/to/index.md)

Post description.

- **Sub-pages:**
  - [[path/to/Subpage Name]]
```

---

## 4. HTML Widget Embeds

Some notes contain interactive HTML widgets (canvas drawings, sliders, bit-tools).
These are self-contained `.html` files displayed inside iframes.

### Adding or editing a widget

1. Put the `.html` file in `quartz/quartz/static/embeds/`
   — **Slug the filename:** lowercase, no extension (e.g. `My Widget.html` → `my_widget`)
2. In the markdown page, insert an iframe:

   ```html
   <iframe src="/static/embeds/my_widget" width="100%" height="400" style="border:none;"></iframe>
   ```

3. Rebuild: `rm -rf public .quartz-cache/ && npx quartz build --serve`

### Debugging widget changes

If your edit isn't showing:

```bash
# Find ALL copies of the file
find quartz -name 'my_widget' -not -path '*/node_modules/*' -not -path '*/.git/*'

# The one inside quartz/quartz/static/embeds/ is the real source.
# Edit THAT one, then force-clean and rebuild:
rm -rf quartz/public quartz/.quartz-cache/
npx quartz build --serve
```

Also **hard-refresh your browser** (`Ctrl+Shift+R`) — browser cache often holds the
old version.

---

## 5. Deploying to GitHub Pages

The deploy workflow at `.github/workflows/deploy.yml` is already set up.
It auto-deploys whenever you push to `main`.

### One-time setup on GitHub

1. Create a **new repository** on GitHub (don't add README/.gitignore)
2. In repo **Settings → Pages → Source**, select **GitHub Actions**
3. No other Pages config needed — the workflow handles it

### First time pushing from your machine

```bash
cd quartz
git init
git add .
git commit -m "Initial Quartz site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

Then go to **Settings → Pages** and verify the GitHub Actions deploy runs.
Your site will be at `https://YOUR_USERNAME.github.io/YOUR_REPO/`.

### For subsequent updates

```bash
cd quartz
git add .
git commit -m "Update content"
git push
```

### Update the baseUrl

After deploying, set `baseUrl` in `quartz.config.yaml`:

```yaml
baseUrl: "YOUR_USERNAME.github.io/YOUR_REPO"
```

(No `https://`, no trailing slash.)

---

## 6. Troubleshooting Checklist

| Symptom | Fix |
|---------|-----|
| Content edit not showing | Did you rebuild? `npx quartz build --serve` |
| Looks the same after rebuild | `rm -rf public .quartz-cache/` then rebuild again |
| Browser shows old version | `Ctrl+Shift+R` (hard refresh) or open in incognito |
| Widget edit not showing | You edited the wrong copy — see §4 Debugging |
| Widget shows nothing | File might be empty or path doesn't match slug |
| New page 404s | Did you link to it? Check wiki-link spelling |
| Math isn't rendering | Quartz uses KaTeX — `$...$` and `$$...$$` should work |
| Deploy not running on GitHub | Check Actions tab; verify `branches: [main]` matches your branch |