# Scientific Calculator

A physical-instrument-styled scientific calculator with a warm LCD display, tactile key-press animation, and support for trigonometric, logarithmic, and power functions in both degree and radian mode.

**[Live demo → open index.html in a browser]**

## Features
- Arithmetic + scientific functions: `sin`, `cos`, `tan`, `log`, `ln`, `sqrt`, `^`
- DEG / RAD toggle
- Full keyboard support
- Safe expression evaluation (input is whitelisted before evaluating — no raw `eval` on user text)
- Tactile press animation on every key

## Tech
Vanilla HTML / CSS / JavaScript — no dependencies.

## Running locally
Just open `index.html` in a browser, or serve the folder:
```bash
python -m http.server 8000
```

## How evaluation works
User input is checked against a strict character whitelist, function names are mapped to `Math.*` equivalents, and the resulting expression is evaluated in an isolated `Function` scope — never a direct `eval()` on raw text.

## License
MIT — free to use in your own portfolio or projects.
