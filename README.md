# kshitij-portfolio

Personal portfolio of Kshitij Parte: robotics, machine learning and neuroscience, told as a story in seven chapters.

This is a static site with no build step. Everything (markup, styles and scripts) lives in `index.html`.

To deploy, serve the repository root as-is. On Cloudflare Pages: framework preset **None**, build command **empty**, output directory **/**.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site, including SEO tags, structured data and the lead form |
| `404.html` | Not-found page that sends visitors back to the story or the contact form |
| `og-image.png` | 1200x630 preview shown when the link is shared on LinkedIn, WhatsApp, X and others |
| `favicon.svg`, `apple-touch-icon.png` | Browser tab and home-screen icons |
| `robots.txt`, `sitemap.xml` | Tell search engines what to crawl |
| `_headers` | Cloudflare Pages security and caching headers |

## Before going live: fill these in

1. **Contact email**: replace `hello@yourdomain.in` in `index.html` (it appears 3 times, including the form's `data-email`).
2. **Site address**: the site is canonicalised to `https://sevnthetic.in/`. If the domain changes, find-and-replace it in `index.html`, `robots.txt` and `sitemap.xml`.
3. **Profile links**: set the GitHub, LinkedIn, Google Scholar and Resume links in chapter VII, and add the same profile URLs to the `"sameAs": []` list in the JSON-LD block in `<head>`. That is how Google ties your profiles to this site.
4. **Placeholders**: every `[bracketed]` text (projects, years, tools, university, awards) is a placeholder. Real project names and results are what search engines rank.
5. **Optional, recommended**: create a free form endpoint (Formspree or Web3Forms) and paste it into the form's `data-endpoint` so leads arrive without the visitor's mail app opening.

## Lead tracking

Buttons carry `data-cta` attributes and the form fires a `generate_lead` event with the lead type. These are sent to GA4 (`gtag`) or Plausible if either is installed; otherwise nothing is sent.
