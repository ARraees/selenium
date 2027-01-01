# selenium API Reference

All names in this document are exported by `import selenium` unless noted
otherwise. Names can also be imported selectively:

```lucy
from selenium import By, Keys, WebDriver, WebElement, Alert
from selenium import WebDriverWait, EC, ChromeOptions, Service, Transport
```

`selenium.webdriver` is a namespace map with `WebDriver`, `ChromeOptions`,
`FirefoxOptions`, `EdgeOptions`, and `Service`. `EC` is a map of the expected
condition factories listed below.

## Quick start

```lucy
import selenium
from selenium import By, Keys, WebDriver, WebDriverWait, EC, ChromeOptions

let options = ChromeOptions.new().headless().window_size(1280, 800)
let driver = WebDriver.chrome(options)
driver.get("https://example.com")
println driver.title()

let wait = WebDriverWait.new(driver, 10, 0.25)
let element = wait.until(EC.element_to_be_clickable(By.TAG_NAME, "a"))
element.click()
driver.quit()
```

## Locators: `By`

`By` is a map of locator strategy strings matching Selenium for Python:

| Constant | Value |
|---|---|
| `By.ID` | `"id"` |
| `By.XPATH` | `"xpath"` |
| `By.LINK_TEXT` | `"link text"` |
| `By.PARTIAL_LINK_TEXT` | `"partial link text"` |
| `By.NAME` | `"name"` |
| `By.TAG_NAME` | `"tag name"` |
| `By.CLASS_NAME` | `"class name"` |
| `By.CSS_SELECTOR` | `"css selector"` |

Every `find_element(by, value)` / `find_elements(by, value)` call takes the
strategy first and the selector second.

W3C WebDriver only standardizes `css selector`, `xpath`, `link text`,
`partial link text`, and `tag name`. Real drivers reject `id` and `name` with
`invalid argument: invalid locator`. Like Selenium for Python, selenium
normalizes `By.ID` to `[id="..."]`, `By.NAME` to `[name="..."]`,
`By.CLASS_NAME` to `.class`, and `By.TAG_NAME` to the tag name as a CSS
selector before sending the command (`locator.lucy`). This applies to both
`WebDriver` and `WebElement` lookups.

## Keys: `Keys`

`Keys` is a map of WebDriver special-key constants (Unicode private-use code
points `U+E000`-`U+E052`) matching Selenium for Python, including aliases:

- Editing/navigation: `NULL`, `CANCEL`, `HELP`, `BACKSPACE`/`BACK_SPACE`,
  `TAB`, `CLEAR`, `RETURN`, `ENTER`, `ESCAPE`, `SPACE`.
- Modifiers: `SHIFT`/`LEFT_SHIFT`, `CONTROL`/`LEFT_CONTROL`,
  `ALT`/`LEFT_ALT`, `META`/`COMMAND`, `RIGHT_SHIFT`, `RIGHT_CONTROL`,
  `RIGHT_ALT`.
- Navigation keys: `PAGE_UP`, `PAGE_DOWN`, `END`, `HOME`,
  `LEFT`/`ARROW_LEFT`, `UP`/`ARROW_UP`, `RIGHT`/`ARROW_RIGHT`,
  `DOWN`/`ARROW_DOWN`, `INSERT`, `DELETE`.
- Numpad and punctuation: `SEMICOLON`, `EQUALS`, `NUMPAD0`-`NUMPAD9`,
  `MULTIPLY`, `ADD`, `SEPARATOR`, `SUBTRACT`, `DECIMAL`, `DIVIDE`.
- Function keys: `F1`-`F12`. Also `PAUSE`, `ZENKAKU_HANKAKU`.

```lucy
element.send_keys("hello" + Keys.ENTER)
element.send_keys(Keys.CONTROL, "a")
```

## `WebDriver`

### Creating a session

| Factory | Behavior |
|---|---|
| `WebDriver.chrome(options = nil, service = nil)` | Starts `chromedriver` (or reuses a driver already answering on its port) and creates a Chrome session. |
| `WebDriver.firefox(options = nil, service = nil)` | Starts `geckodriver` and creates a Firefox session. |
| `WebDriver.edge(options = nil, service = nil)` | Starts `msedgedriver` and creates an Edge session. |
| `WebDriver.remote(command_executor = "http://127.0.0.1:4444", options = nil)` | Connects to an existing WebDriver endpoint. `options` may be an options object or a capabilities map. |

`options` defaults to that browser's `Options` class; `service` defaults to the
matching `Service` factory. If session creation fails, a driver started by the
service is stopped again and the original error is re-raised.

