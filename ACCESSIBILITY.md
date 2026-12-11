# Accessibility report

Audit: AChecker (atutor.ca/achecker), WCAG 2.0 Level AA, run December 9, 2026.
Result before changes: **1 known problem, 1 likely problem, 243 potential problems.**

"Potential problems" are items the checker cannot judge by itself. It asks a person to look at them.
Each one was reviewed below. Changes were made only where they help, and none of them change how the site looks or works.
This was confirmed by comparing screenshots of every page at desktop and phone sizes, before and after, pixel by pixel.

A second, independent checker (axe-core, WCAG 2.0/2.1 A and AA plus best practices) was run on all 12 pages after the changes: **0 issues.**

## Fixed

| Audit item | What was wrong | Fix |
|---|---|---|
| **Known problem.** Check 174, Anchor contains no text (2.4.4) | The floating "back to top" button was only an arrow icon. Its name was in `aria-label`, which some tools do not read. | Added hidden text "Back to top" inside the link, plus a `title`. |
| **Likely problem.** Check 81, List used to format text | The search results list was an empty `<ol>` sitting in the page. | The list is now created by the script only when there are results to show. |
| Check 100, blockquote used for indentation (42 places) | The copy-and-paste prompts used `<blockquote>`, which means "quotation". They are example text, not quotes. | Changed to `<div class="prompt-text">`. Same styling, and the copy buttons still work. |
| Checks 270/271, text direction | The page did not say which way the text reads. | Added `dir="ltr"` to `<html>`. |
| Check 189, label describes control | The header search box was labelled only "Search the guide". | The hidden label now reads "Search the AI Job Search Guide". |
| Icons inside the show/hide buttons (37) | They were hidden only because a parent element was hidden, which older browsers can miss. | Each icon is now marked as decorative itself (`aria-hidden`, `focusable="false"`), like every other icon on the site. |
| axe "region" (found by the second checker) | The back-to-top button sat outside the page's landmarks. | Moved it inside `<main>`. It is fixed in place, so it does not move on screen. |

## Already met (reviewed, no change needed)

| Audit item | Why it passes |
|---|---|
| Check 28, skip to content link | A "Skip to main content" link is the first thing on the page. |
| Checks 8, 11, 14, 16, 251, logo image | The logo is the only image. Its alt text, "City of Bowie, Maryland", says what it shows, and it needs no long description. |
| Check 19, link text (61 links) | Every link has clear text. Links that open new tabs say "(opens in a new tab)" to screen readers. |
| Check 262, groups of links | The main menu, breadcrumbs, previous/next links and footer links are each grouped in a named `<nav>`. |
| Checks 42–45, headings | Headings follow the page outline (one `<h1>` per page, then `<h2>`, `<h3>`, `<h4>`). |
| Checks 55, 86, color alone | Search boxes show focus with a border and an outline. Copy buttons change their wording ("Copied"), not only their color. |
| Checks 246, 267, 268, 269, 272, forms | The search boxes are optional and send nothing anywhere. An empty search tells screen-reader users "Type a word to search, for example resume." |
| Check 265, tab order | Tab order follows the reading order: logo, menu, search, page content, footer. |
| Check 87, flicker | Nothing flashes. Movement and smooth scrolling turn off when "reduce motion" is set on the device. |
| Check 89, script interface | Menus, show/hide sections and search suggestions use proper buttons with `aria-expanded`, work with the keyboard and announce changes. |
| Check 54, page title | The title changes for every page (for example "Writing a resume | AI Job Search Guide | City of Bowie"). |
| Check 110, language | The whole page is in English and marked `lang="en"`. |
| Check 184, site map | The site has 4 main pages plus 6 guides. The main menu and footer list them all, so it does not need a separate site map. |
| Checks 248, 250, 276, 131 | Lists are real lists. Instructions do not rely on shape or position. The header and footer are the same on every page. There are no long quotations. |

## Icons and assets check

- All 133 icons on the page are decorative and hidden from screen readers. Wherever an icon is the only thing in a button or link, it has hidden text instead (Menu, Search, Back to top).
- Every icon the page uses exists, and the one unused icon was removed.
- Icons match the official Lucide icon set, and the licence is included.
- The logo has alt text "City of Bowie, Maryland" and is saved at 2x size, so it stays sharp on high-resolution screens.
- The font is now hosted with the site, so visitors' browsers no longer contact Google. That is better for privacy, and it works even where outside font servers are blocked.

## Before launch on CivicPlus

- Run AChecker again on the live address. CivicPlus adds its own header and footer, and those need checking too.
- Make sure the handbook PDF is itself accessible (tagged PDF, reading order, alt text on images).
- Do a quick keyboard-only pass: Tab through Home and one guide, and open and close a section.
