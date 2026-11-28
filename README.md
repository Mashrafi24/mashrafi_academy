# Mashrafi's Academy

**Learn · Build · Excel** — a responsive academic learning website for Software Engineering, Software Design, UML modelling and exam preparation.

## Features

- Premium responsive landing page with mobile navigation.
- UML learning studio with four sample diagrams (Use Case, Class, Sequence and Activity).
- Diagram switching, zoom controls, reset and SVG export.
- OBE question-bank examples showing marks, provisional CO mapping, Bloom level and BNQF Cognitive domain.
- Interactive five-question MCQ practice with instant feedback and progress indicator.
- Subject pages for Software Design and Software Engineering.
- Notes, tutorials and exam-preparation starter pages.

## Project structure

```text
mashrafi-academy/
├── index.html
├── style.css
├── script.js
├── README.md
├── assets/images/
├── assets/diagrams/
├── data/                 # Sample question and course data
├── pages/                # Subject and resource pages
└── screenshots/          # Add real browser screenshots here
```

## Run locally

No build step or package installation is required. Open `index.html` in a browser, or run:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a public repository named `mashrafi-academy` under `Mashrafi24`.
2. Upload the contents of this folder to the repository root (not the containing folder).
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, branch `main`, folder `/ (root)`, then save.
5. When deployment completes, the expected URL is `https://mashrafi24.github.io/mashrafi-academy/`.

## Customise

- Edit content and sections in `index.html` and the files under `pages/`.
- Update design tokens and responsive layouts in `style.css`.
- Update diagram definitions and quiz behaviour in `script.js`.
- Add question data in `data/questions.json` and course metadata in `data/courses.json`.
- Put genuine project screenshots in `screenshots/`.

## Important academic note

The question bank currently contains illustrative sample questions. CO labels and descriptions are provisional examples, not official course outcomes. Replace them with the exact CO statements and approved syllabus content provided by your instructor before submitting academic work.

## Current limitations

This is a static front-end learning website. Quiz answers are processed in the browser; there is no login, server-side database, saved student progress, admin panel or cloud question management. Those features require a backend or a suitable hosted service.

## Author

**Md. Mashrafi Rahman** · [GitHub @Mashrafi24](https://github.com/Mashrafi24)