`WebDriver.new(driver_url = "http://127.0.0.1:9515", capabilities = {}, service = nil)`
creates a session directly with `{capabilities: {alwaysMatch: ..., firstMatch: [{}]}}`.

Fields: `driver_url`, `session_id`, `capabilities`, `service`, `transport`.

### Navigation

| Method | Description |
|---|---|
| `get(url)` | Opens the URL in the current browsing context. |
| `title()` | Returns the current page title. |
| `current_url()` | Returns the current URL. |
| `page_source()` | Returns the serialized DOM source. |
| `refresh()` | Reloads the current page. |
| `back()` / `forward()` | Navigates history. |

### Finding elements

| Method | Description |
|---|---|
| `find_element(by, value)` | Returns the first matching `WebElement` or raises `NoSuchElementException`. |
| `find_elements(by, value)` | Returns an array of matching elements (possibly empty). |

### Scripts

| Method | Description |
|---|---|
| `execute_script(script, *args)` | Executes synchronous JavaScript; arguments are available as `arguments`; returns the script result. |
| `execute_async_script(script, *args)` | Executes asynchronous JavaScript (the script receives a callback as its last argument). |

### Timeouts

| Method | Description |
|---|---|
| `implicitly_wait(seconds)` | Sets the implicit wait for element lookup. |
| `set_page_load_timeout(seconds)` | Sets the page load timeout. |
| `set_script_timeout(seconds)` | Sets the script timeout. |

Values are sent in milliseconds, like Selenium for Python.

### Windows and frames

| Method | Description |
|---|---|
| `current_window_handle()` | Returns the active window handle. |
| `window_handles()` | Returns all window handles. |
| `switch_to_window(handle)` | Switches to a window; raises `NoSuchWindowException` for unknown handles. |
| `new_window(kind = "tab")` | Opens a tab or window; returns `{"handle": ..., "type": ...}`. |
| `close()` | Closes the current window/tab and returns the remaining handles. |
| `maximize_window()`, `minimize_window()`, `fullscreen_window()` | Window state shortcuts. |
| `get_window_rect()` | Returns `{"x", "y", "width", "height"}`. |
| `set_window_rect(x = nil, y = nil, width = nil, height = nil)` | Updates the given fields and returns the new rect. |
| `get_window_size()` / `set_window_size(width, height)` | Size helpers. |
| `get_window_position()` / `set_window_position(x, y)` | Position helpers. |
| `switch_to_frame(frame)` | `frame` may be a `WebElement`, an element id string, a map with `"id"`, or a zero-based index. |
| `switch_to_parent_frame()` | Moves to the parent frame. |
| `switch_to_default_content()` | Leaves all frames. |
| `switch_to_alert()` | Returns an `Alert` handle for the open dialog. |

### Cookies

| Method | Description |
|---|---|
| `get_cookies()` | Returns all cookies as an array of maps. |
| `get_cookie(name)` | Returns one cookie map or raises `NoSuchCookieException`. |
| `add_cookie(cookie)` | Adds `{"name": ..., "value": ..., ...}`. |
| `delete_cookie(name)` / `delete_all_cookies()` | Removes cookies. |

### Screenshots

| Method | Description |
|---|---|
| `screenshot_as_base64()` | Returns the viewport screenshot as base64. |
| `save_screenshot(path)` | Decodes the screenshot and writes PNG bytes with `fs.write`; returns `true`. |

### Lifecycle

| Method | Description |
|---|---|
| `quit()` | Deletes the session and stops a driver started by the attached `Service`. Re-raises a session-deletion failure after cleanup. |
| `to_string()` | Diagnostic representation. |

## `WebElement`

Returned by `find_element` and `find_elements`. Fields: `id`, `transport`.

| Method | Description |
|---|---|
| `click()` | Clicks the element. |
| `clear()` | Clears an editable element. |
| `send_keys(*values)` | Concatenates all arguments and sends them as keystrokes (`Keys` constants allowed). |
| `submit()` | Submits the enclosing form. |
| `text()` | Visible text. |
| `tag_name()` | Tag name. |
| `get_attribute(name)` | String attribute value; when the driver returns a non-string value it falls back to the DOM property of the same name, so `"value"` reflects the live value typed into an input. Returns `nil` when absent. |
| `get_dom_attribute(name)` | DOM attribute value as a string, or `nil` when absent. |
| `get_property(name)` | Raw JavaScript property value (string, number, boolean, or `nil`). |
| `is_displayed()` / `is_enabled()` / `is_selected()` | Boolean element state. |
| `location()` | `{"x", "y"}`. |
| `size()` | `{"width", "height"}`. |
| `rect()` | `{"x", "y", "width", "height"}`. |
| `value_of_css_property(name)` | Computed CSS value. |
| `screenshot_as_base64()` / `screenshot(path)` | Element screenshot. |
| `find_element(by, value)` / `find_elements(by, value)` | Scoped descendant lookup. |
| `to_string()` | Diagnostic representation. |

