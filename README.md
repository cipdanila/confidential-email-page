# Confidential Email Page

A web-based simulation of a redacted classified document, created to practice CSS Layout (Box Model), Filters, and Transforms.

## 🚀 Features

- **Redacted Content:** Implemented a "classified" effect using the `filter: blur(3px)` property on sensitive information.
- **Stamp Effects:** Used CSS `transform: rotate()` and custom borders to simulate "CONFIDENTIAL" and "TOP SECRET" ink stamps.
- **Precision Box Model:** Strictly followed a 500px total width constraint using `box-sizing: border-box`.
- **Themed Typography:** Used Monospace fonts to mimic the aesthetic of a typewriter-written official document.

## 🛠️ Tech Stack

- **HTML5:** Semantic elements (`main`, `p`, `span`).
- **CSS3:** Filters (blur), Transforms (rotate), Box Model management, and Absolute/Relative positioning.

## 💡 Key Learnings

1. **CSS Filters:** Explored how to manipulate visual perception of text without removing it from the DOM.
2. **Box-Sizing Mastery:** Deepened understanding of how `border-box` simplifies layout calculations by including padding and borders within the defined width.
3. **Accessibility (Redaction):** Added `title` attributes to blurred elements (`title="Redacted information"`) to provide context for assistive technologies, balancing design intent with accessibility.
4. **Visual Hierarchy:** Using rotation and high-contrast colors (red stamps on neutral background) to direct user attention.

## 🔧 Setup

1. Clone the repository:
   ```bash
   git clone https://github.com
   ```
2. Open `index.html` in your browser.

---
*Created by Ciprian Danila - Web Development Journey.*
