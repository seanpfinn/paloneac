# Palone Bros. Air Conditioning — redesign proposal

[![Palone Bros. social preview: a blueprint of a central air system draws itself, condenser on the roof to ceiling diffusers, airflow switches on, a redline revision cloud marks rev 4, and the mobile tab bar rises last](og/og-preview.gif)](og/og-video.mp4)

<sub>Social preview video, 1200×630 at 60 fps. Click for the full-quality mp4.</sub>

A single-file concept homepage for **paloneac.com**, the website of Palone Bros. Air Conditioning Corp., a four-generation family HVAC contractor at 10024 Avenue D, Brooklyn, NY 11236 (founded 1928 as Eddie's Refrigeration; 718-241-1100; Mon–Fri 7–4). It replaces the current WordPress / Elementor 4.3 site.

**Live preview:** https://paloneac.vercel.app

## Concept

**Drawn to spec since 1928.** Palone's whole pitch is mechanical: plan-and-spec jobs from engineers' drawings, design-build systems drawn by its own sales division, and rectangular duct bent in its own shop. So the site is built like a set of mechanical drawings, in the logo's blue with its orange as the redline.

- **Hero:** a navy blueprint sheet (`M-001`) where an isometric central-air system draws itself: condenser on the roof, copper lines in orange, the air handler, a shop-fabricated supply trunk, takeoffs and three ceiling diffusers. A status line narrates it (`Drafting the system → Fabricating duct in our Brooklyn shop → Installed · air on`), airflow chevrons start moving through the trunk, and a redline revision cloud marks **Δ4**. The sheet's title block carries the real revision history: 1928 Eddie's Refrigeration → John & Vincent join → Manhattan division → fourth generation today. The headline is the company's own logo tagline: *Four generations of keeping NYC cool.*
- **Our story** is a revision table, next to the company's own 1966 Yellow Pages trade ad featuring John J. Palone (from their gallery), framed like a clipping.
- **"We've probably been on your block"** (the closing set piece) turns the two raw address dumps on the live site (390 entries) into a searchable lobby-style directory board, by **street name only**, with a borough filter. Typing "Carroll" shows 10 projects on Carroll Street. It plays its counter and row-fill beat when it scrolls into view.

## Audit summary (live site, December 1, 2026)

1. **The homepage has no title, no description and no social tags.** `<title>` is empty on the homepage; inner pages are titled just "Services", "Projects", "Gallery", "Contact Us" with no brand or location. No meta description, no Open Graph or Twitter tags, no structured data anywhere. → Production title/description, OG image + video, `HVACBusiness` + `FAQPage` JSON-LD (this build).
2. **The best selling points are buried under stock photos.** The hero is "WELCOME TO PALONE BROTHERS" over a stock Brooklyn Bridge skyline, and the About image is a stock DUMBO street. 1928, four generations, the in-house duct plant, taking over other companies' "problem" jobs, BBB A+ and the 1966 Yellow Pages ad are all on inner pages or in the gallery. → Promoted to the hero, proof band, tabs and story.
3. **The project pages publish clients' home addresses, including apartment and penthouse numbers.** ~72 Manhattan and ~324 Brooklyn/Queens entries, six of them duplicated (e.g. "280 1st St." and "280 1st Street"), with Queens and a Great Neck address inside the Brooklyn list. → Show street-level counts only (this build); retire the raw lists. *(Raise this in conversation, not in a cold email.)*
4. **Heading misuse everywhere.** The phone number and hours are `<h3>`s, the subhead is an `<h2>`, footer column titles are `<h4>`s, and every line on the Contact page (names, extensions) is an `<h2>`. → One H1, ordered H2/H3, real lists.
5. **Services reads as Manhattan-only.** The Services page opens "a variety of services in Manhattan" and describes only the Manhattan teams; Brooklyn customers get no service copy. The footer repeats the same five links under both "Manhattan" and "Brooklyn / Queens" (each list rendered twice). → Services organized by job type, both boroughs throughout.
6. **Heavy, unlabeled gallery.** 60+ images, most 1000px JPEGs at 450 KB–1 MB, no alt text or captions, plus a second batch of older low-res photos; 19 brand logos as images with no alt text. → Eight captioned photos with written alt text; brands as text.
7. **Contact friction.** The quote form asks 11 fields (title, company, street address, city, state, zip) and no email address is published anywhere. Hours read "7:00-4:00" in the header and "7:00-4:00 ET" elsewhere. → Eight-field form with borough and job type, tap-to-call extensions, one hours format.
8. **Hygiene.** Elementor generator tag exposed, logo as a 700px PNG with no alt text, Facebook link labeled "Facebook-f", no favicon set or manifest.

## What's in the redesign

- Utility strip (labeled `aside`): phone, hours, BBB A+ link.
- Header with the Palone lockup traced from the live logo, five anchor links and a "Request a quote" pill; working mobile menu.
- Blueprint hero (above), "What's the job?" chips that open the matching service tab.
- Proof band: years since 1928 (computed), 4 generations, 390 listed projects, in-house duct shop, BBB A+.
- **On the job**: eight of the company's own install photos, hotlinked from their WordPress uploads, captioned, bento grid on desktop and a swipe row on phones.
- **What's the job?** tabs (`role=tablist`, arrow/Home/End keys, horizontal on phones): Plan & spec · Design-build · System replacement · Retrofit a finished space · Service & repair · Maintenance contracts · Another company's job · Ductwork sales. Each panel carries a riveted equipment-plate fact. The panel area reserves its tallest state so switching tabs doesn't move the page.
- **Duct shop** section with a flat-pattern drawing over their own duct photo.
- **Our story** revision table + 1966 Yellow Pages clipping.
- **Directory board** (above) + equipment brands as text.
- FAQ (seven, from their own copy), contact desks with real extensions (installation 102, Manhattan service 103, Brooklyn service 120), address with the 101st Street entrance, hours with today highlighted in New York time, and a shorter quote form.
- **Mobile tab bar** (≤980px): monogram · Services · Projects · Call (sheet with all four numbers) · **Get a quote** pill ("Quote" under 560px). Rises after the hero's drawing finishes, stays visible through the footer, scroll-spy on Services and Projects.

## Type, color, accessibility

- **Type:** Archivo (variable width) at 116–120% width for display, echoing the wide logo wordmark; Archivo 400 for body; Source Serif 4 600 italic for accents; IBM Plex Mono for drawing annotations and labels. The live site's Roboto and Fahkwang are replaced.
- **Color:** logo blue `#1683c9` (text `#0b5c9f`), logo orange `#f26a22` (text `#b0420c`, redline on navy `#ff9a5c`), navy `#0a2b5a`, paper `#f5f3ee`.
- axe-core (wcag2a/aa, 2.1aa, 2.2aa, best-practice): **0 violations** at 1440px and 390px. Skip link, landmarks, ordered headings, 44px targets, focus rings swapped for dark sections, `aria-live` status and result counts, reduced motion shows every final state.
- Verified at 1440, 390 and 360px: no horizontal overflow, no console errors, tab bar visible at hero, mid-page and footer (with and without reduced motion) and hidden on desktop, exactly one selected tab-bar item in Services and Projects and none elsewhere.

## Spacing & performance

- Spacing tokens 8/12/16/24/32/48/64px, section padding `clamp(64px,9vw,112px)`; line-height and tracking tokens on `:root`.
- One `backdrop-filter` (sticky header), one rAF-throttled scroll handler (`getBoundingClientRect()` for header, scroll-spy and the directory beat), CSS-gradient blueprint grid, no blend modes. The hero's airflow loop pauses when the hero is off screen.
- Load sequence: header slides down → headline lines rise from masks → lede, CTAs, chips → the sheet springs in → the drawing draws, fills and switches on → revision cloud → tab bar rises. Gated on `load` + `document.fonts.ready` + 250ms with a 4s fallback.

## Notes before launch

- **Logo:** the monogram and PALONEBROS wordmark are traced from the live `cropped-Palone_Logo700x161.png` at half resolution (the sandbox couldn't download the file directly), with a redrawn snowflake and live text for "AIR CONDITIONING CORP". Replace `<symbol id="brand-logo">` / `brand-mono` with the master vector and regenerate the icons.
- **Photos:** hotlinked from `paloneac.com/wp-content/uploads/2021/…`. Move them to the new host, compress them (most are 0.5–1 MB) and confirm rights. The Yellow Pages ad is the company's own framed print from their gallery.
- **No invented claims.** Everything comes from the live site: 1928, Eddie's Refrigeration, the family history, divisions, services, duct shop, brands, staff and extensions, hours, address, BBB A+. Project counts are computed from the live lists (318 unique Brooklyn/Queens + 72 Manhattan entries). The drawing is an illustration, not a specific job.
- **Confirm before launch:** whether the Brooklyn list's Great Neck Road entry is Brooklyn or Long Island; whether Queens is a service area or just past jobs; a public email address; license numbers to show in the footer; whether the Manhattan entries with repeat addresses (e.g. five floors at 145 East 57th) should count as one project.
- **Form:** demo submit handler. Wire it to the office inbox before launch.

## Refinement pass — December 6, 2026 (size & spacing)

- **Bug fix:** with reduced motion on, the page script stopped on load (the boot ran before the tab bar and drawing were defined), which left the directory empty and the tabs, menu and call sheet dead for those visitors. The boot now runs last; no console errors at any width, with or without reduced motion.
- **Section rhythm:** section padding `clamp(64px,9vw,112px)` → `clamp(64px,8vw,96px)`, so content-to-content between sections is 192px on desktop instead of 224px.
- **Hero:** the headline mask's negative margin was eating the eyebrow gap (2px on desktop); now 16px at every width.
- **Proof band:** short values (98 years · Gen 4 · 390 · In-house · A+) so every figure stays on one line in five columns; tighter cells on phones.
- **Story:** the Yellow Pages clipping column narrowed and vertically centered on desktop; on phones it's cropped to 4:3 around John J. Palone and the Eddie's sign.
- **Phones:** the drawing's title block shows only the revision list, as a 2×2 grid; the duct shop copy comes before its photo; the directory header drops its secondary label; brands at 16px; FAQ rows 18px padding; hours condensed to Mon–Fri / Sat–Sun beside the address; footer links in two columns.
- **Page height:** 1440px 8,692 → 8,341 · 390px 11,877 → 10,700 · 360px 12,213 → 11,078.
- **Checks:** axe 0 violations at 1440 and 390 (before and after), no horizontal overflow at 1440/390/360, tab bar visible from hero to footer with correct scroll-spy, every block gap on the 8/12/16/24/32/48px scale.

## Files

- `index.html` — the page (inline CSS/JS; Google Fonts only external dependency)
- `logo.svg`, `favicon.svg`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest`
- `og/og-video.mp4`, `og/og-image.jpg`, `og/og-preview.gif`, `og/og-video.html` (deterministic `render(t)` composition)

## Social preview & metadata

- Live URL: https://paloneac.vercel.app — `og:url` and the canonical point here until launch, so Facebook and LinkedIn scrape this preview instead of the old site.
- **At launch:** find-and-replace `https://paloneac.vercel.app` with `https://paloneac.com` in `index.html`, then re-scrape in the Facebook Sharing Debugger.
