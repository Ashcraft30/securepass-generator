# 🔐 Password Generator

A secure, modern, single-page password generator built with plain HTML, CSS, and JavaScript — no frameworks, no dependencies.

> Built as a trial task for **[Digital Heroes](https://digitalheroesco.com)** by **Ashmith Aahirwar**

---

## ✨ Features

- **Cryptographically secure** — uses `crypto.getRandomValues()` with rejection sampling to eliminate modulo bias
- **Fisher-Yates shuffle** — guarantees unbiased, truly random character ordering
- **Guaranteed character coverage** — always includes at least one character from each selected type
- **Password Strength Indicator** — live Weak / Medium / Strong / Very Strong bar based on length + variety
- **Customizable length** — slider from 8 to 32 characters (default: 16)
- **Character type toggles:**
  - ✅ Uppercase (A–Z)
  - ✅ Lowercase (a–z)
  - ✅ Numbers (0–9)
  - ✅ Symbols (!@#$…)
- **One-click Copy** — clipboard API with `execCommand` fallback + "Copied!" toast confirmation
- **Auto-regenerate** — password updates instantly when you move the slider or toggle a checkbox
- **Keyboard shortcut** — `Ctrl+Enter` / `Cmd+Enter` to generate
- **Fully responsive** — works on mobile and desktop
- **Zero dependencies** — single `index.html` file, ready to deploy anywhere

---

## 🎨 Design

- Dark theme with vibrant **purple** accent (`#8b5cf6`)
- Animated floating particles background
- Glassmorphism-style card with glowing borders
- **JetBrains Mono** for password display, **Inter** for UI
- Smooth micro-animations on all interactive elements

---

## 🚀 Live Demo

Deploy instantly to [Vercel](https://vercel.com) by importing this repository — no build step required.

```
https://github.com/Ashcraft30/password-generator
```

---

## 📁 Project Structure

```
password-generator/
├── index.html       # Complete app — HTML + CSS + JS in one file
├── .gitignore       # Excludes .DS_Store, node_modules, editor files
└── README.md        # This file
```

---

## 🛠️ How to Run Locally

No build tools needed. Just open the file:

```bash
# Clone the repo
git clone https://github.com/Ashcraft30/password-generator.git

# Open directly in your browser
start index.html        # Windows
open index.html         # macOS
xdg-open index.html     # Linux
```

Or serve it with any static server:

```bash
npx serve .
# → Available at http://localhost:3000
```

---

## 🔒 Security Notes

- Uses `crypto.getRandomValues()` (the Web Crypto API) — far more secure than `Math.random()`
- Rejection sampling prevents modulo bias when mapping random bytes to character indices
- No data is sent to any server — everything runs 100% in the browser
- No cookies, no tracking, no external API calls

---

## 👤 Author

**Ashmith Aahirwar**
📧 ashmithaahirwar.9a.ris@gmail.com

---

## 🦸 Built for Digital Heroes

[![Built for Digital Heroes](https://img.shields.io/badge/Built%20for-Digital%20Heroes-8b5cf6?style=for-the-badge)](https://digitalheroesco.com)

---

## 📄 License

MIT — free to use, modify, and distribute.
