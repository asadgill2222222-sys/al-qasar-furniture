# Al Qasar Furniture

Al Qasar Furniture is a furnishing workshop in Al Mamourah, Ras Al Khaimah. The site covers curtains, majlis seating and upholstery. Its colours come from a majlis at dusk, with cream curtains, camel cushions, dark wood and a narrow line of gold piping.

## Name and contact details

Use **Al Qasar Furniture** in the header, page titles and link previews. The decorative wordmark at the foot of the page reads **Al Qasar**. The [Google Maps listing](https://www.google.com/maps/search/?api=1&query=AL%20QASAR%20FURNITURE&query_place_id=ChIJF9-ezi9x9j4R2dQPUVqT2ro) uses the category “Curtain supplier”.

The Contact page gives the street address as Sheikh Salem Bin Sultan St, Al Mamourah, Ras Al Khaimah. Elsewhere the address is Al Mamourah, Ras Al Khaimah. Calls use [058 848 8470](tel:+971588488470). The owner still needs to confirm the number for WhatsApp. Each enquiry names the page or service. The Google reviews link carries no rating.

## Palette

| Token | Hex | Use |
|---|---|---|
| date cream | #F7F0E5 | main page background |
| camel felt | #ECDDC6 | alternating section bands, cards |
| smoked pearl | #EFE8E1 | Detail sections and footer |
| roasted date | #3B2216 | Menu, closing band, process numerals and floating WhatsApp icon |
| majlis gold | #C49A45 | Decorative piping, tuft buttons and seams |
| stitch tan | #B59A7A | Decorative running stitches and hairlines |
| date ink | #2E1A10 | headings, body text, links |
| deep henna | #7A3B1C | Secondary accent |
| soft ink | #5A4636 | secondary text, descriptions |

### Contrast (WCAG, calculated)
| Text colour | date cream #F7F0E5 | camel felt #ECDDC6 | smoked pearl #EFE8E1 |
|---|---:|---:|---:|
| date ink #2E1A10 | 14.59 | 12.37 | 13.61 |
| deep henna #7A3B1C | 7.51 | 6.37 | 7.00 |
| soft ink #5A4636 | 7.85 | 6.65 | 7.32 |

Date cream on roasted date has a contrast ratio of 13.01:1. The lowest pairing in the table is deep henna on camel felt at 6.37:1. Gold and stitch tan are reserved for decoration. The primary WhatsApp button uses date ink on date cream.

## Typography

- Frank Ruhl Libre sets the headings, wordmark, menu links and step numbers. The display file is [display.woff2](fonts/display.woff2).
- Alegreya Sans sets the body text and controls. The body file is [body.woff2](fonts/body.woff2). Body text starts at 18px.
- The [stylesheet](site.css) defines both faces and their local fallbacks. Each page preloads both files.

## Piping, tufting and running stitch

- A 3px gold line and a 1px dashed tan stitch mark the beginning of a section.
- A 10px camel border surrounds each framed image. The dashed inset follows the corners and an 18px gold button sits at the top centre.
- Each step number sits inside a 50px roasted-date circle with a fine gold ring and four stitches.
- The Home photograph fills the first screen. On phones the inner heroes use 77svh with a 520px minimum. A tight gradient backs the lower text, and the navigation fade ends at 80px. The middle of each photograph stays clear. [Hero contrast](qa/hero-contrast.mjs) and [brightness](qa/hero-brightness.mjs) checks cover seven widths.
- The menu opens from the left. Camel links alternate with gold-edged links on roasted date. The menu keeps focus inside, closes with Escape and returns focus to the Menu button. Reduced motion replaces the slide with a fade.
- On desktop the central Majlis seating card sits 32px above Curtains and Upholstery. On phones the three services stack vertically.
- The process uses 4:5 photographs and numbered steps along a dashed thread. The images alternate sides on desktop and come first on phones.
- The roasted-date closing section brings together WhatsApp, phone, address, directions and “Read our reviews on Google”. The floating WhatsApp link appears once the hero scrolls out of view.
- The smoked-pearl footer uses the Big Wordmark layout. The Services, Workshop and Contact columns fold into disclosure groups on phones. The address and telephone sit above the fading Al Qasar wordmark.
- The photographs are “Style inspiration”. They illustrate furnishings and textile details without claiming the workshop completed the pictured projects.

## Pages

[README.md](README.md) lists the eleven content pages. [SECTIONS.md](SECTIONS.md) maps each section to its photographs and design references.

## Awwwards design references

| Reference | Design detail |
|---|---|
| [Albert Holz - Manufacture of Furniture](https://www.awwwards.com/sites/albert-holz-manufacture-of-furniture) | Workshop stories and the sequence of process images |
| [Case Furniture](https://www.awwwards.com/sites/case-furniture) | Space around the furnishings, service cards and fabric notes |
| [Luxury Furniture Company](https://www.awwwards.com/sites/luxury-furniture-company) | Dark contact section and large serif footer wordmark |

## 21st.dev components

The footer adapts the supplied component code. The other sections use the listed designs as references.

| Section | Awwwards reference | 21st.dev component | URL | Code fetched |
|---|---|---|---|---|
| Header + cushion-row menu | Luxury Furniture Company | @coss.com drawer | https://21st.dev/@coss.com/components/drawer | design followed, coded fresh |
| Photo heroes | Case Furniture | @cnippet-dev davincho-hero-1 | https://21st.dev/@cnippet-dev/components/davincho-hero-1 | design followed, coded fresh |
| Section edges (piped seam) | Albert Holz - Manufacture of Furniture | @aadixc0de conversation-divider | https://21st.dev/@aadixc0de/components/conversation-divider | design followed, coded fresh |
| Brand story / About | Albert Holz - Manufacture of Furniture | @ruixen.ui combined-featured-section | https://21st.dev/@ruixen.ui/components/combined-featured-section | design followed, coded fresh |
| Home and Services cards | Case Furniture | @deltacomponents product-card | https://21st.dev/@deltacomponents/components/product-card | design followed, coded fresh |
| How we work / service steps (thread line) | Albert Holz - Manufacture of Furniture | @reacthive step-stack | https://21st.dev/@reacthive/components/step-stack | design followed, coded fresh |
| What's included | Case Furniture | @meschacirung features-8 | https://21st.dev/@meschacirung/components/features-8 | design followed, coded fresh |
| Fabric-details row | Luxury Furniture Company | @shadcnui-blocks carousel-02 | https://21st.dev/@shadcnui-blocks/components/carousel-02 | design followed, coded fresh |
| Choosing fabrics / who it's for | Case Furniture | @skovhm task-list | https://21st.dev/@skovhm/components/task-list | design followed, coded fresh |
| Fabric & room notes gallery | Luxury Furniture Company | @preetsuthar17 responsive-masonry-layout | https://21st.dev/@preetsuthar17/components/responsive-masonry-layout | design followed, coded fresh |
| FAQ & booking | Case Furniture | @ibrandify single-open-accordion | https://21st.dev/@ibrandify/components/single-open-accordion | design followed, coded fresh |
| Closing + contact | Luxury Furniture Company | @shadcnblockscom shadcnblocks-com-cta10 | https://21st.dev/@shadcnblockscom/components/shadcnblocks-com-cta10 | design followed, coded fresh |
| Footer | Luxury Furniture Company | @vilqor wordmark-footer (Footer with Big Wordmark, id 46554) | https://21st.dev/@vilqor/components/wordmark-footer | Yes, adapted to the site palette and typography |
| Floating WhatsApp | Albert Holz - Manufacture of Furniture | @jatin-yadav05 book-a-call-button | https://21st.dev/@jatin-yadav05/components/book-a-call-button | design followed, coded fresh |
