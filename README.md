# Learning Playwright Fundamentals

This repository contains beginner-friendly Playwright automation examples written with TypeScript. It covers Playwright basics, browser-context-page handling, test options, annotations, `test.describe()`, locator commands, assertions, shadow DOM, file upload and download, scrolling, test hooks, data-driven testing, the Page Object Model, and interview-focused notes.

## Repository Contents

```text
.
├── Notes/
│   └── PlaywrightNotes.md
├── tests/
│   ├── 01_Basics/
│   ├── 02_TestAnnotations/
│   ├── 03_LocatorCommands/
│   ├── 04_SessionStorage/
│   ├── 05_Reporter/
│   ├── 06_MultipleElements/
│   ├── 07_WebTable/
│   ├── 08_dropdowns/
│   ├── 09_Frames_iFrames/
│   ├── 10_KeyboardEvents/
│   ├── 11_Hover_Drag_Drop/
│   ├── 12_Alerts/
│   ├── 13_svg/
│   ├── 14_ShadowDOM/
│   ├── 15_FileUpload_Download/
│   ├── 16_Scroll_ToElement/
│   ├── 17_Assertions/
│   ├── 18_TestHooks/
│   ├── 19_DataDriven/
│   └── 20_POM/
├── utils/
│   ├── CustomReporter.ts
│   ├── csvReader.ts
│   ├── dbReader.ts
│   └── yamlReader.ts
├── playwright.config.ts
├── package.json
└── README.md
```

## Latest Additions

- Added [Notes/PlaywrightNotes.md](Notes/PlaywrightNotes.md), a detailed interview preparation document.
- Added session storage examples for OrangeHRM login reuse.
- Added a custom HTML reporter in [utils/CustomReporter.ts](utils/CustomReporter.ts).
- Added reporting examples for custom reports and Allure reports.
- Added multiple-element handling examples using `allInnerTexts()`, `all()`, loops, and attributes.
- Added web-table examples with reusable helper functions.
- Added `locator.filter()` example for selecting an element by text.
- Added pagination examples that search table records across pages with `do...while` loops.
- Added an OrangeHRM add-and-delete employee flow split into locators, Faker test data, and helper files (a step towards Page Object Model).
- Added a Flipkart search example that lists Nikon cameras across all result pages.
- Added dropdown examples: native `<select>` with `selectOption()`, custom dropdowns, and react-select style single, multi, creatable, and searchable dropdowns.
- Added a QA practice-form task covering radios, checkboxes, selects, file upload, and download.
- Added frame examples: a single iframe, a `<frameset>` with multiple frames, and nested iframes.
- Added a keyboard-events example that fills a whole form using only `page.keyboard` (`type()`, `Tab`, arrow keys, and `Space`).
- Added hover, context-click, and drag-and-drop examples, including both `locator.dragTo()` and low-level `page.mouse` movement.
- Added JavaScript alert, confirm, and prompt handling with `page.on('dialog')`.
- Added SVG examples for clicking SVG elements, reading SVG attributes, using SVG XPath with `name()`, and extracting map labels.
- Added an Applitools demo task with reusable utility functions for login, URL verification, table amount parsing, and total validation.
- Added shadow DOM examples: open shadow roots handled by normal locators, and closed shadow roots forced open with `page.addInitScript()`.
- Added file upload (single and multiple files with `path.join(__dirname, ...)`) and file download examples with `page.waitForEvent("download")`.
- Added a JavaScript coding task that counts character occurrences in a string.
- Added scrolling examples: `scrollIntoViewIfNeeded()`, `window.scrollBy()`/`scrollTo()` through `page.evaluate()`, and lazy-loaded list handling.
- Added an assertions cheat sheet covering locator, page, generic, soft, polling, and asymmetric assertions.
- Added test hooks (`beforeAll`, `afterAll`, `beforeEach`, `afterEach`), `test.step()`, and `test.describe.serial()`, with a hooks reference document.
- Added data-driven examples that import JSON directly, parse and write JSON with Node's `fs` module, and run login checks for multiple data rows.
- Added reusable typed data readers for CSV, YAML, and MySQL, including environment-based database configuration, parameterized SQL, and conditional suite skipping.
- Added an initial Page Object Model for OrangeHRM with typed `Page`/`Locator` fields, constructor-based locator initialization, reusable page actions, and page-class inheritance.
- Enabled screenshots, videos, and traces for every test run in `playwright.config.ts`.
- The notes file has two main sections:
  - **Notes**: Playwright concepts used in the current `.ts` files with explanations and examples.
  - **Interview Questions**: Playwright with JavaScript/TypeScript interview questions and answers.
