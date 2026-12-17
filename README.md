# Earnings

A pay tracker for hourly work in California, installed on your phone straight from the web.
Clock in and out and see a live estimate of what you've earned today, this week, this pay
period, this month and this year, before and after taxes. Upload paystubs to check them against
your hours.

**Open it:** https://captn0fhooks.github.io/earnings/

## Install on Android (Galaxy)

1. Open the link above in **Chrome**.
2. Tap **Install app** on the Today screen (or **⋮ › Add to home screen › Install**).
   In Samsung Internet: the install icon in the address bar, or **☰ › Add page to › Home screen**.
3. Open **Earnings** from your home screen. Long-press the icon for shortcuts to Today, Shifts and
   Paychecks.
4. Upload your latest paystub (**Paychecks** tab) and tap **Use for year-to-date**, so year totals,
   the Social Security cap and sick leave start from the right numbers. Check your pay rate and
   pay schedule in **Settings**.

On iPhone: open the link in Safari or Chrome, then **Share › Add to Home Screen**.

## Your data

* Everything you enter stays on your phone: shifts, paystubs and slip photos. Nothing is sent
  anywhere. This website only delivers the app; anyone who opens it gets an empty app.
* Works offline after the first visit.
* **Back up every week or so:** Settings › *Back up to Drive or email*. The file holds your shifts,
  paystubs, settings and photos. The app reminds you on the Today screen after 7 days.
* To move to a new phone, install the app there and use Settings › *Restore from a backup*.
  Restoring merges: for anything in both, the most recently edited version is kept.
* Don't clear Chrome's site data for this address; that deletes the app's data (a backup brings
  it back).
* Settings › *Export all days (Excel)* gives a spreadsheet of every logged day.

## What's here

`site/` is the built app, published by `.github/workflows/pages.yml` on every push to `main`.
All pay and tax math is Rust compiled to WebAssembly (`site/pkg/`). It's built from the
Revenue Estimator project with `./build.sh pages`, which also has an optional Windows PC app for
syncing over home Wi-Fi.

Third-party: pdf.js 3.11 (Apache-2.0, `site/vendor/pdfjs/LICENSE`).

*This is an estimator, not legal or tax advice. Your paystub is the official record.*
