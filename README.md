# -portfolio---public---source-.---remote-origin---push
```markdown
# portfolio (lisafernandez-ctrl/portfolio)

This is a single-file static portfolio site. Replace placeholders in index.html:
- canonical URL (link rel="canonical")
- og:image and og:url
- mailto address in the CTA
- resume link
- social links in JSON-LD sameAs

Quick steps to publish on GitHub Pages (recommended: branch `main`, folder `/`):

1. Create the repo on GitHub (manual or CLI)
   - Option A (GUI): Go to https://github.com/new, name the repo `portfolio`, set Public, DO NOT initialize with README (you already have files).
   - Option B (CLI): run:
     ```
     git init
     git add .
     git commit -m "Initial commit"
     git branch -M main
     gh repo create lisafernandez-ctrl/portfolio --public --source=. --remote=origin --push
     ```
     If you don't have the GitHub CLI, follow the GUI flow above and then run:
     ```
     git remote add origin git@github.com:lisafernandez-ctrl/portfolio.git
     git push -u origin main
     ```

2. Verify the files are in the `main` branch on GitHub.

3. Enable GitHub Pages
   - Go to the repository on GitHub → Settings → Pages (left sidebar).
   - Under "Build and deployment" choose "Branch: main" and "Folder: / (root)". Click Save.
   - After a moment, the site will be published at:
     `https://lisafernandez-ctrl.github.io/portfolio/`
   - If you want to use a custom domain, add it in the Pages settings and follow the DNS instructions. Optionally add a `CNAME` file with the domain in the repo root.

4. Optional: Add sitemap.xml and robots.txt, optimize OG image (1200x630), and add resume.pdf to repo root.

Notes:
- GitHub Pages will provide HTTPS automatically for `github.io` URLs.
- Changes pushed to `main` will auto-publish.
- If you prefer previews, use Vercel or Netlify (they also integrate with GitHub).
```