- The notes file also includes an update reminder at the top so future additions to `tests/` should be reflected in both notes and interview questions.

## Topics Covered

The current test files cover:

- Playwright Test Runner basics using `@playwright/test`
- `test`, `expect`, `page`, and `browser` fixtures
- Browser, browser context, and page model
- Manual browser launch using `chromium`
- Navigation with `page.goto()`
- Navigation options like `timeout`, `referer`, `waitUntil: "load"`, and `waitUntil: "domcontentloaded"`
- Context options such as viewport, locale, timezone, geolocation, and permissions
- Mobile context simulation
- Role locators with `getByRole()`
- Test id locators with `getByTestId()`
- CSS locators using IDs, classes, attributes, and tags
- Chained and scoped locators
- Positional locators using `nth()`
- User actions such as `click()` and `fill()`
- Assertions such as `toHaveTitle()`, `toBeVisible()`, and `toContainText()`
- Regex-based assertions
- Hard waits with `waitForTimeout()` and better waiting strategies
- Cookie consent handling
- Test grouping with `test.describe()`
- Test annotations: `test.skip()`, `test.only()`, `test.fail()`, `test.fixme()`, and `test.slow()`
- Multi-user and multi-context testing patterns
- Session storage with `browserContext.storageState()`
- Reusing login state with `test.use({ storageState })`
- Environment variables with `dotenv`
- Custom reporter implementation using Playwright's reporter API
- Screenshots, videos, traces, and generated HTML reports
- Allure reporting with `allure-playwright`
- Handling multiple matching elements with `allInnerTexts()` and `all()`
- Reading element attributes with `getAttribute()`
- Web-table row traversal and reusable helper functions
- Narrowing locators with `filter({ hasText })`
- Pagination handling with `do...while` loops and Next-button checks
- Separating locators, test data, and helpers into their own files
- Dynamic test data with `@faker-js/faker`
- Typed helper return values and dynamic locator functions
- Confirmation dialogs, toast messages, and cleaning up created records
- `isVisible()`, `locator.waitFor()`, and `test.setTimeout()`
- Native dropdowns with `selectOption()`
- Custom dropdowns with `getByRole("option")`, `getByLabel()`, and `getByText({ exact })`
- Multi-select, creatable, and searchable dropdowns
- Keyboard actions with `page.keyboard.press()` (`Enter`, `Escape`)
- File upload with `setInputFiles()` and download links
- Debugging with `page.pause()`
- iFrames with `page.frameLocator()` and `locator.contentFrame()`
- `<frameset>` pages with multiple named frames
- Nested iframes and strict-mode handling with `.first()`
- Keyboard events with `page.keyboard.type()` and `page.keyboard.press()`
- Keyboard-only form navigation: `Tab` between fields, arrow keys for radio groups, and `Space` for checkboxes
- Hover actions with `locator.hover()`
- Right-click/context menu actions with `click({ button: "right" })`
- Drag and drop using `locator.dragTo()` and manual mouse actions with `page.mouse.move()`, `mouse.down()`, and `mouse.up()`
- JavaScript dialogs with `page.on("dialog")`, `dialog.accept()`, and prompt input
- SVG element automation with CSS, role locators, XPath `name()`, `getAttribute()`, and namespace-safe SVG locators
- Reusable utility functions with typed `Page` parameters and typed return values
- URL verification with `await expect(page).toHaveURL(...)`
- Parsing table values into numbers and validating calculated totals
- Shadow DOM: open shadow roots pierced by CSS and `getBy*` locators, and closed shadow roots patched open with `page.addInitScript()`
- Single and multiple file upload with `setInputFiles()` and project-relative paths
- File download with `page.waitForEvent("download")` and `download.saveAs()`
- Character-frequency counting with `for...of` (JavaScript interview task)
- Scrolling with `scrollIntoViewIfNeeded()` and `page.evaluate()` (`window.scrollBy()`, `window.scrollTo()`)
- Lazy-loading and infinite-scroll lists, bounded scroll loops, and `expect.poll()`
- Assertion reference: locator and page assertions, generic assertions, `.not`, custom messages, timeouts, `expect.soft()`, `expect.poll()`, `toPass()`, `expect.configure()`, asymmetric matchers, and `expect.extend()`
- `toBeEditable()` and `toHaveAttribute()` assertions
- Test hooks: `test.beforeAll()`, `test.afterAll()`, `test.beforeEach()`, and `test.afterEach()` with hook titles
- Grouping report steps with `test.step()`
- Serial execution with `test.describe.serial()`
- Data-driven testing with direct JSON imports and `JSON.parse()`/`JSON.stringify()`
- Reading and writing files with Node's `fs` and `path` modules
- Creating one test per CSV row at test-collection time
- Typed CSV and YAML readers with reusable row interfaces
- Asynchronous MySQL test data with `mysql2/promise`, `beforeAll()`, parameterized queries, and `finally` cleanup
- Conditional database-suite execution with `test.skip()` and environment variables
- Page Object Model classes with typed locators and reusable page actions
- TypeScript class inheritance with `extends` and `super()`
- Screenshot, video, and trace retention configured in `playwright.config.ts`

