# Snipe for Animals — Range & Time Calculator

A clean, single-file web calculator for **Snipe for Animals** to estimate how long it takes to reach a target range based on range per shot, current range, and desired range.

## Features

- **Shorthand Number Input & Output**: Supports inputs like `500K`, `2.5M`, `10B`, `1.2Qa`, and `3Qi` (including commas and lowercase letters) and formats large target values cleanly in results.
- **Light & Dark Modes + Accent Themes**: Switch between **Light** and **Dark** modes and pair them with **Blue**, **Red**, **Purple**, **Green**, or **Pink** accents.
- **System Theme Default & Persistence**: Defaults to the device's system light/dark preference on first visit and saves mode and color choices in `localStorage`.
- **Responsive & Animated**: Built with a mobile-friendly layout, viewport scaling, and smooth CSS transitions/animations.

## How to Use

1. Open `index.html` in any modern web browser (no build step or server required).
2. Enter:
   - **Range per shot** (the calculator doubles this value as `rps` in the current formula)
   - **Current range**
   - **Target range**
3. Click **Run** to see the estimated time in minutes and seconds.
4. Use **Themes** in the top-right corner to customize appearance, or click the **GitHub** icon to visit the repository.

## Project Structure

- `index.html` — Complete markup, CSS theme variables and animations, and client-side calculation/theme logic.

## Notes

- Remember to update the GitHub link `href` in `index.html` to point to your actual repository URL.
