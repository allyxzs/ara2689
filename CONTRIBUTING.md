# Contributing to ARA 2689 — Landscape Guide · Stones

Thanks for helping this local-first, trilingual (EN/PT/ES) earth & climate agent grow.

## Ground rules

- **Local-first:** the agent must keep working from `index.html` with no account, server, tracking or network dependency. Notes and favourites stay in the visitor's browser.
- **i18n parity:** every user-facing string, fact, quiz item and document change must land in English, Portuguese and Spanish together. If you cannot translate, say so in the pull request so a reviewer can help.
- **Stone accuracy:** hardness values follow the Mohs scale; rock names, landform terms and safety advice must be checkable against a geology or land-management reference. Never encourage scratching, hammering or collecting from protected, heritage or private stone.
- **Landscape safety:** route and viewpoint advice must mention access, edges, tides or weather where relevant, and must respect site rules and closures.

## Development

1. Open `index.html` directly in a browser, or serve the folder with any static file server.
2. Make your change in all three languages.
3. Run the test suite before committing:

   ```bash
   node tests/run.mjs
   ```

4. Check the page at a narrow mobile width and with keyboard navigation only.
5. Update `CHANGELOG.md` under *Unreleased*.

## Pull requests

- Keep each pull request focused: one fact set, one translation pass, or one interface fix.
- Describe what changed in EN, PT and ES, and note any string you could not translate.
- Confirm that `node tests/run.mjs` passes and that the page still works offline after first load.

## Reporting problems

Open an issue with the browser, language, the stone or landscape term involved, and what you expected to see. Screenshots help; personal location data does not — please do not share private addresses or exact sensitive-site coordinates.
