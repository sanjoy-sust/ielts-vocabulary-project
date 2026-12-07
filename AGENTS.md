# IELTS Lexicon project instructions

## Architecture
- Static HTML, CSS and JavaScript site for GitHub Pages.
- Keep the project framework-free unless explicitly requested: no build system, backend, database, login or API.
- Preserve the existing GitHub Pages workflow.

## Data
- `vocabulary.json` is canonical; keep its embedded copy in `index.html` exactly synchronised.
- Each entry needs `word`, `english`, `bangla`, `synonyms[]`, and `antonyms[]`.
- Do not claim more unique entries than actually exist. Clearly describe inflected forms as word forms rather than separate headwords.
- Keep definitions and Bengali translations accurate and useful for IELTS learners.
- Avoid misleading synonyms/antonyms; use a clear no-direct-antonym note when appropriate.

## MCQ behaviour
- Include vocabulary meaning, synonym and antonym question types.
- English, বাংলা and Both language choices must all be visible and functional.
- Meaning questions should use the selected language for answer options; synonym/antonym choices remain English vocabulary terms, with bilingual prompts in Both mode.
- Language choices: English, বাংলা, Both.
- Both mode must show question prompts and every answer option in both languages.
- Support 10/20/40 questions and 2/4/5/10/20/40 answer choices.
- Distractors must be unique and there must be exactly one correct answer.
- After submission, always highlight the correct option green; highlight a selected wrong option red; disable all answer inputs and show the score.
- Results are calculated locally; no user data or scores are sent to a server.

## UI and accessibility
- Maintain professional responsive mobile-first design.
- Mobile tables should be readable without horizontal scrolling.
- Keep navigation, search, pagination and quiz controls usable on touch screens.
- Use semantic labels, visible focus, sufficient contrast and keyboard-operable controls.
- Keep advertisement placeholders separate from study controls.

## Validation
- Validate JSON and required fields.
- Ensure embedded data equals `vocabulary.json`.
- Test all language modes, option counts, scoring and correct/wrong answer highlighting.
- Check mobile layout and GitHub Pages compatibility before committing.
