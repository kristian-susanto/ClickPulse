# ClickPulse — Responsive Click Counter Web Application

ClickPulse is a lightweight, responsive, and accessible click counter web application built with **HTML5**, **Tailwind CSS**, and **Vanilla JavaScript**. It allows users to track counts effortlessly using on-screen controls or keyboard shortcuts, complete with dark mode and optional browser `localStorage` persistence.

---

## ✨ Features

- **Core Counter Controls**:
  - **Increment (`+`)**: Increase the count by the selected step interval.
  - **Decrement (`-`)**: Decrease the count by the selected step interval (supports negative values).
  - **Reset**: Quickly return the counter back to `0` with visual toast feedback.
- **Customizable Step Intervals**: Choose increments/decrements of `1`, `5`, `10`, or `100`.
- **Optional Local Storage Persistence (`Auto-Save`)**:
  - Toggle **Auto-Save ON/OFF** anytime from the top header.
  - When enabled, your count and step preferences automatically persist across page reloads.
- **Keyboard Shortcuts**:
  - `Space`, `+`, `=`, or `ArrowUp`: Increment count
  - `-`, `_`, or `ArrowDown`: Decrement count
  - `R` or `Escape`: Reset count to zero
- **Responsive & Mobile-First Design**:
  - Adapts seamlessly to smartphones, tablets, and desktop screens.
  - Large touch targets prevent accidental taps on mobile devices.
- **Light & Dark Theme Support**:
  - Automatically detects your system preference and allows manual toggling between Light and Dark modes.
- **Smooth Micro-Animations**:
  - Subtle pop and shake animations provide immediate visual feedback on every interaction.

---

## 🚀 Getting Started

No build tools, package managers, or backend servers are required to run this project.

### Prerequisites
- Any modern web browser (Chrome, Firefox, Safari, Edge).
- An active internet connection (to load Tailwind CSS and Google Fonts via CDN).

### Installation & Usage
1. Download or clone the repository containing `index.html`.
2. Open `index.html` directly in your web browser by double-clicking the file or serving it with a local development server (e.g., VS Code Live Server):
   ```bash
   # Using Python's built-in HTTP server (optional)
   python3 -m http.server 8000
   ```
3. Visit `http://localhost:8000` in your browser and start counting!

---

## 📁 Project Structure

```text
clickpulse-counter/
├── index.html      # Complete single-file application (HTML, Tailwind styling, and JS logic)
└── README.md       # Project documentation
```

---

## ⌨️ Keyboard Shortcuts Reference

| Key | Action |
| :--- | :--- |
| `Space` / `↑` / `+` | Increment counter |
| `↓` / `-` | Decrement counter |
| `R` / `Esc` | Reset counter to `0` |

---

## 📄 License

This project is open-source and available for personal and educational use.