# JavaScript Examples

A small collection of browser JavaScript examples for practising the language fundamentals. There is currently one example and no build step or dependency.

## Contents

| Example | What it does |
| --- | --- |
| `alert_hola_mundo/` | Loads `alert_hola_mundo.js` from `alert_hola_mundo.html`, shows an alert, changes the page background, and writes the numbers 0 through 100 with a greeting using a `for` loop. |

## Run it

Clone the repository and open the HTML file in a modern browser:

```bash
git clone https://github.com/psehgaft/JavaScript-Examples.git
cd JavaScript-Examples
# Open alert_hola_mundo/alert_hola_mundo.html in your browser
```

Alternatively serve the directory locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/alert_hola_mundo/alert_hola_mundo.html`.

## Status

This is learning material, not a library. The example intentionally uses older browser APIs such as `document.write`; it has not been modernised or covered by automated tests.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
