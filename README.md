# Folio

A mobile-first personal bookshelf for books, customizable notebooks, loose sheets, and reading highlights.

## Run

Open `index.html` in a browser, or serve it on any static web host. All cover artwork is embedded; there are no build steps or external runtime dependencies.

## Publish on GitHub Pages

1. Create a new repository named `folio` under your GitHub account.
2. Upload `index.html` and this README to the repository root on `main`.
3. In Settings → Pages, select Deploy from a branch, then `main` and `/ (root)`, and save. GitHub Pages availability depends on repository visibility and account plan.

## Prototype scope

- Notebook cover opening, animated page flips, paper/cover customization, and a page index.
- Unified shelf, filters, rearrangement, global add, loose pages and filing.
- TXT import and sentence-level highlighting; sample reading, notes and batch filing; manual annotation for PDFs/EPUBs. PDF rendering depends on the browser; EPUB files can be stored but not read natively.
- Local browser storage (localStorage and IndexedDB when permitted); no backend or synchronization. Previous chat preview data does not migrate to a different browser origin.
- Example book covers are design mockups, not official editions. The Art of Noticing and The Creative Act have original demonstration text, not quotations. Walden uses selected public-domain excerpts.

## Verification

Mobile-sized Chromium (390 × 844) in-memory browser checks passed for notebook opening/page turns, writing, loose-sheet filing, customization, sample reading highlights/notes and notebook transfer, TXT import and highlight, and search. Browser navigation was restricted in the test environment; persistent storage across reloads and native iOS rendering were not verified.