## Test Files

### Basics

- `tests/01_Basics/01_example.spec.ts`
- `tests/01_Basics/02_tta-check.spec.ts`
- `tests/01_Basics/03_sciensus.spec.ts`
- `tests/01_Basics/04_BCP.spec.ts`
- `tests/01_Basics/05_Basics.spec.ts`
- `tests/01_Basics/06_TestOptions.spec.ts`

### Test Annotations

- `tests/02_TestAnnotations/07_TestAnnotations.spec.ts`
- `tests/02_TestAnnotations/08_TestDescribe.spec.ts`

### Locator Commands

- `tests/03_LocatorCommands/09_LocatorCommand.spec.ts`
- `tests/03_LocatorCommands/10_BasicTest.spec.ts`
- `tests/03_LocatorCommands/11_hw_Login_validation.spec.ts`
- `tests/03_LocatorCommands/12_hw_errorValidation.spec.ts`
- `tests/03_LocatorCommands/PlaywrightLocators.md`

### Session Storage

- `tests/04_SessionStorage/13_SessionStorage.ts`
- `tests/04_SessionStorage/14_TestOrange.spec.ts`

### Reporter

- `tests/05_Reporter/15_TestOrange_CustomReport.spec.ts`
- `tests/05_Reporter/16_TestOrange_AllureReport.spec.ts`
- `utils/CustomReporter.ts`

### Multiple Elements

- `tests/06_MultipleElements/17_MultipleElements.spec.ts`
- `tests/06_MultipleElements/18_Diff_all_allInnerText_allTextContents.md`
- `tests/06_MultipleElements/19_Diff_textContent_innerText.md`

### Web Table

- `tests/07_WebTable/20_WebTable.spec.ts`
- `tests/07_WebTable/21_commonFunction.ts`
- `tests/07_WebTable/22_ChecktheRecord.spec.ts`
- `tests/07_WebTable/23_ClickUsingfilter.spec.ts`
- `tests/07_WebTable/24_Pagination.spec.ts`
- `tests/07_WebTable/25_OrangeTable.spec.ts`
  - `25_Locators.ts`: OrangeHRM locators
  - `25_DataProvider.ts`: Faker-generated employee data
  - `25_CommonFile.ts`: login, create employee, find and delete employee helpers
- `tests/07_WebTable/26_Flipkart.spec.ts`
  - `26_FlipkartLocators.ts`: static and index-based locators
  - `26_FlipkartCommonFile.ts`: open site, search, and list products across pages

### Dropdowns

- `tests/08_dropdowns/27_simpleDropdown.spec.ts`: native `<select>` with `selectOption()`
- `tests/08_dropdowns/28_customDropdown.spec.ts`: custom (div/button based) dropdowns
- `tests/08_dropdowns/29_AdvanceDropdown.spec.ts`: single, multi, creatable, and searchable dropdowns
- `tests/08_dropdowns/30_TASK_qaForm.spec.ts`: full practice form with file upload and download

### Frames and iFrames

