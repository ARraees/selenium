# Changelog

## 0.1.0

- Establish a Lucy 2.1.0 Pure-Lucy package layout for the `selenium` package.
- Add a project-root `lucy.toml` for project-local package discovery.
- Expose the public API through `packages/selenium/src/init.lucy`.
- Implement a W3C WebDriver HTTP transport (`Transport`) over the standard
  `http` module with Selenium-style error categories.
- Add `WebDriver` with `chrome`, `firefox`, `edge`, and `remote` entry points.
- Add `WebElement`, `Alert`, `Service`, and browser `Options` builders.
- Add `WebDriverWait` and `expected_conditions` helpers (also exported as `EC`).
- Export `By`, `Keys`, and Selenium-style namespace aliases (`webdriver`, `EC`).
- Normalize `By.ID`, `By.NAME`, `By.CLASS_NAME`, and `By.TAG_NAME` to CSS
  selectors client-side, as Selenium for Python does, so real W3C drivers
  accept them (`locator.lucy`).
- Match Selenium's `get_attribute` fallback to the DOM property when the
  attribute value is not a string (for example `get_attribute("value")` on a
  typed input).
- Add a pure-Lucy W3C WebDriver mock driver under `tests/mock_driver.lucy`.
- Add a regression test suite, usage example, API reference, and compatibility
  notes.
- Add `tests/real_browser_smoke.lucy`, verified end to end against real
  headless Chrome 159 with chromedriver 159.
