# Cypress E2E Automation (Cypress + Cucumber)

This repository contains a Cypress end-to-end automation project with Cucumber-style feature support and HTML report generation.

**Summary:**
- End-to-end UI tests authored with Cypress (`cypress`) and Cucumber-style feature files (`@badeball/cypress-cucumber-preprocessor`).
- Test results can be converted to an HTML report using `multiple-cucumber-html-reporter`.

**Quick Links:**
- Tests: [cypress](cypress)
- Cucumber JSON results: cypress/cucumberReports/results.json
- Cucumber HTML report: cypress/cucumberReports/cucumber-htmlreport.html (generated)

**Prerequisites**
- Node.js (>=16 recommended)
- npm (or yarn)

Install dependencies:

```bash
npm install
```

Available npm scripts (from `package.json`):
- `npm run test` — run tests headless (default browser)
- `npm run headTest` — run tests headful (headed)
- `npm run chromeTest` — run tests in Chrome (note: script uses project script name)
- `npm run SmokeTest` — run a smoke spec (as configured)

Common Cypress commands:
- Open interactive Test Runner:

```bash
npx cypress open
```

- Run all tests headless:

```bash
npm run test
```

Generating Cucumber HTML report
1. Ensure tests are run with the cucumber preprocessor enabled so that a JSON results file is produced at `cypress/cucumberReports/results.json`.
2. Generate the HTML report (project includes `cucumber-html-report.js`):

```bash
# After test run (produces results.json)
node cucumber-html-report.js
# Output: ./cypress/cucumberReports/cucumber-htmlreport.html
```

Project structure (key folders):
- `cypress/`
	- `e2e/` — Cypress test specs (`*.cy.js`)
	- `integration/` — legacy/integration-style tests and example suites
	- `fixtures/` — test data files (JSON, CSV)
	- `support/` — Cypress support and commands
	- `cucumberReports/` — cucumber JSON results and generated HTML report

- `cypress.config.js` — Cypress configuration
- `package.json` — project scripts & dependencies
- `cucumber-html-report.js` — script to generate HTML report from cucumber JSON

Best practices / notes
- Keep feature files under `cypress/integration/BDD_Cucumber` (or the configured features folder).
- Update `cucumber-html-report.js` metadata/customData values to reflect your project and run details.
- If you modify test-related dependencies, run `npm install` to update local modules.

Contributing
- Create branches per feature or bugfix, add tests, and open a PR describing changes.