- `tests/09_Frames_iFrames/31_SingleiFrame.spec.ts`: typing inside a single iframe
- `tests/09_Frames_iFrames/32_MultiFrameSet.spec.ts`: side, main, and footer frames in a `<frameset>`
- `tests/09_Frames_iFrames/33_NestediFrames.spec.ts`: three levels of nested iframes

### Keyboard Events

- `tests/10_KeyboardEvents/34_KeyboardEvenets.spec.ts`: fills a form using only keyboard typing, `Tab`, `ArrowLeft`, and `Space`

### Hover, Drag, Drop, and Context Click

- `tests/11_Hover_Drag_Drop/35_Hover_TestCase.spec.ts`: hover menu examples using XPath and test id locators
- `tests/11_Hover_Drag_Drop/36_Drag_and_Drop.spec.ts`: simple drag-and-drop using `locator.dragTo()`
- `tests/11_Hover_Drag_Drop/37_Advance_Drag_And_Drop.spec.ts`: advanced drag-and-drop using bounding boxes and manual mouse actions
- `tests/11_Hover_Drag_Drop/38_ContextClick.spec.ts`: right-click/context-menu handling and reading menu options

### JavaScript Alerts

- `tests/12_Alerts/39_JS_Alerts.spec.ts`: alert, confirm, and prompt handling with `page.on("dialog")`

### SVG

- `tests/13_svg/40_svg.spec.ts`: Flipkart search icon SVG click and product/price listing
- `tests/13_svg/41_svg_example.spec.ts`: SVG shape clicks, SVG bar clicks, radio selection, and SVG attribute reading
- `tests/13_svg/42_Real_svg_concept.spec.ts`: real SVG map handling with `path`, `text`, `tspan`, class parsing, and dynamic SVG XPath
- `tests/13_svg/43_Task_AppliTools.spec.ts`: Applitools demo table-total validation using utility helpers
- `tests/13_svg/43_Task_Utility.ts`: reusable functions for login, URL assertion, table amount calculation, and final total assertion

### Shadow DOM

- `tests/14_ShadowDOM/44_shadowExample.spec.ts`: filling fields inside an open shadow root with `getByTestId()` and `getByRole()`
- `tests/14_ShadowDOM/45_shadowDOM_Task.spec.ts`: SelectorsHub practice page, using `page.addInitScript()` to force closed shadow roots open

### File Upload and Download

- `tests/15_FileUpload_Download/46_FileUploaddownload.spec.ts`: single and multiple file upload with `setInputFiles()` and preview assertions
- `tests/15_FileUpload_Download/47_download.spec.ts`: download handling with `page.waitForEvent("download")` and `saveAs()`
- `tests/15_FileUpload_Download/48_Task.spec.ts`: JavaScript task that counts how often each character appears in a string
- `tests/15_FileUpload_Download/DummyFiles/`: `dummy.txt` and `MultiFile.txt` used by the upload tests

### Scroll to Element

- `tests/16_Scroll_ToElement/49_scroll.spec.ts`: four ways to scroll (to an element, by an offset, to the bottom, to the top)
- `tests/16_Scroll_ToElement/50_scroll_LazyLoad.spec.ts`: loads every item in a lazy list by scrolling until the item count stops changing

### Assertions

- `tests/17_Assertions/Assertions_CheatSheet.md`: built-in assertions grouped into mostly used and less used, with examples

### Test Hooks

- `tests/18_TestHooks/51_TestStep.spec.ts`: OrangeHRM login-page checks using all four hooks, `test.step()`, and `test.describe.serial()`
- `tests/18_TestHooks/TestHook_Brief.md`: hook reference covering execution order, scope, `testInfo`, retries, serial mode, timeouts, and hooks vs fixtures

### Data-Driven Testing

