# Frostline Snow: a snow effect for any website

Paste one line, and snow falls over your site and **piles up on your headings, buttons and images**. Now and then a little red plow drives by and pushes it off the edge.

![A tiny red snowplow drives along a snowy heading and pushes the snow off the end](media/plow.gif)

```html
<script src="https://yorben.me/snow/snow.js" defer></script>
```

Free (MIT), about 5 KB compressed, no dependencies, no cookies. **[Live demo and setup help → yorben.me/snow](https://yorben.me/snow/)**

Also new: **[Snowfield](https://yorben.me/snowfield/)**, one real map of the world under snow that everybody draws on together.
And for New Year: **[Fireworks Wish](https://github.com/Yvsleyen00941/fireworks-wish)**, which writes a name in the sky in fireworks. Send the link, or put it on your own page.

![A bakery website at night with snow falling and small piles of snow on the heading, the button, the picture and the cards](media/site.jpg)

## Install

Put the line above just before `</body>`, or anywhere in `<head>`. That's all.

| Where | How |
|---|---|
| Plain HTML | Paste the line before `</body>`. |
| WordPress | Use a plugin like WPCode (Header & Footer), or paste it in your theme's `footer.php`. |
| Shopify | Online Store → Themes → ⋯ → Edit code → `theme.liquid`, paste it before `</body>`. |
| Squarespace, Ghost, Webflow | Paste it in the site-wide code injection (footer). |
| Wix | Settings → Custom code (needs a paid plan), add it to all pages, body end. |

Step-by-step guides: [WordPress](https://yorben.me/guides/snow-effect-wordpress/) · [Shopify](https://yorben.me/guides/snow-effect-shopify/) · [Squarespace, Wix, Webflow, Ghost](https://yorben.me/guides/snow-effect-squarespace-wix-webflow/)

Rather host it yourself? Download [`snow.js`](snow.js) and point the `src` at your copy. You can also load it from jsDelivr:

```html
<script src="https://cdn.jsdelivr.net/gh/Yvsleyen00941/frostline-snow@1/snow.js" defer></script>
```

## Options

Add any of these to the script tag, for example `<script src="https://yorben.me/snow/snow.js" data-amount="120" data-season="on" defer></script>`.

| Attribute | What it does |
|---|---|
| `data-amount="70"` | How many flakes, from 0 to 400. Fewer on small screens. |
| `data-pile="off"` | Snow only falls and doesn't pile up. |
| `data-selector="h1, .card"` | What the snow piles up on. By default: big headings, images, videos and buttons. Or add `data-snow` to any element. |
| `data-plow="40"` | Seconds between plow runs, or `off`. |
| `data-season="on"` | Only snows from December 1 to January 6, so you can leave the line in all year. |
| `data-color="#ffffff"` | The colour of the snow. |
| `data-credit="off"` | Hides the small "Snow by Frostline" link in the corner. |
| `data-motion="always"` | Also snows for visitors who turned on Reduce motion (by default they get no snow). |

From JavaScript: `FrostlineSnow.stop()`, `FrostlineSnow.start()` and `FrostlineSnow.plow()`.

## How it works

One canvas on top of the page, with `pointer-events: none`, so clicks, taps and scrolling go straight through. Every element the snow can land on gets a heightmap in 2 px columns. Headings use the top of their first line of text, so the snow sits on the letters, not on the box. Piles follow rounded corners, slide off the edges when they get too steep, and melt slowly. Move your mouse quickly across a pile to sweep it off.

## Snow on your desktop too

This is the website version of [Frostline](https://yorben.me/frostline/), a free app that lets it snow on your Mac or Windows desktop, with snow piling up on your windows and a fleet of tiny plows that dig you out.

Just want snow on your own screen, no code? [Let it snow](https://yorben.me/let-it-snow/) runs full screen in your browser (press F).

## License

MIT © Yorben Vander Sleyen
