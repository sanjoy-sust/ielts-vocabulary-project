# Project instructions

## Architecture
- Static HTML/CSS/JavaScript IELTS vocabulary site hosted on GitHub Pages.
- Keep it framework-free: no npm/build step, server, database, login, API or secrets unless explicitly requested.
- Preserve `.github/workflows/static.yml`.

## Data conventions
- `vocabulary.json` is the canonical source. Each entry must contain `word`, `english`, `bangla`, `synonyms` (array) and `antonyms` (array).
- Synonyms and antonyms must fit the relevant sense and part of speech. They are context-sensitive: do not add unrelated terms.
- When no natural opposite exists, use `["No direct antonym in common use"]` instead of forcing one.
- Keep the embedded dataset in `index.html` synchronised with `vocabulary.json` so a direct file open works without fetching data.

## UI and behaviour
- Maintain the professional, responsive, mobile-first interface.
- Keep separate navigation pages for Vocabulary, Synonyms & Antonyms, MCQ Practice and About.
- Keep each list's search, tier and pagination independent.
- Use accessible labels, keyboard-operable controls, visible focus states and readable contrast.
- Keep advertising placements separate from quiz controls; ad placeholders are not live advertisements.

## MCQ
- Support 10, 20 and 40 questions and 2, 4, 5, 10, 20 and 40 answer-choice counts.
- Generate one correct answer and distinct distractors; never repeat an answer option.
- Show local scoring after submission and disable duplicate submission.

## Validation before changes
- Parse `vocabulary.json` and ensure every entry has valid fields and non-empty synonym/antonym arrays.
- Ensure embedded HTML data matches the JSON file.
- Check navigation, filtering, pagination, quiz generation/submission and mobile layout.
- Claim only the real number of unique words present, not the future 1,000-word target.
- Update README when project features or behaviour change.
