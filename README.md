# Playwright Portfolio

This project contains an end-to-end test suite built with Playwright and TypeScript. It exercises a documentation-style site across several browser contexts and validates UI, accessibility, API, and artifact-handling behavior.

## Project purpose

The suite is organized to cover:

- UI smoke and navigation checks
- Accessibility basics
- API requests and response validation
- Artifact collection for failed runs
- Page Object Model structure for reusable test logic

## Project structure

- `tests/specs/` — end-to-end test cases
- `tests/pages/` — page object classes
- `tests/helpers/` — shared selectors and helpers
- `playwright.config.ts` — global configuration, reporters, and artifact settings
- `docs/` and `landing/` — static content used by the tests

## Getting started

Prerequisites:

- Node.js
- npm

Install dependencies:

```bash
npm install
npm run pw:install
```

Run the test suite:

```bash
npm test
```

Open the HTML report after a run:

```bash
npm run report
```

## Useful scripts

- `npm test` — run the Playwright suite
- `npm run test:ui` — run tests in UI mode
- `npm run test:headed` — run tests in headed mode
- `npm run test:debug` — run tests with Playwright debug mode
- `npm run report` — open the HTML report
- `npm run test:allure` — run tests with Allure reporting
- `npm run allure:generate` — generate an Allure report

## Notes

- Tests are configured to run with browser artifacts enabled for failures.
- The test configuration includes retry and reporting settings managed in `playwright.config.ts`.

