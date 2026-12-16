# linocoria.com

Source for [linocoria.com](https://linocoria.com), built with [Hugo](https://gohugo.io) and hosted on GitHub Pages.

## 1. Run it on your computer

```bash
brew install hugo          # macOS; see gohugo.io/installation for others
cd linocoria.com
hugo server -D             # open http://localhost:1313
```

Edits show up in the browser as soon as you save.

## 2. Put it on GitHub

1. Create a new **public** repository on GitHub (e.g. `linocoria.com`). GitHub Pages on a free account requires a public repo.
2. Push this folder:
   ```bash
   git init -b main
   git add .
   git commit -m "Initial site"
   git remote add origin git@github.com:YOUR-USERNAME/linocoria.com.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
4. Open the **Actions** tab and wait for the green check. The site is now live at `https://YOUR-USERNAME.github.io/linocoria.com/`. Check it there before switching the domain.

## 3. Point linocoria.com to GitHub (at GoDaddy)

Do this only once you're happy with the preview.

1. **Verify the domain on GitHub first** (protects against takeover):
   your profile **Settings → Pages → Add a domain** → `linocoria.com`, then add the TXT record GitHub shows you at GoDaddy and click Verify.
2. In GoDaddy's **DNS** settings for linocoria.com:
   - Remove the existing `A` record(s) for `@` that point to GoDaddy's website builder, and any `CNAME` for `www`.
   - Add four `A` records, host `@`:
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - (Optional, for IPv6) add four `AAAA` records, host `@`:
     `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - Add a `CNAME` record: host `www` → `YOUR-USERNAME.github.io`
   - **Do not touch** `MX` or other email-related records, or the record for `games`.
3. In the repo: **Settings → Pages → Custom domain** → `linocoria.com` → Save.
4. When the DNS check passes, tick **Enforce HTTPS** (it can take up to an hour to become available).
5. Once everything works, you can unpublish the old GoDaddy Website Builder site. Keep the domain registration itself.

The `games.linocoria.com` subdomain gets the same treatment later from its own repository: a `CNAME` record `games` → `YOUR-USERNAME.github.io`, plus its own Custom domain setting.

## Everyday tasks

| I want to… | Do this |
|---|---|
| Write a blog post | `hugo new blog/2027-01-10-my-title.md`, write, remove `draft: true`, push |
| Post a comic | `hugo new comics/002-my-title/index.md`, add `strip.png` to that folder, fill in `alt`, push |
| Add a course | Copy `content/teaching/cs-5130.md`; put the syllabus PDF in `static/syllabi/` |
| Add a project link | Add an entry to `data/projects.yaml` |
| Add a video | Add an entry to `data/videos.yaml` |
| Add a press mention | Add an entry to `data/press.yaml` |
| Change my photo | Save it as `static/images/headshot.jpg` (square, at least 640×640) |
| Edit from a browser | Press `.` on the repo page on GitHub to open the web editor |

## Comments on blog posts (optional)

1. Enable **Discussions** in the repo settings and create a category called "Comments".
2. Install the [giscus app](https://github.com/apps/giscus) on the repo.
3. Go to [giscus.app](https://giscus.app), enter the repo, and copy the generated IDs into `[params.giscus]` in `hugo.toml`, then set `enabled = true`.
