# playwright-demo1

Demo end-to-end testing with [Playwright](https://playwright.dev/) + [Allure Report](https://allurereport.org/),
running on Chromium, Firefox, and WebKit, with a GitHub Actions pipeline that publishes the Allure report to
AWS S3 and GitHub Pages.

## Tech Stack

| Tool                 | Version   |
|----------------------|-----------|
| Node.js              | 20+       |
| @playwright/test     | ^1.65.1   |
| allure-playwright    | ^3.15.0   |
| allure-commandline   | ^2.46.2   |
| Java (for Allure CLI) | 8+       |

## Project Structure

```
.
├── .github/
│   ├── samples/playwright.yml   # Sample plain Playwright workflow
│   └── workflows/allure.yml     # CI: run tests, publish Allure report (S3 + GitHub Pages)
├── tests/
│   └── example.spec.ts          # Tests that are executed (testDir)
├── tests-examples/
│   └── demo-todo-app.spec.ts    # Reference examples (not executed)
├── playwright.config.ts         # Playwright config (reporters: line + allure-playwright)
└── package.json
```

## Getting Started

```bash
# 1. Clone
git clone https://github.com/hendisantika/playwright-demo1.git
cd playwright-demo1

# 2. Install dependencies
npm ci

# 3. Install Playwright browsers (add --with-deps on Linux)
npx playwright install
```

## Running Tests

| Command                 | Description                                  |
|-------------------------|----------------------------------------------|
| `npm test`              | Run all tests on Chromium, Firefox, WebKit   |
| `npm run test:chromium` | Run tests on Chromium only                   |
| `npm run test:headed`   | Run tests with a visible browser             |
| `npm run test:ui`       | Open Playwright UI mode                      |

Other useful commands:

```bash
npx playwright test tests/example.spec.ts   # run a single file
npx playwright test -g "has title"          # run by test name
npx playwright codegen https://playwright.dev # record a new test
```

Expected output:

```
Running 6 tests using 6 workers
  6 passed
```

## Allure Report

Each test run writes raw results to `allure-results/`. The Allure CLI requires Java to be installed.

| Command                   | Description                                         |
|---------------------------|-----------------------------------------------------|
| `npm run allure:generate` | Generate HTML report into `allure-report/`          |
| `npm run allure:open`     | Open the generated report in the browser            |
| `npm run allure:serve`    | Generate a temporary report and open it directly    |

## CI/CD (GitHub Actions)

Workflow [`.github/workflows/allure.yml`](.github/workflows/allure.yml) runs on push / pull request to `main`/`master`
and on manual dispatch:

1. **setup-and-run-tests** – runs the tests in 3 parallel shards (`--shard=i/3`) and uploads each shard's
   `allure-results` as an artifact.
2. **generate-report** – merges shard results, pulls report history from S3, generates the Allure report and uploads
   it to `s3://allure-reports212/report/<timestamp>/`. The report URL is written to the job summary.
3. **deploy-to-github-pages** – merges shard results (no second test run), builds the report with history and
   publishes it to the `gh-pages` branch (last 10 runs, `index.html` points to the latest) and the latest report to
   the `allure-report` branch.

The publish jobs are skipped on pull requests; tests still run. Concurrent runs on the same branch are cancelled.

Required repository secrets:

| Secret                  | Used for                        |
|-------------------------|---------------------------------|
| `AWS_ACCESS_KEY_ID`     | Upload report to S3             |
| `AWS_SECRET_ACCESS_KEY` | Upload report to S3             |

GitHub Pages deployment uses the built-in `GITHUB_TOKEN` (`permissions: contents: write`), so no personal access
token is needed. If the repository restricts workflow permissions, enable **Settings → Actions → General → Workflow
permissions → Read and write permissions**.

## Troubleshooting

- **Firefox fails to launch (`browserType.launch: Timeout`) on a recent macOS** – the bundled browser is too old.
  Make sure you are on the Playwright version in `package.json` and re-run `npx playwright install`.
- **`allure: command not found` / Java error** – install a JDK and use the `npm run allure:*` scripts (they use the
  local `allure-commandline`).
