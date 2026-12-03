# תורה צמחונית — דבר תורה צמחוני / טבעוני על פרשת השבוע

The site's source, migrated from Google Sites (`sites.google.com/view/vegantorah`) to GitHub Pages with Jekyll.

## Structure

| Path | Contents |
|---|---|
| `index.html` | The "about the site" text on the home page |
| `_data/home.yml` | The home page lists: portions by book, holidays, further reading. Add a new page here |
| `_layouts/home.html` | Home page design (hero, "this week's portion" card, sections) |
| `_layouts/article.html` | Divrei torah page design |
| `pages/*.html` | Every divrei torah page (weekly portions, holidays, Q&A and so on). Each file starts with a `title` and a `description`: the description is what Google shows in search results, so it's worth editing by hand |
| `_layouts/default.html` | The shared frame: header, footer, SEO tags, schema.org data |
| `assets/style.css` | Styling (right-to-left, mobile layout, dark mode) |
| `assets/og-image.png` | The image shown when a link is shared on WhatsApp or Facebook |

## Adding or editing a page
1. Create a file in `pages/` with front matter:
   ```
   ---
   title: "דבר תורה צמחוני / טבעוני על ..."
   description: "Up to about 155 characters summarizing the page"
   permalink: /page-address/
   type: article
   ---
   <h3>Heading</h3>
   <p>Text…</p>
   ```
2. Add a link to it in `_data/home.yml` (under the right book, holidays, or `more`).

## Turning on GitHub Pages
Settings → Pages → Source: **Deploy from a branch**, Branch: `main`, folder `/ (root)`.
The site will be at `https://bambiker.github.io/vegantorah/`.

## Custom domain (recommended for SEO)
1. Buy a domain (for example `vegantorah.co.il`) and point its DNS records at GitHub Pages.
2. Settings → Pages → Custom domain.
3. In `_config.yml` change `url` to the domain and `baseurl` to `""`.

## Moving over from Google Sites
- Google Sites can't do 301 redirects. Once the new site is indexed, replace the content of each old page with a short "the site has moved" notice and a link to the matching new page, so that both sites don't stay up with duplicate content.
- Register the new site in Google Search Console, put the verification code in `_config.yml` (`webmaster_verifications`), and submit `sitemap.xml`.
- Update external links to the site (Facebook, other sites, email signatures).

## Running locally
```
bundle install
bundle exec jekyll serve
```

## Printable book

`/book/` (layout `_layouts/book.html`, styles `assets/book.css`) collects every page listed in
`_data/home.yml` into one book, paginated in the browser by paged.js (`assets/vendor/`).
It always reflects the current site content; the Hebrew production date is set when the page is opened.
Open it, wait for "הספר מוכן", then print / save as PDF. The page is `noindex` and kept out of the sitemap.
