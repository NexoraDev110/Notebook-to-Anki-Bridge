# Changelog

## Firefox 0.3.8 / Chrome 0.3.8

- Convert NotebookLM dollar-delimited LaTeX formulas to Anki MathJax delimiters during export.
- Preserve LaTeX commands and ordinary text; support inline and display math.
- Apply normalization to both Front and Back fields in both browser builds.
- Filter Anki destination deck search results strictly; preserve the previous selection without showing non-matching decks.


## Firefox 0.3.4

- Replaced HTML-string UI construction with explicit DOM element creation.
- Added Firefox's explicit no-data-collection declaration to the source manifest.
- Added a reproducible Windows PowerShell script for building a Firefox-only AMO ZIP.
- Tightened request matching to the exact Notebook batchexecute endpoint.
- No change to the supported RPC formats or Anki import behavior.

## Chrome 0.3.5

- Replaced HTML-string UI construction with explicit DOM element creation.
- Preserved the in-product privacy disclosure.
- Tightened request matching to the exact Notebook batchexecute endpoint.
- No change to the supported RPC formats or Anki import behavior.

## Firefox 0.3.3 / Chrome 0.3.4

- Added the Chrome-specific Manifest V3 build.
- Added an in-product privacy disclosure to the Chrome build.
