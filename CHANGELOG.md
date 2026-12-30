# Changelog

All notable output-affecting changes to this project are documented here.
`OUTPUT_VERSION` (see `src/report.ts`) bumps whenever a change can alter output for identical
input — geometry, emission, engine configuration, tuning defaults, review/float marking.

## OUTPUT_VERSION 2

Since 0.2.0 (2026-09-19).

- OCR is chosen page by page: a page is recognized when it has image content and fewer than 20
  characters of embedded text. Before, the document's average decided for every page. Blank and
  vector-only pages are no longer sent to OCR.
- A document that uses both paths reports `path: "mixed"` and always carries `### pN` page markers.
- Text positions follow the page's viewport, so rotated pages and pages whose visible area does
  not start at the origin can read differently.
- Text-layer `txt` and `raw` output is built from the same blocks as the Markdown (paragraphs,
  headings, list items), not one block per line. In `raw`, `words` are the PDF's text runs with
  measured boxes.
- `--debug-words` also writes text-layer items, not only OCR words.
- Since 0.2.4: CCITTFax pages no longer decode blank on Windows during OCR.

## OUTPUT_VERSION 1 — initial

Initial release.
