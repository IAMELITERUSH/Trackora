# Trackora

A simple, modern cash tracker that feels like a banking app. Add and remove cash, set money aside in your own custom sections, and move it around with a tap.

Trackora is a single-page web app built for phones. No accounts, no bank connection, no backend. Just your cash, organized.

## Features

- **Cash balance**: add money (with quick $5 / $10 / $20 / $50 / $100 buttons) or remove it, each with an optional note. You can't remove more than you have.
- **Custom sections**: create sections like Savings, Vacation or Emergency, each with its own name, icon and color. Delete any section; its money returns to your cash balance.
- **Move money**: take money out of your cash balance into a section, back out again, or between two sections.
- **Activity history**: every add, remove and transfer is logged with a date and amount.
- **Totals at a glance**: the home screen shows your cash balance, the amount set aside in sections, and the grand total.
- **Mobile-first design**: dark theme, smooth bottom sheets, and a bottom tab bar. On iPhone, use Share → Add to Home Screen to run it like an app.

## How your data is stored

Everything is saved in your browser's `localStorage` on the device you use. That means:

- It works offline once loaded and nothing is sent to any server.
- Data does not sync between devices or browsers.
- Clearing site data for the page erases your balances and history.

Money is stored as whole cents internally, so there are no floating-point rounding errors.

## Run it locally

There's no build step. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy

### Vercel

1. Push this repository to GitHub.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Leave the framework as **Other** and the build settings empty, then deploy.

Every push to the main branch will redeploy automatically.

### Any static host

Upload `index.html` to any static hosting service (Netlify, GitHub Pages, Cloudflare Pages, Neocities, and so on).

## Project structure

```
index.html   # the entire app: markup, styles and logic
README.md
```

## Notes

Trackora is a personal tracking tool. It does not move real money and does not connect to any bank or payment service.
