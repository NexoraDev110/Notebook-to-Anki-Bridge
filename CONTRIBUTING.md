# Contributing

Thank you for considering contributing to Notebook to Anki Bridge.

The project is an independent, open-source Firefox extension that captures flashcards from supported Google Notebook pages and exports them to Anki.

## Ways to contribute

- Report reproducible bugs.
- Improve setup instructions, documentation, and translations.
- Suggest focused improvements to the Firefox experience.
- Submit fixes with tests or clear manual verification steps.

## Before opening an issue

Please check existing issues first. For bug reports, include:

- Firefox version and operating system.
- Extension version.
- Whether the source flashcards were displayed fullscreen or in the embedded/right-side panel.
- Exact reproduction steps.
- Relevant console errors or sanitized diagnostic output.

Do not include private Notebook content, cookies, authorization headers, account identifiers, or other sensitive information.

## Pull requests

1. Keep changes focused and explain the user problem they solve.
2. Preserve the separate Firefox and Chrome build structures.
3. Do not add analytics, telemetry, remote content transmission, or broad host permissions.
4. Do not log or expose cookies, authorization values, request headers, or private Notebook content.
5. Update documentation and the changelog when behavior or user-facing functionality changes.
6. Test the Firefox build and, when relevant, the packaged Firefox ZIP.
7. Describe the tests you ran and any limitations that remain.

## Compatibility notes

The flashcard extractor depends on an undocumented Google Notebook RPC response. Changes to its parsing or request matching should include a sanitized fixture or a clear explanation of how the behavior was verified. Never commit real users' Notebook data or authentication material.

## License

By submitting a contribution, you agree that it may be distributed under the project's MIT License.
