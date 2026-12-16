# Active Shift Software site

Plain HTML site on GitHub Pages. The live address comes from `CNAME`: `https://activeshiftsoftware.com` (no www).

## Keep sitemap.xml up to date

Whenever a public `.html` page is added, renamed, moved, or deleted, update `sitemap.xml` in the same change:

- Add one `<url>` per public page, using the full address with no www, e.g. `https://activeshiftsoftware.com/about.html`. `index.html` is listed as `https://activeshiftsoftware.com/`. A folder's `index.html` is listed as the folder with a trailing slash.
- Set `<lastmod>` to the page's last git commit date (`git log -1 --format=%cI -- <file>`). For a page that hasn't been committed yet, use today's date and update it after the commit.
- Leave out `<priority>` and `<changefreq>`.
- Don't list 404 pages, drafts, test pages, thank-you or confirmation pages, or anything private or unlinked.
- Check that every listed URL points to a real file.

`robots.txt` points to the sitemap. Keep its `Sitemap:` line on the same address with no www.
