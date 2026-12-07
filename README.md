# IELTS Lexicon

A responsive static IELTS vocabulary and MCQ practice application.

## Run
Open `index.html` in a modern browser or publish the repository with GitHub Pages. No build step, backend, API, login or database is required.

## Features
- 1224+ unique vocabulary entries with English definitions and Bangla meanings.
- Synonyms and antonyms with searchable, paginated lists.
- MCQ language selector: English, বাংলা, or Both.
- Bilingual mode displays the question and each answer choice in English and Bangla.
- 10 / 20 / 40 question exams and 2 / 4 / 5 / 10 / 20 / 40 answer choices.
- Instant results, green correct-answer highlighting and red incorrect-selection highlighting.
- Responsive desktop, tablet and mobile layouts; mobile tables become readable vocabulary cards.
- No authentication, server or database required.

## Vocabulary data
`vocabulary.json` is the canonical data source. Entries contain `word`, `english`, `bangla`, `synonyms[]`, and `antonyms[]`. The same dataset is embedded in `index.html` so the app also works when opened directly from disk without a runtime fetch.

The collection includes academic headwords and useful word forms. Word forms are explicitly described in their English and Bangla meanings. Some forms are grammatical variants, not separate headwords. Synonyms and antonyms are context-sensitive; where a direct antonym is not natural, the data says so rather than inventing one.

## Google AdSense
Ad areas are placeholders, not live advertisements. Add official responsive ad-unit code only after publisher approval and follow Google publisher policies and applicable consent requirements.
