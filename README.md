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

### GitHub Pages

1. Go to [github.com/new](https://github.com/new) and create a **public** repository, for example `fx-calculator`. Don't add a README.
2. On the new repo page, click **uploading an existing file**. Drag in `index.html`, `og.png` and `README.md`, then click **Commit changes**.
3. Open **Settings → Pages**. Under "Build and deployment", set **Source** to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then click **Save**.
4. Wait about a minute and refresh the page. Your link appears at the top: `https://<your-username>.github.io/fx-calculator/`.
5. For a nice WhatsApp preview, open `index.html` and change `content="og.png"` in the `og:image` tag to the full address, for example `https://<your-username>.github.io/fx-calculator/og.png`. Then upload the file again.

### Vercel (alternative)

1. Go to [vercel.com](https://vercel.com) and sign up with your GitHub account.
2. Click **Add New… → Project** and import the GitHub repo from above. Leave every setting as it is and click **Deploy**.
3. You get a link like `https://fx-calculator.vercel.app`. Every change you push to the repo redeploys automatically.
