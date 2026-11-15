# ASTECH GLOBAL website

## Source and publication
- This repository is the canonical source for the public site. Preserve current work and inspect the latest main branch before changes.
- Static output lives in `public/`; Vercel serves it with the existing `vercel.json` configuration.
- Edit shared templates in `source/build.py` and product content in `source/products.py`, then run `python source/build.py`. Keep generated HTML committed.
- The root `index.html` must be Turkish. English home is `index-en.html`; keep explicit `index-tr.html` links working. Language links must point to the corresponding page.
- Publish only within the user's requested scope. Verify the `astech-global-vercel` deployment after pushing; do not mistake another project's status for the production result.

## Design system
- Premium, restrained, approachable corporate identity. Preserve the AG artwork and serif wordmark.
- Palette: cream #F2E6D6, ink #0F1720, midnight #0E3A52, petroleum #155E75, sage #5F7F7A, copper #C58A58.
- Inner pages start with a full-width navy hero, transitioning softly to cream below the readable copy. Do not cover entire inner pages with uninterrupted cream.
- Use sage, pale petroleum and warm copper in small supporting surfaces and details. Avoid neon, strong gradients, decorative clutter and generic AI imagery.
- Header is transparent with light branding over dark hero, then softly cream with dark branding on scroll. Mobile menu remains readable cream/dark.
- Solutions must align exactly with adjacent navigation: same font, baseline and visual weight. No chevron beside its label. Preserve hover, click, keyboard and touch access.
- Highlight Assistant, Process Intelligence, Contract Intelligence and Finance Guard; include three secondary solutions in the dropdown.
- Do not publish speculative pricing, ratings, guaranteed ROI or invented proof/customer claims.

## Review before completion
- Ask whether spacing, contrast, hierarchy and navigation still feel like one design system. Refine observed issues before publishing.
- Check home, Solutions, Contact, About and FAQ; both languages; initial/scrolled headers; dropdown and product links.
- Check narrow layouts for overflow and wrapped copy. Keep fades below text, never through it.
- Run the generator and JS syntax checks; verify local links, anchors, language links and the Turkish root.
- Use a second design review for substantial visual changes when delegation is authorised.
