# alexbbritton.com

Alex Britton's personal site. Plain HTML and CSS, no framework, no build step, no JavaScript beyond analytics.

Live at [alexbbritton.com](https://alexbbritton.com). Netlify deploys `main`.

## Files

- `index.html`, `home.css`: the home page
- `about.html`, `content/articles/`, `styles.css`: the longer bio and the writing
- `content/images/`: the photos and product shots on the home page
- `content/pixel/`: the pixel skyline in the header
- `404.html`, `_headers`: the not-found page and Netlify caching rules
- `1a80d9216e3a972161b4a229a9289669.txt`: public IndexNow key, used to tell Bing when pages change
- `content/share.png`: the card shown when a link is shared
- `robots.txt`, `sitemap.xml`, `llms.txt`: search and AI crawlers. Add every new page to `sitemap.xml` and `llms.txt`

## Look

Off-white `#f7f6f3`, Georgia, `#0000cc` links, Courier New for `/section` names. The header skyline is pixel art, shown with `image-rendering: pixelated`. Every other image is a normal photo or product shot, saved as WebP at about 2x where the source allows.

## Structured data

`index.html` carries the Person (`https://alexbbritton.com/#person`) and links to altr's Organization by altr's own `@id` (`https://altrwork.com/#business`), so both sites describe one graph. altr is always lowercase, never `ALTR`, which is an unrelated data security company.

## Run it locally

```sh
npx serve .
```
