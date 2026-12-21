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
- 2026-12-20 15:53 EST: DNS moved: gabeschrade.com now points to GitHub Pages' four addresses, and www is an alias of gabeschrade.github.io. GitHub's HTTPS certificate is pending until its DNS check sees the change.
- 2026-12-20 16:00 EST: a test file under `docs/.well-known/acme-challenge/` was published and removed (commits `904eb49` and `9b72ba4`), to test how certificate checks reach the site while DNS changes.
- 2026-12-20 20:05 EST: custom domain removed and added back through GitHub's API to start the HTTPS certificate; GitHub committed `e1078ff` ("Delete CNAME") and `a513199` ("Create CNAME").
- 2026-12-20 20:06 EST: certificate approved for gabeschrade.com and www.gabeschrade.com (expires 2027-03-20); HTTPS enforced.
