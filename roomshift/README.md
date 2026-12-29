# Room Shift — shop page

One-page product hub for the **Room Shift** YouTube Shorts channel, published with GitHub Pages:

https://ninestudio9.github.io/roomshift/

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole page. Each episode is one `<section class="episode">`; each product is one `<li class="card">`. |
| `assets/` | Episode hero images (`ep07-hero.webp` + `.jpg` fallback). |
| `favicon.svg`, `robots.txt`, `sitemap.xml` | Small static extras. |

## Adding a new episode (EP08, EP09, …)

1. Save the new episode's hero image to `assets/` as `ep08-hero.webp` and `ep08-hero.jpg` (9:16, ~750 px wide is plenty).
2. In `index.html`, copy the whole block between `<!-- EPISODE BLOCK -->` and `<!-- END EPISODE BLOCK (ep07) -->`.
3. Paste the copy **above** the previous episode, change `id="ep07"` → `id="ep08"`, the eyebrow, the title, the `picture`/`img` paths, and the `<li class="card">` items.
4. Affiliate links use the Associates tag `roomshift083-20`:

   ```
   https://www.amazon.com/dp/{ASIN}?tag=roomshift083-20
   ```

   Every Shop button keeps `target="_blank" rel="nofollow sponsored noopener"`.
5. Keep the disclosure line ("As an Amazon Associate, I earn from qualifying purchases.") in the header and footer.

## Notes

- All files are plain HTML/CSS; no build step.
- `.nojekyll` keeps GitHub Pages from running Jekyll.
