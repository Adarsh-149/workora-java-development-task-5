# Calc Pad

A desktop calculator in Java Swing: a grid of keys with event listeners, exact decimals with BigDecimal, one operation after another, and a message instead of a crash for dividing by zero.

**Built for:** Workora Java Development, Task 5 (Desktop Calculator with Swing or JavaFX)

![Calc Pad, the calculator window](screenshot.png)

## What it does

- A window with a display and a grid of 20 keys, made with Swing.
- Add, subtract, multiply and divide decimal numbers, with C, CE, back and a sign key.
- Exact decimals: `0.1 + 0.2` shows `0.3`.
- One operation after another: `2 + 3`, then times, shows `5` before the next number.
- Dividing by zero shows a message, and the next key starts again.

## Build and run it

You need a JDK (Java Development Kit), version 17 or newer, such as Eclipse Temurin.

1. Build it: `javac -d out *.java`
2. Run it: `java -cp out CalcPad`. The calculator opens in its own window.

## How I checked it

- `java -cp out Check` runs the checks that came with the task. All 13 checks passed.
- I also tested addition, subtraction, multiplication, division, decimal calculations, division by zero, and the calculator keys manually.

## Screenshots

**Calculator window:** Shows a calculation and its answer.

![Calc Pad showing a calculation](screenshot.png)

**Division by zero:** Shows the error message instead of crashing.

![Calc Pad division by zero](screenshot-zero.png)

**Automated checks:** All 13 checks passed.

![Calc Pad check results](screenshot-checks.png)

## Inside the calculator

The `CalcPad` class creates the application window, while `CalcPanel` builds the display and buttons using Swing layouts. When a button is clicked, its action listener calls the `press()` method, which forwards the action to the appropriate method in the `Calculator` class. The calculator uses `BigDecimal` to perform accurate decimal calculations without common floating-point errors. If division by zero occurs, an `ArithmeticException` is caught and an error message is displayed instead of allowing the application to crash.

## What this project taught me

This project helped me understand Java Swing, GUI layouts, event listeners and how button clicks interact with application logic. I also learned how to use `BigDecimal` for accurate calculations and handle arithmetic exceptions. The most challenging part was managing calculator state when performing consecutive operations and handling errors correctly. Next, I would like to improve the calculator's appearance and add more features.
