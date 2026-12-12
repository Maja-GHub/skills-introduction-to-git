# Copilot instructions

## Project context

This is a GitHub Skills self-paced "Introduction to Git" exercise. The learner-facing exercise is a small browser game, Stack Overflown, implemented with plain HTML, CSS, and JavaScript under `src/` (`index.html`, `index.js`, `patterns.js`, and `style.css`). Exercise steps live under `.github/steps/`; GitHub Actions workflows use `skills/exercise-toolkit`. The devcontainer configures the learner environment and Live Server preview.

## Architecture and validation

There is no package manager, build script, or automated test suite. Preview the game in the configured Codespaces/VS Code Live Server environment and manually verify browser behavior. Exercise progression and setup are workflow-driven; preserve the expected `.github/steps/` paths and toolkit integration.

## Working guidance

- Keep game code dependency-free unless the task explicitly requires otherwise.
- Avoid changing exercise workflow behavior, step filenames, or devcontainer assumptions as incidental cleanup.
- Make learner-facing changes clear and consistent with the self-paced Git exercise.
- Report that verification is manual; no automated tests are configured.
- Never expose credentials or other secrets.