- `tests/19_DataDriven/01_ReadingJson/52_datadriven.spec.ts`: imports nested JSON data and reads object/array values
- `tests/19_DataDriven/02_TestingUsingJSON/53_TestinLogin.spec.ts`: valid and invalid OrangeHRM login tests driven by JSON
- `tests/19_DataDriven/54_JSONToJSO.spec.ts`: compares direct JSON import with `fs.readFileSync()` and `JSON.parse()`
- `tests/19_DataDriven/55_WritingDataToJsonFile.spec.ts`: serializes a JavaScript object with `JSON.stringify()` and writes JSON to disk
- `tests/19_DataDriven/56_RunningTestForMulpleData.spec.ts`: loops through multiple JSON login records
- `tests/19_DataDriven/57_TestUsingDB.spec.ts`: loads active login rows asynchronously from MySQL in `beforeAll()`
- `tests/19_DataDriven/58_TestUsingcsv.spec.ts`: generates a separate Playwright test for each CSV row
- `utils/csvReader.ts`: synchronous CSV-to-object reader used during test collection
- `utils/yamlReader.ts`: generic typed YAML-list reader and shared `LoginRow` interface
- `utils/dbReader.ts`: typed MySQL connection, query, row-mapping, and configuration helpers

### Page Object Model

- `tests/20_POM/59_VerifyLogin.spec.ts`: verifies the OrangeHRM login page and successful login through `LoginPage`
- `tests/20_POM/Pages/LoginPage.ts`: OrangeHRM login locators and reusable navigation, login, and verification actions
- `tests/20_POM/Pages/DashboardPage.ts`: shared dashboard locator inherited by `LoginPage`

## Playwright Notes

Read [Notes/PlaywrightNotes.md](Notes/PlaywrightNotes.md) before interview preparation or revision. It is designed for Playwright with JavaScript/TypeScript interview preparation for a QA automation profile with strong testing experience.

Whenever new `.ts` files are added under `tests/`, update:

- The relevant topic explanation in the **Notes** section.
- The related questions and answers in the **Interview Questions** section.
- This README if new folders, files, or major concepts are added.

## Setup

Install project dependencies:

```bash
npm install
```

Install Playwright browsers:

```bash
npx playwright install
```

If starting a new Playwright project from scratch, use:

```bash
npm init playwright@latest
```

## Running Tests

Run all tests:

```bash
npx playwright test
```

Run a specific test file:

```bash
npx playwright test tests/01_Basics/03_sciensus.spec.ts
```

Run the OrangeHRM session-storage test:

```bash
npx playwright test tests/04_SessionStorage/14_TestOrange.spec.ts --workers=1
```

`14_TestOrange.spec.ts` imports `saveSession()` from `13_SessionStorage.ts`, creates `user-session.json`, and then uses that saved state with `test.use({ storageState: "./user-session.json" })`.

Run the custom reporter example:

```bash
npx playwright test tests/05_Reporter/15_TestOrange_CustomReport.spec.ts --workers=1
```

The custom report is generated under `custom-report/`.

Run the Allure reporter example:

```bash
npx playwright test tests/05_Reporter/16_TestOrange_AllureReport.spec.ts --workers=1
npx allure generate allure-results --clean -o allure-report
npx allure open allure-report
```

Run the OrangeHRM add-and-delete employee flow (needs `USERNAME` and `PASSWORD` in `.env`):

```bash
npx playwright test tests/07_WebTable/25_OrangeTable.spec.ts --workers=1
```

Run the Flipkart search example:

```bash
npx playwright test tests/07_WebTable/26_Flipkart.spec.ts
```

This runs against the live Flipkart site, so results and layout can change and the test may be flaky.

Run the dropdown, frame, keyboard, mouse, alert, and SVG examples:

```bash
npx playwright test tests/08_dropdowns
npx playwright test tests/09_Frames_iFrames
npx playwright test tests/10_KeyboardEvents
npx playwright test tests/11_Hover_Drag_Drop
npx playwright test tests/12_Alerts
npx playwright test tests/13_svg
```

Some dropdown, keyboard-events, hover, and drag-and-drop files call `page.pause()`, which opens the Playwright Inspector in headed mode; press Resume to continue. `30_TASK_qaForm.spec.ts` uploads a file from a local absolute path, so update that path before running it on another machine.

Run only the Applitools utility-task example:

```bash
npx playwright test tests/13_svg/43_Task_AppliTools.spec.ts
```

Run the shadow DOM, file upload/download, scroll, and test-hook examples:

```bash
npx playwright test tests/14_ShadowDOM
npx playwright test tests/15_FileUpload_Download
npx playwright test tests/16_Scroll_ToElement
npx playwright test tests/18_TestHooks
```

`47_download.spec.ts` saves the downloaded file to a local absolute path, so update that path before running it on another machine. `tests/17_Assertions` contains only a reference document, so there is nothing to run there.

