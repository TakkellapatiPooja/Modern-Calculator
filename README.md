# Modern Calculator

A modern, browser-based calculator built with **HTML, CSS, and vanilla JavaScript**. It combines a clean button layout with a light/dark calculator theme and several common mathematical operations.

## Features

- Basic arithmetic: addition, subtraction, multiplication, and division
- Clear and backspace controls
- Square (`x²`), square root (`√`), and base-10 logarithm (`log`)
- Light and dark calculator themes
- Button hover effects and a result sound
- No framework or package installation required

## Built With

- **HTML5** — calculator structure
- **CSS3** — grid layout, theme variables, and styling
- **JavaScript (ES6)** — calculations and interactive controls

## Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/TakkellapatiPooja/Modern-Calculator.git
   ```
2. Open the project folder.
3. Open the HTML file in a web browser. You can also use Visual Studio Code with the Live Server extension.

No build step or package installation is required. An internet connection is needed for the externally hosted result sound.

## Screenshots

![Calculator light theme](https://github.com/user-attachments/assets/01cc079c-01fe-4e48-b1e2-8699ab2e4f94)

![Calculator theme example](https://github.com/user-attachments/assets/5eafd307-da1d-432f-8f2d-511f3d38bf34)

## Notes

This is a learning project, not a financial or scientific calculator. Avoid entering untrusted expressions: the current implementation uses JavaScript `eval()` to evaluate the display.

## Possible Improvements

- Replace `eval()` with a safer expression parser
- Handle division by zero and invalid mathematical inputs more clearly
- Add keyboard input support and automated tests

## License

No license has been specified yet. Please contact the repository owner before reusing this project.
