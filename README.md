# JavaScript Calculator

A simple, responsive calculator built with **HTML**, **CSS**, and **JavaScript**.

## Features

- Basic arithmetic operations: `+`, `-`, `*`, `/`
- Decimal input support
- Clear button (`C`) to reset display
- Error handling for invalid expressions
- Clean calculator-style UI

## Project Structure

- `index.html` – calculator layout and buttons
- `style.css` – styling and responsive design
- `script.js` – calculator logic

## How It Works

- Clicking number/operator buttons appends values to the display.
- `=` evaluates the expression and shows the result.
- `C` clears the display.
- If evaluation fails, the calculator shows `Error`.

## Getting Started

1. Clone or download this repository.
2. Open `index.html` in your browser.
3. Start calculating.

## Live Demo

If deployed with GitHub Pages, your link will look like:

` https://revampedbyvamp.github.io/Calculator/`

## Tech Stack

- HTML5
- CSS3
- JavaScript (Vanilla)

## Notes

This project currently uses JavaScript `eval()` for expression evaluation in `script.js`.  
For production apps, consider replacing it with a safer expression parser.

## License

This project is open source and available under the [MIT License](LICENSE).
