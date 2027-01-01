<p align="center"><img src="icon-192.png" width="120" alt="Trackora icon"></p>

# Trackora

A simple, modern cash tracker that feels like a banking app. Add and remove cash, set money aside in your own custom sections, and move it around with a tap.

Trackora is a single-page web app built for phones. No accounts, no bank connection, no backend. Just your cash, organized.

## Features

- **Cash balance**: add money (with quick $5 / $10 / $20 / $50 / $100 buttons) or remove it, each with an optional note. You can't remove more than you have.
- **Custom sections**: create sections like Savings, Vacation or Emergency, each with its own name, color and optional goal, and an icon from the defaults or anything in the built-in emoji picker. A progress ring shows how close you are. Delete any section; its money returns to your cash balance.
- **Section pages**: tap a section for its own page with Top up, Withdraw (spend or take out cash straight from the section), Add money, and To balance (move it back to your cash balance), plus its history.
- **Statistics**: switch between week, month and quarter to see money in and out as bar charts, plus your top 3 spending categories.
- **Add straight to a section**: when adding money, choose where it goes: your cash balance or any section directly, without touching your balance.
- **Move money**: take money out of your cash balance into a section, back out again, or between two sections.
- **Activity history**: every add, remove and transfer is logged with a date and amount.
- **Totals at a glance**: the home screen shows your cash balance, the amount set aside in sections, and the grand total.
- **Mobile-first design**: clean light theme, smooth bottom sheets, and a bottom tab bar with a quick-action button. On iPhone, use Share → Add to Home Screen to run it like an app.

## How your data is stored

Everything is saved in your browser's `localStorage` on the device you use. That means:

- It works offline once loaded and nothing is sent to any server.
- Data does not sync between devices or browsers.
- Clearing site data for the page erases your balances and history.

Money is stored as whole cents internally, so there are no floating-point rounding errors.

## Project structure

```
index.html            # the entire app: markup, styles and logic
manifest.webmanifest  # home screen / install info
*.png, favicon.ico    # app icon in all sizes
README.md
```

## Notes

Trackora is a personal tracking tool. It does not move real money and does not connect to any bank or payment service.
