# Al Qasar Furniture

This static website presents curtains, majlis seating and upholstery in Al Mamourah, Ras Al Khaimah. The Google Maps category is “Curtain supplier”.

## Pages

| Page | File |
| --- | --- |
| Home | `index.html` |
| Services | `services.html` |
| Curtains | `services/curtains.html` |
| Majlis seating | `services/majlis-seating.html` |
| Upholstery | `services/upholstery.html` |
| How we work | `how-we-work.html` |
| Choosing fabrics | `choosing-fabrics.html` |
| Fabric & room notes | `fabric-room-notes.html` |
| About | `about.html` |
| FAQ & booking | `faq.html` |
| Contact | `contact.html` |

## Static deployment on Vercel

Import the repository root and select **Other** as the framework. Leave the install and build commands empty. The output directory is `.` and the files are ready to serve. The canonical home URL ends in `/`. All other pages keep their `.html` extensions. Missing paths use `404.html`, which carries `noindex` and is excluded from the sitemap.

The current origin is `https://al-qasar-furniture.vercel.app`. To change domains, substitute the new HTTP or HTTPS origin in this command and redeploy.

```sh
node scripts/set-site-url.mjs https://real-domain
```

The script reads the current origin from the home canonical link. It updates all page metadata, including the error page, along with `sitemap.xml`, `robots.txt` and this README. Repeating the command with the same origin leaves the files untouched.

## Mobile loading

Each photograph uses responsive WebP variants with `srcset`, `sizes`, explicit `width` and `height`, and descriptive alt text. Each hero and its matching responsive preload use `fetchpriority="high"`. Images below the hero use `loading="lazy"` and `decoding="async"`.

The single stylesheet, `site.css`, defines self-hosted WOFF2 fonts with `font-display: swap`. Pages preload the two files used above the fold for the wordmark, heading and text. The browser defers `site.js` until the HTML has been parsed.

## Contact and photography

The owner still needs to confirm **058 848 8470** for WhatsApp. The Google rating was not read live. Each closing section links to “Read our reviews on Google” without showing a star rating.

Treat the images as “Style inspiration”. They illustrate furnishing ideas and do not document the client’s work.

## Local checks

Run the checks from the repository root with Node.js, Chrome, Hallmark, the QA dependencies in `qa/node_modules` and Python with Pillow and NumPy.

```sh
node qa/sloplint.mjs
node qa/check.mjs
node qa/hero-contrast.mjs
node qa/hero-brightness.mjs
python3 qa/contrast.py
node qa/lh.mjs
```

The checks start and stop their own local servers. Mobile Lighthouse writes a report for each content page in `lighthouse/` and a table in `lighthouse-summary.md`. The deployment excludes QA scripts, reports and documentation.
