# linocoria.com — notes for Claude Code

Personal website of Lino Coria (Teaching Professor, Northeastern University, Vancouver).
Static site built with **Hugo** and deployed to **GitHub Pages** by `.github/workflows/hugo.yml` on every push to `main`.

The site is the personal one: academic (teaching), fun (comics), and personal (blog).
A separate, minimal official page lives at lcoria.sites.northeastern.edu, which is not in this repo.
The educational games (games.linocoria.com) live in a **separate repository**. Link to them; don't add game code here.

## Commands

- `hugo server -D` → local preview at http://localhost:1313 (includes drafts)
- `hugo --gc --minify --panicOnWarning` → production build; must finish with no errors or warnings before committing
- `hugo new blog/YYYY-MM-DD-slug.md` → new blog post (starts as a draft)
- `hugo new comics/NNN-slug/index.md` → new comic, then add `strip.png` (or .svg/.jpg/.webp) in the same folder

## Structure

- `hugo.toml`: site config, menu, social links, giscus comments settings
- `content/`: all writing, in Markdown
  - `about.md`, `teaching/` (one file per course), `blog/`, `comics/` (one folder per strip), `projects/`, `videos/`
- `data/projects.yaml`, `data/videos.yaml`: cards on the Projects and Videos pages (no HTML needed)
- `layouts/`: the custom theme (no external theme, no submodules)
- `assets/css/main.css`: the only stylesheet; uses CSS variables and supports light and dark mode
- `static/`: files copied as-is (`images/headshot.jpg`, `syllabi/*.pdf`, `favicon.svg`)

## Conventions

- Keep it dependency-free: no npm, no CSS/JS frameworks, no build tools besides Hugo. The only third-party script is giscus, and only when enabled.
- Accessibility matters: semantic HTML, visible focus styles, good contrast in both themes, and `alt` text on every image. Every comic **must** have a descriptive `alt` in its front matter.
- Posts dated in the future are not published by Hugo; use `draft: true` for unfinished posts.
- Filenames: lowercase, hyphen-separated, blog posts prefixed with the date (`2027-01-10-my-post.md`).
- Tone of the writing: professional but friendly. Don't invent facts about Lino (courses, dates, titles); leave a `TODO` instead.
- Keep templates compatible with the Hugo version pinned in the workflow, and update that pin when upgrading locally.
