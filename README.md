# IELTS Lexicon

A professional responsive static IELTS vocabulary learning application.

## Run
Open `index.html` in a modern browser or publish this repository with GitHub Pages. No build, server, backend, API, login or database is required.

## Features
- English definitions and Bangla meanings
- Separate Synonyms & Antonyms page, searchable and paginated
- MCQ exams with 10 / 20 / 40 questions and 2 / 4 / 5 / 10 / 20 / 40 answer-choice settings
- Instant local scoring without authentication or database
- Responsive mobile and desktop UI
- AdSense placeholder positions
- GitHub Pages workflow

## Data
`vocabulary.json` is the canonical editable data file. Each item contains `word`, `english`, `bangla`, `synonyms[]`, and `antonyms[]`. The same collection is embedded in `index.html` so the static page works from a direct file open without a fetch step.

Current collection: 544 unique entries. Tier controls use the available data and do not claim missing words. Synonyms and antonyms depend on context; `No direct antonym in common use` is used where a natural opposite is not meaningful.

## Google AdSense
Advertisement areas are placeholders and not live ads. Replace them with official responsive ad-unit code and your approved publisher details after approval. Follow Google publisher policies and applicable consent requirements.
