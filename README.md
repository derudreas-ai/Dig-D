# Loan Officers Choice | Smart Loan Calculator

A lightweight, mobile-friendly Progressive Web App (PWA) designed for loan officers and microfinance staff to quickly calculate monthly repayments, upfront charges, net cash-on-hand, and full reducing-balance amortization schedules.

## Features

* **Multiple Loan Product Modes:** Pre-configured defaults for *Muya Collateral* and *Minda and Muya 365*, with fully editable rates.
* **Complete Fee & Charge Breakdown:** Automatically calculates Service Charge, VAT on Service Charge, Life Insurance, Stamp Duty, Disaster Recovery, Total Charges, Net Cash-on-Hand, and Salary Guarantee (3 installments).
* **Reducing-Balance Amortization Schedule:** Generates a full month-by-month breakdown showing Opening Balance, Installment, Interest, Principal, and Closing Balance.
* **PWA Ready:** Installable on Android, iOS, and desktop home screens with a dark purple theme (`#130b25`) and standalone display mode.
* **Zero Dependencies:** Built with pure HTML, CSS, and vanilla JavaScript—fast, single-file, and easy to host anywhere.

## Project Structure

```text
├── index.html       # Main application (UI, styles, and calculation logic)
├── manifest.json    # PWA configuration (app name, theme colors, and icons)
├── icon-192.png     # App icon (192x192)
├── icon-512.png     # App icon (512x512)
└── README.md        # Project documentation
```

## Setup & Installation

### 1. Run Locally
Because PWAs require a web server (rather than opening `file://` directly) for `manifest.json` to load properly:
1. Open the project folder in **VS Code** and click **Go Live** (using the Live Server extension), **or**
2. Run a quick local server in your terminal:
   ```bash
   python3 -m http.server 8080
   ```
3. Open `http://localhost:8080` in your browser.

### 2. Install as an App (PWA)
* **Android (Chrome):** Open the hosted URL, tap the **three-dot menu (⋮)**, and select **Add to Home screen** or **Install app**.
* **iOS (Safari):** Open the URL, tap the **Share** button, and select **Add to Home Screen**.
* **Desktop (Chrome / Edge):** Click the **Install** icon in the right side of the address bar.

## Customization

* **Default Rates:** Edit the `mode.onchange` array inside the `<script>` tag of `index.html` to update default loan amounts, interest rates, or fee percentages.
* **Theme Colors:** Update `--bg`, `--panel`, and `--purple` in the `:root` CSS variables inside `index.html`, and match `theme_color` / `background_color` in `manifest.json`.

## Disclaimer

Confirm all interest rates, fee percentages, stamp duty rules, and repayment formulas against official institutional policy before using for live client disbursements.
