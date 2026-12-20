# Decision log

Decisions about this site, oldest first, with a line for each push and deploy.

## 2026-12-20: Replace the WordPress site with one plain page

- **Context:** the old WordPress site was slow to load. The owner wanted a site Claude can edit.
- **Options considered:** keep WordPress and update its theme; use a static site generator; write one plain HTML page.
- **Choice:** one plain page in `docs/`, published by GitHub Pages at gabeschrade.com.
- **Why:** it is the fastest and simplest option, with nothing to update or patch. An edit is a text change and a push.
- **Verify:** the wording matches the old page, except two button labels. Seven links changed: six logo and button links now point to the right company sites, and the video button is labeled "Watch Video".

Published:
- 2026-12-20 15:35 EST: first push; GitHub Pages turned on (branch `main`, folder `/docs`).
- 2026-12-20 15:49 EST: custom domain gabeschrade.com added (`docs/CNAME`).