Run the file-based data-driven examples:

```bash
npx playwright test tests/19_DataDriven --grep-invert "DDT MySQL"
```

Run the MySQL example after providing `MYSQL_HOST` and, when needed, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, and `MYSQL_DATABASE`:

```bash
npx playwright test tests/19_DataDriven/57_TestUsingDB.spec.ts
```

The database suite skips itself when `MYSQL_HOST` is not configured.

Run the Page Object Model login tests (uses `USERNAME` and `PASSWORD` from `.env`):

```bash
npx playwright test tests/20_POM/59_VerifyLogin.spec.ts
```

Because `screenshot`, `video`, and `trace` are all set to `"on"`, every executed test retains these artifacts and can consume significant disk space.

Run tests from a specific folder:

```bash
npx playwright test tests/03_LocatorCommands
```

Run tests matching a title or describe block:

```bash
npx playwright test -g "Login Page Tests"
```

Run tests in headed mode:

```bash
npx playwright test --headed
```

Open the HTML report:

```bash
npx playwright show-report
```

## Current Playwright Configuration

The project uses [playwright.config.ts](playwright.config.ts) with these key settings:

- Test directory: `./tests`
- Parallel execution: enabled with `fullyParallel: true`
- CI safety: `forbidOnly` is enabled on CI
- CI retries: `2`
- Reporters: `line`, `allure-playwright`, and `./utils/CustomReporter.ts`
- Trace: `on-first-retry`
- Browser project: Chromium with `Desktop Chrome`
- Viewport: `1920 x 1080`
- Current config runs with `headless: false`

## Reports and Artifacts

The project can generate several report/artifact types:

- Playwright output artifacts under `test-results/`
- Custom HTML reports under `custom-report/`
- Allure raw results under `allure-results/`
- Allure HTML report under `allure-report/` after generation

For screenshots, videos, and traces on every run, configure these in `playwright.config.ts`:

```ts
use: {
  screenshot: 'on',
  video: 'on',
  trace: 'on',
}
```

For normal debugging, `trace: 'on-first-retry'` is a lighter default.

## Codegen

Playwright Codegen records browser actions and generates test code.

```bash
npx playwright codegen <url>
```

Example:

```bash
npx playwright codegen https://www.sciensus.com/
```

After running the command, a browser window opens. Perform the actions you want to test, and Playwright generates locator-based test code that can be used in a spec file.

## Recommended Learning Flow

1. Start with files under `tests/01_Basics`.
2. Read `Notes/PlaywrightNotes.md` alongside the test examples.
3. Practice annotations from `tests/02_TestAnnotations`.
4. Practice locator strategies from `tests/03_LocatorCommands`.
5. Learn session reuse from `tests/04_SessionStorage`.
6. Review custom and Allure reports from `tests/05_Reporter`.
7. Practice list handling from `tests/06_MultipleElements`.
8. Practice web-table handling, filters, and pagination from `tests/07_WebTable` (files 20–24).
9. Study the locator/data/helper file split in the OrangeHRM (25) and Flipkart (26) examples.
10. Practice native, custom, and advanced dropdowns from `tests/08_dropdowns`.
11. Practice single, frameset, and nested frames from `tests/09_Frames_iFrames`.
12. Practice keyboard-only form filling from `tests/10_KeyboardEvents`.
13. Practice hover, context-click, and drag-and-drop from `tests/11_Hover_Drag_Drop`.
14. Practice JavaScript alert, confirm, and prompt handling from `tests/12_Alerts`.
15. Practice SVG locators and reusable helper utilities from `tests/13_svg`.
16. Practice open and closed shadow DOM handling from `tests/14_ShadowDOM`.
17. Practice file upload and download from `tests/15_FileUpload_Download`.
18. Practice scrolling and lazy-loaded lists from `tests/16_Scroll_ToElement`.
19. Read the assertions cheat sheet in `tests/17_Assertions`.
20. Learn hooks, `test.step()`, and serial mode from `tests/18_TestHooks`.
21. Revise the **Interview Questions** section before Playwright interviews.


Testing area in t1
Testing area in t2
I am t1. I am king.

I am t1. I am king.

I am t1. I am king.

I am t1. I am king.
