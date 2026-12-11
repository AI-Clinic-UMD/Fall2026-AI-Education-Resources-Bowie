# AI Job Search Guide — City of Bowie

A small website that helps Bowie residents use AI tools (ChatGPT, Gemini, Claude, Copilot) in their job search.
Built by the INST623 team for the Bowie Career Center.

## What is in this folder

```
ai-job-search-guide/
├── index.html                  The whole website: HTML, CSS and JavaScript in one file
├── README.md                   This guide
├── ACCESSIBILITY.md            What the accessibility audit found and how each item was handled
└── assets/
    ├── images/
    │   └── city-of-bowie-logo.png    Logo used in the site header
    ├── icons/                         Every icon used on the site, as separate SVG files
    │   ├── (21 files: search.svg, copy.svg, arrow-up.svg, …)
    │   └── LICENSE.txt                Lucide icon licence (ISC), must stay with the icons
    ├── fonts/                         Inter font, hosted with the site (no Google Fonts calls)
    │   ├── inter-latin-400.woff2 / -500 / -700
    │   └── OFL-LICENSE.txt            Inter font licence (SIL Open Font License), must stay with the font
    └── docs/
        └── ai-job-search-handbook.pdf   ← ADD THIS: the printable handbook (not included yet)
```

To view the site, open `index.html` in any web browser. Keep the `assets` folder next to it, or the logo and font will not load.
The page loads nothing from outside sites: the logo, icons and font all come from this folder.

## How index.html is organised

The CSS and JavaScript are kept inside `index.html` on purpose, so the site stays one file that is easy to paste into CivicPlus.
Each part is marked with a clear banner comment:

| Banner | What it holds |
|---|---|
| `CSS BEGINS HERE` … `CSS ENDS HERE` | All colors, fonts, spacing and layout. Colors and fonts are set once in the `:root` block. |
| `HTML BEGINS HERE` … `HTML ENDS HERE` | Everything visitors see. |
| `EDITABLE CONTENT: …` | One marker per page (Home, each of the 6 guides, Search results). The words inside these blocks are safe to edit. |
| `JAVASCRIPT BEGINS HERE` … `JAVASCRIPT ENDS HERE` | Page switching, menu, show/hide sections, copy buttons and search. |

The icons also stay inside the page as a small "sprite", so they work even without the `assets/icons` files.
The files in `assets/icons` are copies for designers or for reuse elsewhere.

## How to update the content (for City staff)

1. **Change words:** open `index.html` in a text editor, search for the text you want to change, and edit it inside an `EDITABLE CONTENT` block.
   Do not change `class`, `id` or `data-…` attributes; the styling and search depend on them.
   The search bar reads the page text automatically, so new text becomes searchable on its own.
2. **Add a guide:** copy an existing guide section (`<section class="view" data-route="/guide/…">`), give it a new `data-route` and `id`, and add a card for it in the "Job search guides" list on the Home page.
3. **"Last checked" date:** change `LAST_CHECKED` at the top of the JavaScript. Every "Last checked" line updates.
4. **Font:** when TT Norms is available, change `--font-brand` in the `:root` block, for example `"TT Norms", "Inter", Arial, sans-serif`.
5. **Placeholder links:** links marked `REPLACE-URL` point to placeholder addresses. Replace them with the correct City pages.
6. **Draft text:** text marked `DRAFT` is waiting for final wording.

## Moving the site to CivicPlus (hand-off checklist)

- [ ] Upload `assets/images/city-of-bowie-logo.png` to CivicPlus and change the logo's `src` in `index.html` to its new address.
- [ ] Upload the three font files in `assets/fonts` and change the three `url("assets/fonts/…")` lines at the top of the CSS to their new addresses.
- [ ] Confirm with City communications that this is the current approved version of the Bowie logo.
- [ ] Upload the printable handbook PDF and update the three links to `assets/docs/ai-job-search-handbook.pdf`.
- [ ] Paste `index.html` into CivicPlus (or upload it) and check every page.
- [ ] **QR code:** once the site has its final web address on CivicPlus, create a QR code from that address and add it to the printable handbook.
- [ ] **Career Center address:** add the confirmed address to the handbook's last page (still to be confirmed with Kay).
- [ ] Replace all `REPLACE-URL` links.
- [ ] Run an accessibility check again after the move (see `ACCESSIBILITY.md`).

For layout or design changes, the Figma file has the full design system (colors, type and components).
For content-only updates, `index.html` is all that is needed.

## Third-party assets and licences

Everything below is free to use on a government website. Keep the licence files with the assets.

| Asset | Source | Licence | What is required |
|---|---|---|---|
| Icons (21) | Lucide (lucide.dev) | ISC (some icons MIT, from Feather) | Keep `assets/icons/LICENSE.txt` |
| Inter font | The Inter Project (rsms.me/inter) | SIL Open Font License 1.1 | Keep `assets/fonts/OFL-LICENSE.txt` |
| City of Bowie logo | City of Bowie | Owned by the City | Use the City's approved version |

No photos, stock images or other outside files are used.
