# IELTS Vocabulary Builder

Static HTML/CSS/JavaScript project. No login, backend, or database required.

## Run
Open `index.html` in a browser, or serve this folder with any static web server.

## Included
- Searchable vocabulary with English explanations and Bangla meanings
- Pagination (10, 20, 40 rows per page)
- Vocabulary tier selector (300 / 600 / 1,000)
- MCQ exam with 10 / 20 / 40 questions and instant scoring
- Responsive layout for mobile and desktop
- AdSense placeholder positions

## Important content note
This starter build currently contains 544 curated vocabulary entries. The tier selector is ready for 300/600/1,000-entry collections; add more bilingual entries to `vocabulary.json` to fill the larger tiers. The app reads its embedded copy in `index.html`, so after editing the JSON, replace the `const vocabulary = [...]` data in `index.html` with the updated array (or use a build step to generate it).

## Google AdSense
Ad placeholders are not live ads. After your site is approved, replace the placeholder `<div class="ad-slot">` blocks with the official responsive AdSense code and your publisher/ad-unit identifiers. Follow AdSense policies and applicable consent requirements.
