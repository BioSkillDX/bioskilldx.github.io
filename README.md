# website
Repository for the official BioSkillDX project website

## Regenerating detail pages

After editing `data/news-data.js` or `data/events-data.js`, regenerate the static detail pages and sitemap:

```bash
node tools/generate-detail-pages.mjs
```

Commit the updated files under `news/` and `events/` together with `sitemap.xml`.

`lastmod` in `sitemap.xml` is taken from the last git commit date of each page's source files; pages with uncommitted changes get today's date. Run the script in a full clone (it stops on a shallow clone). Re-run it whenever any page changes, not only after data edits.
