# SimpRightFromTemplateTest

Automated API and UI tests for the [Toolshop demo app](https://practicesoftwaretesting.com) (API at `https://api.practicesoftwaretesting.com`), run logged out. They're written in TypeScript with Playwright, and every test starts as a YAML scenario that its spec follows step by step, with a validator checking the two match. The results, each run's report with its history and the test cases and bugs, are on the portal: https://zaytsman.github.io/SimpRightFromTemplateTest/.

## Quick start

Node.js 22.18 or newer.

```bash
npm ci                     # the packages
npm run install:browsers   # Chromium and its system packages, for the UI tests
npm test                   # both Playwright projects: api (no browser) and ui (Chromium)
```

No secrets are needed: the tests run logged out.

## Commands

```bash
npm test                          # both projects (api, ui)
npm run test:api                  # API project only
npm run test:ui                   # UI project only
npm run test:smoke                # the tests tagged @smoke
npm run test:headed               # UI project with a visible browser
npm run test:debug                # Playwright's debugger
npx playwright test -g "UI-001:"  # one test by scenario ID
npm run typecheck                 # tsc --noEmit
npm run validate:scenarios        # scenario and bug files, IDs and specs; prints the next free IDs
npm run check:step-titles         # step titles vs scenario steps, from a JSON report
npm run doctor                    # simpright.yml and its parts, the core's imports, the core vs the template (reads GitHub)
npm run apply -- --dry-run        # what simpright.yml's parts need; without --dry-run, written
npm run inspect:ui -- / --logged-out   # the page inspector: data-test elements + accessibility tree, read-only
npm run test-cases:build          # the portal's Test Cases data, from the scenarios
npm run bugs:build                # the portal's Bugs data, from the bug files
npm run portal:build              # the portal's config, from simpright.yml
npm run report                    # open the last HTML report
```

## Layout

```text
src/
  config/          env.ts, defineProject.ts (core); project.ts, roles.ts (the seams)
  envs/            TEST.json: URLs, timeouts, users
  api/             clients, services, DTOs, fixtures, auth, the coverage hook
  ui/              pages (with components and dialogs), fixtures (with preconditions), auth
  fixtures/        base.ts (core) and the merged test that specs import as @fixtures
  data/            TestConstants.ts, factories
  utils/           assertion helpers, HTTP checks, env placeholders
  globalSetup.ts
tests/             api/<area>/*.spec.ts, ui/<area>/*.spec.ts
test-scenarios/    api/<area>/*.yml, ui/<area>/*.yml
bugs/              <ID>.yml (README.md shows the format)
scripts/           the page inspector
docs/
  framework/       conventions.md (the rules) and the longer docs
  api/contracts/   the API contracts, one file per area
  user-stories/    user stories, the QA agents' input
  analysis/        the agents' analyses and test plans
  wiki/            the GitHub wiki's pages (published on push)
.github/           the CI workflows and Dependabot, written by npm run apply
.claude/           the kit's Claude Code skills and QA agents, written by npm run apply
.simpright/        state.json: what npm run apply wrote
simpright.yml      the project config the kit's commands and the agents read (tests never do)
```

## Test runs

On GitHub Actions; every run can also be started by hand.

| Run | Layer | When | What it runs |
|---|---|---|---|
| UI regression | UI | weekdays 06:15 UTC (08:15 Kyiv, 09:15 in summer) | every UI test |
| API regression | API | weekdays 02:15 UTC (04:15 Kyiv, 05:15 in summer) | every API test |
| Smoke | UI + API | by hand | the tests tagged `@smoke` |
| Custom UI | UI | by hand | an area picked at the start, optionally a title filter |
| Custom API | API | by hand | an area picked at the start, optionally a title filter |

`PR Checks` (`verify`) runs on every pull request into `main`: typecheck, scenario validation, `doctor` and a build of the portal's pages. Each run's HTML report goes to the [portal](https://zaytsman.github.io/SimpRightFromTemplateTest/), which keeps the last 10 per run; the Test Cases and Bugs pages are published when the scenarios or bug files change on `main`, and the wiki when `docs/wiki/` does.

## QA agents

Claude Code commands from the SimpRight Kit, in `.claude/` (written by `npm run apply`; never edit them by hand):

| Command | What it does |
|---|---|
| `/simpright-qa-analyze-requirements <story>` | Analyses a user story or bug, plans its tests (API first), then writes the API and UI scenarios |
| `/simpright-qa-write-api-contracts <source>` | Writes or updates the API contracts from an OpenAPI spec or the API's source code |
| `/simpright-qa-write-api-scenarios-from-contract <contract>` | Proposes and writes API scenarios from a contract |
| `/simpright-qa-write-api-scenarios-from-steps <steps>` | Turns API test steps, requests or a Bruno collection into scenarios |
| `/simpright-qa-write-ui-scenarios-from-steps <steps>` | Turns manual UI test steps into scenarios, checked in the live app |
| `/simpright-qa-implement-api-scenarios <file>` | Automates API scenarios as specs |
| `/simpright-qa-implement-ui-scenarios <file>` | Automates UI scenarios as specs |
| `/simpright-qa-review-tests [target]` | Reviews tests against their scenarios and the conventions |
| `/simpright-qa-heal-tests [run]` | Diagnoses failing tests and fixes the approved ones |
| `/simpright-qa-report-bug <bug>` | Records bugs as bug files and links the scenarios that hit them |

Each asks for your OK before it writes anything.

## Built on

[SimpRightTemplate](https://github.com/Zaytsman/SimpRightTemplate) v0.4.0 and the [SimpRight Kit](https://github.com/Zaytsman/SimpRightKit) 0.4.0. The core files, listed under `core` in `simpright.yml`, stay as the template ships them (`npm run doctor` checks them). `/simpright-setup` changes the kit's parts, and `/simpright-doctor` checks the setup.

## License

[MIT](LICENSE)
