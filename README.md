# Newton-Raphson Calculator

A browser-based calculator for finding a root of a single-variable equation using the Newton-Raphson method. It displays derivatives, the convergence check, iteration values, and the steps used to calculate each new estimate.

## Files to submit

Keep these files together in the project folder:

| File | Purpose |
| --- | --- |
| `index.html` | Calculator interface, input handling, convergence check, and Newton-Raphson iteration code |
| `math.min.js` | Local Math.js library used to parse equations, calculate derivatives, and evaluate expressions |
| `MATHJS-LICENSE.txt` | License for the included Math.js library |
| `manifest.webmanifest` | Name and launch settings for adding the website to a device's Home Screen |
| `service-worker.js` | Caches the website files for offline use after an online visit |
| `README.md` | This guide |

## Open the calculator

1. Extract the project folder if it was sent as a ZIP file.
2. Keep the files listed above in the same folder.
3. Open `index.html` in a browser. The calculator can use the local Math.js file without an internet connection.

For a local web address, open a terminal in the project folder and run `py -m http.server 8000` on Windows if Python is installed. Open `http://localhost:8000` in your browser. Press Ctrl+C in the terminal to stop the server.

## Use the calculator

1. Select **Load Sample Example** to fill in `x^3 - 2*x - 5 = 0` and `x0 = 2`, or enter your own equation and starting value.
2. Enter an expression in `x` or an equation with one equals sign. Use `^` for powers, `*` for multiplication, and parentheses for fractional exponents, such as `x^(1/3)`. The shortcut buttons insert common functions. Trigonometric inputs use radians.
3. Enter the initial value as a number or a fraction, such as `2`, `0.5`, or `1/2`. The denominator cannot be zero.
4. Choose original values, 4 decimal places, or 6 decimal places for display. Choose whether Ea uses function values or derivative values.
5. Choose a terminating condition. Maximum iterations stops after the selected number of rows. Absolute error stops when the difference between successive selected values is at or below the tolerance. Exact zero stops when the calculated function value is exactly zero. A zero derivative prevents another Newton step.
6. Select **Check x0 and calculate**. Review the convergence check, iteration table, and solution steps. If the initial convergence check fails, enter another starting value.

The first row is iteration 0 and has no previous value for Ea. With 4 or 6 decimal places selected, Ea uses the displayed values. The exact-zero condition uses the underlying numeric value, so a displayed `0` can still be a small nonzero value. The calculator stops after 500 rows if the selected condition has not been reached.

## Example

Load the sample, choose **Absolute error (Ea)** with the function-value basis and a tolerance of `0.001`, then calculate. The root is approximately `2.094551`. The table shows the successive estimates and error values.

Use these two examples to compare the first Newton step with a hand calculation.

| Equation | Initial value | Function value | Derivative | First estimate |
| --- | --- | --- | --- | --- |
| `x^3 - 2*x - 5 = 0` | `2` | `-1` | `10` | `2.1` |
| `x^2 - 2 = 0` | `1.5` | `0.25` | `3` | `1.4166667` |

## Offline access on a phone

Open the deployed HTTPS site once while online and allow the files to finish loading. Use the browser's **Add to Home Screen** option if available. The saved site can then open offline on that device. Each device needs its own initial online visit to cache the files.

## Source organization

`index.html` contains the interface and JavaScript functions for input conversion, equation preparation, display formatting, and the Newton-Raphson workflow. Math.js provides expression parsing, symbolic derivatives, and expression evaluation. The convergence ratio and Newton update `x1 = x0 - f(x0) / f'(x0)` are calculated in the project code. `service-worker.js` handles offline caching.