## `Alert`

| Method | Description |
|---|---|
| `text()` | Dialog message; raises `NoAlertPresentException` when no dialog is open. |
| `send_keys(value)` | Types text into a prompt dialog. |
| `accept()` / `dismiss()` | Confirms or cancels the dialog. |

## `Options`

Base class: `Options.new(browser)`; subclasses `ChromeOptions.new()` (browser
`"chrome"`), `FirefoxOptions.new()` (`"firefox"`), `EdgeOptions.new()`
(`"msedge"`). All builder methods return `self` for chaining.

| Method | Description |
|---|---|
| `add_argument(argument)` | Adds a command-line switch (e.g. `"--headless=new"`, `"-headless"`). |
| `add_preference(name, value)` | Adds a browser preference. |
| `add_extension(encoded)` | Adds a base64-encoded extension. |
| `add_experimental_option(name, value)` | Adds a vendor option inside the browser's options object. |
| `set_binary(path)` | Sets an explicit browser binary path. |
| `set_capability(name, value)` | Sets a top-level capability. |
| `headless()` | Adds `--headless=new` (Chrome/Edge) or `-headless` (Firefox). |
| `window_size(width, height)` | Adds `--window-size=W,H` (Chrome/Edge) or `--width`/`--height` (Firefox). |
| `to_capabilities()` | Builds the capabilities map (`browserName`, top-level capabilities, and vendor options under `goog:chromeOptions` / `ms:edgeOptions` / `moz:firefoxOptions`). |
| `options_key()` | Returns the vendor options key for the browser. |

Vendor options are omitted when no arguments, preferences, extensions,
binary, or experimental options were set.

## `Service`

| Factory | Default binary | Default port |
|---|---|---|
| `Service.chromedriver(path = "", port = 9515)` | `chromedriver` | 9515 |
| `Service.geckodriver(path = "", port = 4444)` | `geckodriver` | 4444 |
| `Service.edgedriver(path = "", port = 9515)` | `msedgedriver` | 9515 |

`Service.new(binary = "chromedriver", path = "", port = 9515, args = [])` is
the generic constructor.

| Method | Description |
|---|---|
| `url()` | `http://127.0.0.1:<port>`. |
| `executable()` | Resolves `path` (must exist) or looks the binary up on `PATH`; raises `WebDriverException` when missing. |
| `arguments()` | Driver command-line arguments (`--port=<port>` for Chrome/Edge, `--port <port>` for geckodriver, plus custom args). |
| `is_running()` | True when `GET /status` succeeds. |
| `start(timeout_ms = 15000)` | Starts the driver unless it is already answering, then polls until ready; raises `WebDriverException` on timeout. |
| `stop()` | Stops a driver started by this service (never an externally started one). |
| `to_string()` | Diagnostic representation. |

## `WebDriverWait` and expected conditions

`WebDriverWait.new(driver, timeout = 10, poll_frequency = 0.5)` polls
`condition(driver)` every `poll_frequency` seconds until `timeout` seconds
elapse. Exceptions raised by the condition are recorded and polling continues.

| Method | Description |
|---|---|
| `until(condition, message = "")` | Returns the first truthy condition result; raises `TimeoutException` otherwise. |
| `until_not(condition, message = "")` | Returns the first falsy condition result; raises `TimeoutException` otherwise. |

Each factory in `conditions` is exported at the top level and in `EC`. Every
condition returns a callable `(driver) -> value | false`:

