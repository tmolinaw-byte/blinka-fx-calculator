# FX Fee Calculator

## What it is

A one-page calculator that shows a founder how much money they lose each year to currency-exchange (FX) fees, and what they would keep with zero FX markup. It shows the loss per year, month, week and day, as a live counter, as "days of revenue" on a calendar, and per $100. English by default, with a Spanish toggle (or open the page with `?lang=es`).

It is an independent draft by Tommy Molina, made as a work sample for Blinka. It is **not** an official Blinka product, and Blinka has not endorsed it. Figures attributed to Blinka (the 4 to 5% typical fee, zero FX markup) are Blinka's own published claims.

Everything lives in `index.html`: inline CSS and plain JavaScript, no build step, no dependencies. The only external request is the Inter font from Google Fonts.

To change the copy or the defaults, open `index.html` and look for the two blocks marked `EDIT HERE` at the top of the `<script>`:

- `CONFIG`: the default amount, the fee, the Blinka markup, the quick-amount chips and the "Get started" link.
- `STRINGS`: every piece of text, in English (`en`) and Spanish (`es`).

## How to run it

Double-click `index.html` to open it in any browser. That's it.

## How to deploy it for free
