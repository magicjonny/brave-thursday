# Brave Thursday

Website prototype for Brave Thursday: beginner-friendly experiences, gift Dares and a partner marketplace, designed to go live on Shopify.

## What's here

- `index.html`: the whole site in one self-contained file (HTML, CSS and JavaScript). Open it in a browser to preview. Pages are switched by the URL hash (`#experiences`, `#gifts`, `#partners`, `#terms`, and so on).
- `assets/`: logo and icon files used by the favicon and the Brand kit page, taken from the brand pack.
- `favicon.ico`: classic favicon for browsers that want one at the site root.
- `brand-pack/`: the full Brave Thursday brand pack (brand guide PDF, logos in SVG and PNG, app icons in every size, social images, colour files and the Archivo Black font).

## Status

- Listings, the partner dashboard and gift codes are sample data.
- The Matchmaker, Gift Finder, search and help bot use simple rules for now and are meant to connect to an AI model when live.
- Checkout is wired to a placeholder: set `SHOP.domain` and `SHOP.variants` near the top of the script to send baskets to Shopify.
- The legal pages have highlighted placeholders (company number, address, commission rate and so on) to fill in and have reviewed before launch.
- The owner-only launch checklist page was removed before publishing; it is still in this repo's git history.
