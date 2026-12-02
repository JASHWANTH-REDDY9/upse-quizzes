# UPSC Science & Technology Quiz

A self-contained, mobile-friendly 50-question practice quiz for UPSC CSE Prelims.

## Features

- 50 single-correct MCQs covering Indian science and technology contributions
- 2 marks per question; maximum score 100
- No negative marking
- Question navigation and editable responses before submission
- Automatic score calculation
- Explanations and full answer review after submission
- No build step or third-party libraries required

## Run locally

Open `index.html` in a modern web browser.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Open the **Actions** tab and confirm workflows are allowed.
4. The workflow in `.github/workflows/deploy-pages.yml` will deploy the quiz after a push to `main`.
5. Once the workflow completes successfully, the public site will be available at:

   https://jashwanth-reddy9.github.io/upse-quizzes/

If GitHub Pages is already enabled for GitHub Actions, the first deployment should start automatically after the workflow is committed.
