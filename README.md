# Istanbul Restaurant, Crewe: website

The restaurant's website, served by GitHub Pages from `docs/`, with ordering and table booking
through Hot Order.

**Don't edit `docs/` by hand**: it is built. Change `site.json` (name, address, phone, pages),
`pages/` (each page's body) or `assets/` (images), then rebuild from the Hot Order repo:

```sh
node sites/build.mjs ../ho-sites/istanbulrestaurantcrewe.co.uk --preview   # preview: noindex, github.io
node sites/build.mjs ../ho-sites/istanbulrestaurantcrewe.co.uk             # live: domain, indexable
```

Commit and push `docs/` here.

**Status:** preview (not indexed). The live domain is still the old IONOS site until the move;
the move steps, which protect its Google ranking, are in Hot Order's `sites/README.md`.
