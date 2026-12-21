# Contributing to ARA 3084 · Fantasy Guide · Floating Castles

Thank you for helping travellers reach the Floating Castles safely! Contributions of code, guiding prompts, translations and documentation are welcome.

## Principles
- **Local-first:** the agent must work fully offline in the browser. No accounts, no tracking, no network calls for user content; itineraries and travel plans stay in local storage.
- **Trilingual parity (i18n):** every user-facing string exists in English, Português (pt-BR) and Español. If you add or change text in one language, update the other two in the same pull request — including `README.md`, `README.pt-BR.md`, `README.es.md` and `docs/guide.md`.
- **No build step:** plain HTML/CSS/JS in `index.html`. Keep it dependency-free so GitHub Pages can serve the repository root as-is.

## Development
1. Open `index.html` in a browser, or serve the folder with any static server.
2. Make your change, keeping EN/PT/ES parity.
3. Run the test suite (Node 20+, no dependencies):

   ```bash
   node tests/run.mjs
   ```

4. Manually check the page in all three languages, including saving and reloading an itinerary.

## Style
- Small, focused commits with clear messages.
- Match the existing formatting; two-space indentation.
- Guiding examples should stay specific to the Fantasy Guide role: safe routes, etiquette, preparation, hospitality and matching castles to a traveller's mood.

## Reporting issues
Open an issue describing what you expected, what happened, your browser, and the language in use. Never paste private itinerary content into an issue.
