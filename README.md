# Notebook to Anki Bridge

**Move flashcards from supported Google NotebookLM flashcard views into Anki.**

Notebook to Anki Bridge is a free, open-source Firefox extension for students and lifelong learners who use Google NotebookLM to create flashcards and Anki to review them with spaced repetition.

It captures structured flashcards from supported Notebook pages, lets you review the cards, and exports them to Anki or to CSV/TSV.

[Install from Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/notebook-to-anki-bridge/) · [Report a bug](https://github.com/NexoraDev110/Notebook-to-Anki-Bridge/issues/new) · [Read the privacy policy](PRIVACY.md)

> Independent community project. Not affiliated with or endorsed by Google or Anki.

## Why use it?

NotebookLM can generate useful flashcards, while Anki is built for long-term spaced-repetition study. Moving cards between the two should not mean copying every question and answer by hand.

With Notebook to Anki Bridge you can:

- Capture structured flashcards from supported fullscreen and embedded/right-side flashcard views.
- Preview captured cards before exporting.
- Send cards directly to an existing Anki deck through AnkiConnect.
- Export cards as CSV or TSV.
- Search your Anki deck list and preserve your existing deck hierarchy.
- Detect and skip duplicate or incomplete cards.
- Convert NotebookLM dollar-delimited LaTeX formulas to Anki-compatible MathJax delimiters during export.

## Requirements

- Desktop Firefox 128 or later.
- A supported Google Notebook page containing generated flashcards.
- AnkiConnect running locally if you want to send cards directly to Anki. CSV/TSV export does not require AnkiConnect.

## Install

### Recommended: Firefox Add-ons

Install the extension from the [official Firefox Add-ons listing](https://addons.mozilla.org/en-US/firefox/addon/notebook-to-anki-bridge/).

The AMO listing is the recommended installation and update channel. The source repository may contain changes newer than the currently approved AMO release.

### Temporary installation for development

1. Download or clone this repository.
2. Open `about:debugging#/runtime/this-firefox` in Firefox.
3. Select **This Firefox** → **Load Temporary Add-on**.
4. Choose the root `manifest.json`.
5. Open or reload a supported Google Notebook page containing flashcards.
6. Open the **NAB** panel, preview the captured cards, then export them or send them to Anki.

Temporary add-ons are removed when Firefox is fully closed.

## Send cards to Anki

1. Install [Anki](https://apps.ankiweb.net/).
2. Install [AnkiConnect](https://ankiweb.net/shared/info/2055492159) in Anki.
3. Keep Anki running.
4. Open a supported Notebook flashcard page.
5. Open the NAB panel and choose an existing destination deck.
6. Preview the cards and select the Anki import action.

The extension uses AnkiConnect at `http://127.0.0.1:8765` (or `localhost:8765`). It does not create decks automatically or overwrite existing notes. Notes are added using Anki's Basic note type with Front and Back fields.

## Compatibility and limitations

- The extractor currently supports the observed structured flashcard response in fullscreen artifact pages and embedded/right-side flashcard panels.
- It relies on an undocumented Google Notebook RPC format. Google may change that format without notice, which can temporarily break capture until the extension is updated.
- Compatibility with every account, locale, notebook, or future version of Google's interface is not guaranteed.
- Image blocks are represented using available alt text or placeholders. Image files are not downloaded or embedded in Anki.
- Direct Anki import requires AnkiConnect. CSV/TSV export is available without it.

## Privacy

Flashcard content is processed locally in your browser. The extension does not send captured Notebook content to a developer-operated server and does not include analytics or advertising trackers.

Anki imports happen only when you explicitly choose the import action, and are sent to your own local AnkiConnect service. See [PRIVACY.md](PRIVACY.md) for details.

## Open source and contributions

This project is released under the [MIT License](LICENSE).

Bug reports, reproducible examples, documentation improvements, and code contributions are welcome. Before opening a pull request, please read [CONTRIBUTING.md](CONTRIBUTING.md).

When reporting a capture problem, include:
- Firefox version and operating system.
- Whether the flashcards were open in fullscreen or the embedded/right-side panel.
- The extension version.
- The steps needed to reproduce the problem.
- Relevant console errors, with personal or sensitive content removed.

Please do not post private Notebook content, authentication data, cookies, or personal information in public issues.

## Development

The repository contains a Firefox build at its root. A separate Chrome build is maintained under `chrome/`, but Firefox is the primary distribution target.

To build a Firefox-only AMO package on Windows PowerShell:

```powershell
.\\scripts\\package-firefox.ps1
```

The script creates a Firefox-only ZIP in `dist/`, with `manifest.json` at the archive root. Inspect and test the generated package before submitting it to AMO. Do not upload GitHub's automatically generated source ZIP as the AMO package.

The extractor currently observes the `v9rmvd` flashcard RPC response from `https://notebook.google.com/_/LabsTailwindUi/data/batchexecute`. This implementation detail is undocumented and may change.

## Project links

- [Source code](https://github.com/NexoraDev110/Notebook-to-Anki-Bridge)
- [Firefox Add-ons listing](https://addons.mozilla.org/en-US/firefox/addon/notebook-to-anki-bridge/)
- [Issues and feature requests](https://github.com/NexoraDev110/Notebook-to-Anki-Bridge/issues)
- [Privacy policy](PRIVACY.md)
- [MIT License](LICENSE)
