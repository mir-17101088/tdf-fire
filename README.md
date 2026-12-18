# Interim govt looked on as two dailies burned (on the page: ‘We’re on our way’)


Goes live at **https://campaign.thedailystar.net/the-daily-star-fire/** on 19 December 2026.

This folder is the finished website: plain static files, no server code; fonts, scripts and the route map's background tiles (img/tiles/, drawn from OpenStreetMap data, © OpenStreetMap contributors) are all self-hosted: the page calls no outside service. Every path inside it is relative, so it works at the root of a domain (a Vercel preview) and inside a `/the-daily-star-fire/` folder on the live server.

Don't edit these files by hand. They are written by `build.py` from the project folder (`dist/`).

---

## 1. Put it live

1. Copy **everything in this folder** (except `.git`) into a folder named `the-daily-star-fire` at the web root of `campaign.thedailystar.net`, so that `index.html` is served at https://campaign.thedailystar.net/the-daily-star-fire/.
   - `vercel.json` and this file aren't needed on the live server. They're harmless if copied.
2. **Keep the trailing slash.** `.../the-daily-star-fire` (no slash) must redirect to `.../the-daily-star-fire/`. nginx and Apache do this for real folders by default.
3. If the site sits behind Cloudflare, purge the cache for `/the-daily-star-fire/` after each upload.

Make sure these types are served (older servers may not know them): `.avif` as `image/avif`, `.webp` as `image/webp`, `.woff2` as `font/woff2`. Serve HTML, JS, CSS, SVG and XML with gzip or Brotli: the page is measured with compression on.

### Caching

The build gives the JavaScript bundle and the vendor files a content hash in the file name (`app.3fa9c1d2.js`), so they never change under the same name. The CSS is inlined in `index.html`, so there is no CSS file. Fonts, images and media keep their names and are cached for a week.

| Files | Header |
|---|---|
| hashed files in `js/` and `vendor/` | `public, max-age=31536000, immutable` |
| `fonts/ img/ media/` (names not hashed) | `public, max-age=604800` |
| `index.html` and everything else | `public, max-age=0, must-revalidate` (or `no-cache`) |

**nginx:**

```nginx
location /the-daily-star-fire/ {
    index index.html;
    add_header Cache-Control "public, max-age=0, must-revalidate";
}
location ~ ^/the-daily-star-fire/(fonts|img|media)/ {
    add_header Cache-Control "public, max-age=604800";
}
location ~ ^/the-daily-star-fire/(js|vendor)/.*[.-][0-9a-f]{8,}\.[a-z0-9]+$ {
    add_header Cache-Control "public, max-age=31536000, immutable";
}
```

**Apache** (a `.htaccess` inside `the-daily-star-fire/`, if `AllowOverride` permits it):

```apache
DirectoryIndex index.html
AddType image/avif .avif
AddType image/webp .webp
AddType font/woff2 .woff2
<IfModule mod_headers.c>
  Header set X-Content-Type-Options "nosniff"
  <FilesMatch "\.html$">
    Header set Cache-Control "public, max-age=0, must-revalidate"
  </FilesMatch>
  <FilesMatch "\.(woff2|avif|webp|jpg|png|svg|mp4)$">
    Header set Cache-Control "public, max-age=604800"
  </FilesMatch>
  <FilesMatch "[.-][0-9a-f]{8,}\.js$">
    Header set Cache-Control "public, max-age=31536000, immutable"
  </FilesMatch>
</IfModule>
```

---

## 2. Search engines, AI crawlers and share cards

Already in the page (nothing to add on the server):
- Every paragraph is in the HTML itself, readable with JavaScript off, so search engines and AI crawlers that don't run scripts read the whole story.
- Title, description, authors, keywords (`keywords`, `news_keywords`), robots directives (index, follow, full snippets, large image and video previews) and the canonical URL.
- Open Graph and X (Twitter) cards with `img/share.jpg` (1200 x 630).
- `NewsArticle` structured data: headline, description, keywords, authors, contributor (Mir Rownak), publisher (The Daily Star), language, publish date, free to read, and the share photo in 16:9, 4:3 and 1:1 crops (`img/share-16x9.jpg`, `share-4x3.jpg`, `share-1x1.jpg`).
- `sitemap.xml` (with Google News and image entries) and `robots.txt` (every crawler allowed, AI search and AI crawlers named).

**On the live server (needed: crawlers read `robots.txt` only at the root of a domain, never inside a folder):**
1. If `https://campaign.thedailystar.net/robots.txt` exists, add this line to it (don't replace the file); if it doesn't exist, create it from this folder's `robots.txt`:
   ```
   Sitemap: https://campaign.thedailystar.net/the-daily-star-fire/sitemap.xml
   ```
2. Make sure that root file doesn't `Disallow` `/the-daily-star-fire/`, and doesn't shut out the AI crawlers this folder's `robots.txt` names, if they should read the story: OAI-SearchBot, ChatGPT-User, Claude-SearchBot, Claude-User, PerplexityBot, Perplexity-User, DuckAssistBot, MistralAI-User (AI search and answers); GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot, Amazonbot, Meta-ExternalAgent (AI model crawlers, which The Daily Star's policy may decide against).
3. Behind Cloudflare: check Security > Bots and AI Crawl Control. Cloudflare can block AI crawlers and add AI-blocking lines to `robots.txt` on its own; allow the crawlers above there too, and don't let Bot Fight Mode challenge search engines.
4. The page must answer 200 to crawlers (not a login, challenge or "coming soon" page), and `.../the-daily-star-fire` must redirect to `.../the-daily-star-fire/`.

**After it's live:**
1. Google Search Console: submit the sitemap, then URL Inspection > Request indexing for the page.
2. Bing Webmaster Tools: submit the sitemap (or import the site from Search Console). Bing's index also feeds Copilot and DuckDuckGo.
3. Check the article data at https://search.google.com/test/rich-results.
4. Refresh the share card at https://developers.facebook.com/tools/debug/ ("Scrape Again"). Share cards only show the photo once the page is live at its address.
5. Link to the page from thedailystar.net (the home page or a related story): crawlers find new pages fastest through links.

A Vercel preview (`*.vercel.app`) sends `X-Robots-Tag: noindex`, so it never competes with the live page in search. The header is added only for hosts ending in `.vercel.app`; a custom domain on Vercel is indexable.

---

## Folder contents

| Path | What |
|---|---|
| `index.html` | The whole story, every paragraph in the HTML (readable with JavaScript off), with all of its CSS inlined |
| `js/` | Minified, hashed. Scroll steps, charts and the story's own scenes (the CSS is inside `index.html`) |
| `vendor/` | GSAP + ScrollTrigger in one file (loaded after the page has painted; skipped under reduced motion) |
| `fonts/` | Newsreader and IBM Plex (WOFF2, cut to the characters the page uses; OFL licences included) |
| `img/` | Photos (AVIF, WebP, JPEG at several sizes), share images, favicon; `img/tiles/` the route map's background (drawn from OpenStreetMap data, © OpenStreetMap contributors) |
| `media/` | The two muted CCTV clips in the building section (H.264, no audio) |
| `robots.txt`, `sitemap.xml` | For search engines and AI crawlers (see section 2) |
| `vercel.json` | Vercel preview settings only (caching, noindex on `*.vercel.app`) |
