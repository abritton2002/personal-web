# alexbbritton.com

Alex Britton's personal site. Plain HTML and CSS, no framework, no build step, no JavaScript beyond analytics.

Live at [alexbbritton.com](https://alexbbritton.com). Netlify deploys `main`.

## Files

- `index.html`, `home.css`: the home page
- `about.html`, `content/articles/`, `styles.css`: the longer bio and the writing
- `content/pixel/`: the pixel images on the home page
- `content/share.png`: the card shown when a link is shared
- `robots.txt`, `sitemap.xml`, `llms.txt`: search and AI crawlers. Add every new page to `sitemap.xml` and `llms.txt`

## Look

Off-white `#f7f6f3`, Georgia, `#0000cc` links, Courier New for `/section` names. Images are dithered to a small palette, saved at 2x, and shown with `image-rendering: pixelated`.

## Structured data

`index.html` carries the Person (`https://alexbbritton.com/#person`) and links to altr's Organization by altr's own `@id` (`https://altrwork.com/#business`), so both sites describe one graph. altr is always lowercase, never `ALTR`, which is an unrelated data security company.

## Run it locally

```sh
npx serve .
```
