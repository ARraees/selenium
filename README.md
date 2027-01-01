# selenium

**selenium** is a pure-Lucy WebDriver client package for **Lucy 2.1.0**, modeled
after [Selenium for Python](https://selenium-python.readthedocs.io/).

It drives Chrome, Firefox, Edge, or any W3C WebDriver endpoint (a local driver
binary, a Selenium Grid, or a custom driver server) with Selenium-style APIs:
browser sessions, navigation, element lookup and interaction, windows and
frames, alerts, cookies, screenshots, script execution, timeouts, and explicit
waits with expected conditions.

## Requirements

- Lucy **2.1.0**
- No native extension or third-party runtime dependency

A real browser session also needs the matching WebDriver binary
(`chromedriver`, `geckodriver`, or `msedgedriver`) on `PATH`, or its path passed
explicitly to `Service`. The regression suite does **not** need a browser: it
runs against a pure-Lucy W3C WebDriver mock (`tests/mock_driver.lucy`).

## Project layout

```text
selenium/
├── lucy.toml
├── packages/
│   └── selenium/
│       ├── lucy.toml
│       └── src/
│           ├── init.lucy          # public API re-exports
│           ├── transport.lucy     # W3C WebDriver HTTP transport + error mapping
│           ├── webdriver.lucy     # WebDriver session controller
│           ├── element.lucy       # WebElement
│           ├── alert.lucy         # Alert (JavaScript dialogs)
│           ├── options.lucy       # Options, ChromeOptions, FirefoxOptions, EdgeOptions
│           ├── service.lucy       # driver binary discovery, start, and stop
│           ├── wait.lucy          # WebDriverWait
│           ├── conditions.lucy    # expected conditions (EC)
│           ├── locator.lucy       # By -> W3C strategy normalization
│           ├── by.lucy            # By locator constants
│           └── keys.lucy          # Keys constants
├── tests/
│   ├── mock_driver.lucy           # pure-Lucy W3C WebDriver mock
│   ├── test_selenium.lucy         # regression suite (no browser needed)
│   └── real_browser_smoke.lucy    # optional smoke test against real Chrome
├── examples/
│   └── basic_usage.lucy
└── docs/
    ├── API.md
    └── LUCY_2.1.0_COMPATIBILITY.md
```

The package entry point is `packages/selenium/src/init.lucy`. It selectively
imports the public API from sibling source modules. The runtime resolves
those imports relative to the entry file.

## Run the tests

From the repository root:

```bash
lucy tests/test_selenium.lucy
```

The suite starts `tests/mock_driver.lucy` on port `9600` (detached), runs all
checks against it through the real HTTP transport, and shuts the mock down
afterwards. No browser, chromedriver, or Python is required. If `lucy` is not
on `PATH`, set `LUCY_BIN` to the full path of the `lucy` executable.

### Optional real-browser smoke test

`tests/real_browser_smoke.lucy` drives a real headless Chrome through
`WebDriver.chrome(...)` and `Service.chromedriver(...)` end to end (session
creation, navigation, element lookup, typing, clicking, explicit waits,
scripts, windows, screenshots, and clean driver shutdown). It needs Chrome and
a matching `chromedriver`:

```bash
lucy tests/real_browser_smoke.lucy [path-to-chromedriver] [path-to-chrome]
```

Without arguments `chromedriver` is looked up on `PATH`. The test page is a
`data:` URL, so it does not need network access.

## Use selenium

```lucy
import selenium
from selenium import By, Keys, WebDriver, WebDriverWait, EC, ChromeOptions

let options = ChromeOptions.new().headless().window_size(1280, 800)
let driver = WebDriver.chrome(options)

driver.get("https://example.com")
println driver.title()

let wait = WebDriverWait.new(driver, 10, 0.25)
let search = wait.until(EC.presence_of_element_located(By.NAME, "q"))
search.send_keys("Lucy language" + Keys.ENTER)

println driver.current_url()
let heading = driver.find_element(By.TAG_NAME, "h1")
println heading.text()

driver.save_screenshot("example.png")
driver.quit()
```

Connecting to an already-running driver or a Selenium Grid node:

```lucy
from selenium import By, WebDriver, ChromeOptions

let driver = WebDriver.remote("http://127.0.0.1:9515", ChromeOptions.new().headless())
driver.get("https://example.com")
println driver.find_element(By.TAG_NAME, "h1").text()
driver.quit()
```

Handling Selenium-style errors by category:

```lucy
from selenium import By

try {
    driver.find_element(By.ID, "does-not-exist").click()
} catch NoSuchElementException as error {
    println "Not found: $error"
} catch Exception as error {
    println "Other WebDriver failure: $error"
}
```

## Public API

| Category | Public names |
|---|---|
| Session | `WebDriver` (`chrome`, `firefox`, `edge`, `remote`), `Service` (`chromedriver`, `geckodriver`, `edgedriver`) |
| Options | `Options`, `ChromeOptions`, `FirefoxOptions`, `EdgeOptions` |
| Elements | `WebElement`, `By` |
| Dialogs | `Alert` |
| Keys | `Keys` |
| Waits | `WebDriverWait`, `EC` (expected conditions), condition functions |
| Low level | `Transport` |
| Namespace aliases | `selenium.webdriver`, `selenium.EC` |

See [`docs/API.md`](docs/API.md) for methods, signatures, and behavior.

## Design notes and limitations

- Every WebDriver command is JSON over HTTP. `Transport.request()` sends the
  command, decodes the response `value`, and raises tagged Lucy exceptions for
  non-2xx responses.
- Error categories follow Selenium's class names, so `catch NoSuchElementException`,
  `catch StaleElementReferenceException`, `catch ElementNotInteractableException`,
  `catch ElementClickInterceptedException`, `catch NoSuchWindowException`,
  `catch NoSuchFrameException`, `catch NoAlertPresentException`,
  `catch NoSuchCookieException`, `catch InvalidSelectorException`,
  `catch InvalidArgumentException`, `catch InvalidSessionIdException`,
  `catch SessionNotCreatedException`, `catch JavascriptException`,
  `catch TimeoutException`, and `catch WebDriverException` (base/unknown)
  all work. Lucy has no custom exception class hierarchy, so the category is
  the leading label of the exception message.
- `By` and `Keys` are plain maps of constants: use `By.ID`, `By.CSS_SELECTOR`,
  `Keys.ENTER`, `Keys.CONTROL`, and so on.
- `By.ID`, `By.NAME`, `By.CLASS_NAME`, and `By.TAG_NAME` are translated to
  equivalent CSS selectors (`[id="..."]`, `[name="..."]`, `.class`, `tag`)
  before reaching the driver. W3C WebDriver only standardizes CSS, XPath, and
  link-text strategies, and real drivers such as chromedriver reject `id` and
  `name` with `invalid argument: invalid locator`. Selenium for Python performs
  the same translation client-side; `locator.lucy` mirrors it.
- `send_keys(*values)` concatenates all arguments (strings and `Keys`
  constants) before sending them to the element.
- `get_attribute(name)` returns the attribute value when it is a string;
  otherwise it falls back to the live DOM property of the same name and then
  returns `nil` when absent. This mirrors Selenium for Python and makes
  `get_attribute("value")` on a text input reflect what was typed.
  `get_property(name)` returns the raw property value (it may be non-string).
- `Element.screenshot(path)` and `WebDriver.save_screenshot(path)` write PNG
  bytes to disk with `fs.write`.
- `WebDriver.close()` closes the current window and returns the remaining
  window handles. `WebDriver.quit()` deletes the session and stops a driver
  started by the attached `Service`.
- `WebDriverWait` accepts conditions as functions `(driver) -> value | false`.
  Expected conditions from `EC` ignore transient WebDriver errors while polling
  and raise `TimeoutException` when the timeout elapses.
- `Service.start()` reuses a driver that is already answering `GET /status` on
  the configured port and only stops drivers it started itself.
- Not implemented yet: ActionChains/pointer actions builder, `Select` helper,
  file-upload convenience (send a path to a file input with `send_keys`),
  shadow DOM helpers, print page, and CDP/DevTools integration. Arbitrary
  protocol commands remain reachable through `driver.transport.request(...)`.
- Options cover common arguments, preferences, extensions, binary path,
  experimental vendor options, and top-level capabilities; they are not an
  exhaustive mirror of every browser-specific flag.
- The bundled mock driver is a protocol-level fake for tests, not a browser
  engine or headless renderer.

## Package discovery

Lucy 2.1.0 discovers project-local packages when a source file is executed
inside a directory tree containing the root `lucy.toml`. The root project's
`packages/` directory is added to module lookup. The package is imported as:

```lucy
import selenium
```

The package manifest is included at `packages/selenium/lucy.toml`. As described
in the Lucy 2.1.0 package documentation, the runtime's package discovery
relies on the project tree and `src/init.lucy`; the manifest is metadata, not a
fully enforced package-manager schema.

## License

GPL-3.0-only. See [`LICENSE`](LICENSE).
