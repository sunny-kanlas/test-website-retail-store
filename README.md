# Kesar Threads Boutique – test website (Retail Store)

A small static website for a **fictional** business, used to test the **SEO Strategy** module of Reppoo for the
**Retail Store** industry. The business, people, phone number and address are made up.

- Live site: https://sunny-kanlas.github.io/test-website-retail-store/
- Industry template: `Boutiques_Fashion_Retail_SEO_Strategy_Bible.xlsx`
- Business schema type: `ClothingStore`

## Pages

The pages follow the columns of the "SEO Page Checklist" tab of the industry workbook.

| Page | URL | Checklist column |
|---|---|---|
| Home | `index.html` | Homepage |
| About | `about.html` | About / Our Story |
| Bridal | `collections/bridal-designer-wear.html` | Collections - Bridal/Designer |
| Everyday | `collections/everyday-casual-wear.html` | Collections - Everyday/Casual |
| Lookbook | `lookbook.html` | Lookbook / Style Guide |
| Visit | `store-locator.html` | Store Locator |
| Contact | `contact.html` | Contact |
| Blog | `blog.html` | Blog (template) |

Also on the site: `thank-you.html` (form landing page, `noindex`), `robots.txt`, `sitemap.xml`, `llms.txt`.

## Gaps left on purpose

The site is good but not perfect, so the SEO checks have something to find:

- `lookbook.html` has no meta description.
- `store-locator.html` is left out of `sitemap.xml`.
- The second image on `collections/bridal-designer-wear.html` has no `alt` text.
- No GA4 / Google Tag Manager code on any page.

## Host it

GitHub Pages, deploy from branch `main`, folder `/ (root)`. Plain HTML and CSS, no build step.
