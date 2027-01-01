# Smart Budget

A lightweight, offline-friendly monthly budget tracker built with HTML, CSS and JavaScript. No dependencies or account required.

## Features
- Record income and expenses by category and date
- Monthly spending limit and remaining balance
- Category spending breakdown
- Delete transactions and export the selected month to CSV
- Responsive layout and browser-local storage

## Run locally
Open `index.html` in a modern browser. For consistent browser storage behavior, serve the folder with `python -m http.server 8000` and visit http://localhost:8000.

## Publish with GitHub Pages
1. Create a public GitHub repository named `smart-budget`.
2. Upload `index.html` and `README.md` to the repository root.
3. Open Settings > Pages. Under Build and deployment, select Deploy from a branch, then `main` and `/ (root)`, and save.
4. Wait for deployment and open the URL shown in Settings > Pages.

## Privacy and limitations
Transactions and budgets stay in the current browser's local storage, not on GitHub. They do not sync between devices and can be lost if browser data is cleared. CSV export covers transactions for the selected month, not budget settings. This is a personal tracking tool, not a bank connection.
