# Lucy 2.1.0 compatibility notes

This package follows the Pure-Lucy layout documented in the Lucy 2.1.0 source:

```text
packages/selenium/
  lucy.toml
  src/
    init.lucy
```

The repository root also contains `lucy.toml`. Lucy 2.1.0 walks upward from
the executing source file to find the nearest project root, then adds that
root's `packages/` directory to module lookup.

`src/init.lucy` imports sibling modules using selective imports, for example:

```lucy
from webdriver import WebDriver
```

This works because Lucy resolves a module relative to the directory of the
currently importing source file. The `init.lucy` entry module then exposes its
public bindings through `import selenium`.

The package manifest mirrors the package metadata used by the Lucy 2.1.0
standard library. The runtime's project-local package discovery uses the
source layout; it does not currently enforce all manifest fields as a
package-manager schema.

No C++ extension is used because all included features are implemented in
Lucy. The package relies only on standard modules that ship with Lucy 2.1.0:
`http`, `data`, `text`, `fs`, `system`, and `time`.

## Language features relied on

- Classes, single inheritance, `static func`, and `super`-free constructors.
- Closures built from nested named `func` declarations (expected conditions).
- Variadic parameters (`*values` in `send_keys`, `*args` in `execute_script`).
- Tagged runtime exceptions (`throw "NoSuchElementException: ..."`) caught by
  category name (`catch NoSuchElementException as error`).
- Maps as string-keyed records and constant tables (`By`, `Keys`, `EC`).
- Arrays, `for ... in`, `while`, string interpolation, and UTF-8 strings.
- `from module import name` (no `as` aliasing; sibling modules are imported by
  their plain names).
- `let` bindings are immutable; use `var` for values reassigned later.

## Real-driver behavior verified

`tests/real_browser_smoke.lucy` was run against Chrome 159.0.8154.113 with
chromedriver 159.0.8154.112 on Windows. It confirmed session creation with
headless options, `data:` URL navigation, element lookup, typing, clicking,
explicit waits, JavaScript (sync and async), window handles and resizing,
screenshots, and clean chromedriver shutdown. It also surfaced two driver
behaviors now handled by the package: chromedriver rejects the `id` and `name`
locator strategies (normalized to CSS selectors in `locator.lucy`), and
`GET /attribute/value` on a typed input returns `null` (so `get_attribute`
falls back to the DOM property like Selenium for Python).

## Platform notes

- `Service` starts the driver executable with PowerShell `Start-Process` on
  Windows (detached, real PID) and `system.spawn` on Unix-like platforms.
  `Service.stop()` uses `taskkill /T /F` on Windows and `system.kill` elsewhere.
  This is required because Lucy 2.1.0 does not expose a portable process-spawn
  with PID and working signal delivery on Windows.
- The transport always sends `Connection`-agnostic HTTP requests through the
  standard `http` module; connections are closed per request by real drivers
  and by the bundled mock driver.
- `time.timestamp()` is used only in tests and returns milliseconds.