| Condition | Success value |
|---|---|
| `title_is(title)` | `true` when the title matches exactly. |
| `title_contains(partial)` | `true` when the title contains `partial`. |
| `url_to_be(url)` | `true` when the current URL matches exactly. |
| `url_contains(partial)` | `true` when the current URL contains `partial`. |
| `url_matches(pattern)` | `true` when the URL matches the regular expression. |
| `presence_of_element_located(by, value)` | The element. |
| `presence_of_all_elements_located(by, value)` | The non-empty array of elements. |
| `visibility_of_element_located(by, value)` | The element when displayed. |
| `visibility_of(element)` | The element when displayed. |
| `visibility_of_all_elements_located(by, value)` | All elements when every one is displayed. |
| `invisibility_of_element_located(by, value)` | `true` when the element is absent or hidden. |
| `element_to_be_clickable(by, value)` | The element when displayed and enabled. |
| `text_to_be_present_in_element(by, value, expected_text)` | `true` when the element text contains `expected_text`. |
| `element_to_be_selected(element)` | The element when selected. |
| `element_located_to_be_selected(by, value)` | The element when selected. |
| `staleness_of(element)` | `true` once the element reference is stale. |
| `alert_is_present()` | The `Alert` when a dialog is open. |

```lucy
let wait = WebDriverWait.new(driver, 10, 0.25)
let button = wait.until(EC.element_to_be_clickable(By.ID, "submit"))
button.click()
wait.until(EC.title_contains("Dashboard"))
```

## `Transport`

Low-level access to the WebDriver protocol. Most users do not need it directly,
but it is useful for commands not wrapped by `WebDriver`:

```lucy
let value = driver.transport.session("POST", "/actions", {"actions": []})
let status = driver.transport.request("GET", "/status")
```

| Method | Description |
|---|---|
| `Transport.new(driver_url, session_id = "")` | Creates a transport bound to a driver endpoint. |
| `request(method, path, body = nil)` | Sends a JSON command to `driver_url + path`, returns the decoded `value`, and raises a mapped exception on non-2xx responses or transport failures. |
| `session(method, suffix, body = nil)` | Sends a command to `/session/{session_id}{suffix}`. |
| `Transport.element_id(value)` | Extracts a W3C element id from a response value. |

Fields: `driver_url`, `session_id`.

## Exception categories

Exceptions are raised as tagged Lucy exceptions whose leading label is the
Selenium-style class name. Catch a specific category, or `Exception` for all:

| Category | Typical cause |
|---|---|
| `NoSuchElementException` | Element lookup found nothing. |
| `StaleElementReferenceException` | Element belongs to a previous page. |
| `ElementNotInteractableException` | Element hidden or disabled. |
| `ElementClickInterceptedException` | Click blocked by another element. |
| `InvalidElementStateException` | Element state does not allow the command. |
| `NoSuchWindowException` | Unknown or closed window handle. |
| `NoSuchFrameException` | Frame target does not exist. |
| `NoAlertPresentException` | Dialog command without an open dialog. |
| `UnexpectedAlertPresentException` | Dialog blocked a command. |
| `NoSuchCookieException` | Cookie name not found. |
| `InvalidArgumentException` | Malformed command arguments. |
| `InvalidSelectorException` | Unsupported or invalid selector. |
| `InvalidSessionIdException` | Session closed or unknown. |
| `SessionNotCreatedException` | Driver refused to create a session. |
| `TimeoutException` | `WebDriverWait` or a WebDriver timeout elapsed. |
| `ScriptTimeoutException` | Script exceeded its timeout. |
| `JavascriptException` | Script raised an error. |
| `MoveTargetOutOfBoundsException` | Pointer target outside the viewport. |
| `UnknownCommandException` / `UnknownMethodException` | Driver does not implement the command. |
| `UnsupportedOperationException` | Command unsupported for the target. |
| `WebDriverException` | Base/unknown error, including connection failures and missing driver binaries. |

```lucy
try {
    driver.find_element(By.ID, "missing")
} catch NoSuchElementException as error {
    println "missing element: $error"
}
```

## Bundled mock driver

`tests/mock_driver.lucy` is a pure-Lucy W3C WebDriver server used by the
regression suite. Start it manually with:

```bash
lucy tests/mock_driver.lucy 9600
```

It serves three scripted pages (`/login`, `/dashboard`, `/forgot`) and
implements sessions, navigation and history, element lookup and interaction
(id, name, tag name, class name, link text, partial link text, CSS selectors
including `#id`, `.class`, `tag#id`, `tag.class`, `tag`, and
`[attr="value"]` / `tag[attr="value"]`, and the common XPath forms),
windows, cookies, alerts, frames (default content), timeouts, scripts, and
screenshots. Unsupported URLs return a blank home page with a single heading.

`tests/real_browser_smoke.lucy` is an optional end-to-end test that runs the
same public API against a real headless Chrome via `WebDriver.chrome(options)`
and `Service.chromedriver(path)` when Chrome and a matching chromedriver are
available. It is not part of the mock-based regression suite.
