# 💱 Currency Converter

A clean and responsive **Currency Converter** web app built with vanilla HTML, CSS, and JavaScript. Get live exchange rates between 150+ world currencies with real-time country flag visuals.

---

## ✨ Features

- 🌍 **150+ Currencies** — Covers currencies from nearly every country in the world
- 🏳️ **Live Country Flags** — Flags update automatically when you switch currencies
- 📡 **Real-Time Exchange Rates** — Fetches live data from a public currency API
- 🔄 **Smart Defaults** — Pre-set to convert **USD → INR** on load
- ⚡ **Instant Results** — Rates are fetched and displayed on page load and on demand
- 📱 **Clean UI** — Minimal, centered card layout that works across screen sizes

---

## 🖥️ Demo

> Open `index.html` directly in your browser — no build step or server required.

---

## 🗂️ Project Structure

```
CurrencyConverter/
├── index.html   # App markup and layout
├── style.css    # Styling and responsive design
├── app.js       # Core logic — API calls, flag updates, event handling
└── codes.js     # Currency code → Country code mapping (150+ entries)
```

---

## 🚀 Getting Started

1. **Clone or download** this repository.
2. Open `index.html` in any modern browser.
3. That's it — no dependencies to install!

```bash
# Or serve it locally with a simple HTTP server
npx serve .
```

---

## 🛠️ How It Works

1. On page load, all currency dropdowns are populated from the `countryList` map in `codes.js`.
2. When a currency is selected, the corresponding country flag is fetched from [flagsapi.com](https://flagsapi.com).
3. On clicking **Get Exchange Rate**, the app fetches the latest rates from the [Fawaz Ahmed Currency API](https://github.com/fawazahmed0/exchange-api):

```
GET https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@latest/v1/currencies/{from}.json
```

4. The conversion result is displayed as:
```
1 USD = 83.45 INR
```

---

## 🔌 APIs Used

| API | Purpose |
|-----|---------|
| [Fawaz Ahmed Currency API](https://github.com/fawazahmed0/exchange-api) | Live exchange rates (free, no key needed) |
| [Flags API](https://flagsapi.com) | Country flag images |
| [Font Awesome 6](https://fontawesome.com) | Swap arrows icon |

---

## 🎨 Tech Stack

| Technology | Role |
|------------|------|
| HTML5 | Structure |
| CSS3 | Styling & layout |
| Vanilla JavaScript (ES6+) | Logic & API integration |

---

## 📸 Preview

```
┌────────────────────────────┐
│      Currency Converter    │
│                            │
│  Enter Amount              │
│  [ 1                     ] │
│                            │
│  From          ⇄   To      │
│  🇺🇸 USD            🇮🇳 INR  │
│                            │
│  1 USD = 83.45 INR         │
│                            │
│  [ Get Exchange Rate ]     │
└────────────────────────────┘
```

---

## 📄 License

This project is open-source and free to use for learning and personal projects.
