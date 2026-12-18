# sadamdi.github.io

Share link for [sadamverse.wuaze.com](https://sadamverse.wuaze.com/). Link-preview bots (WhatsApp, Telegram, Discord) read the title, description and og.jpg here; people are redirected to the portfolio.

- `https://sadamdi.github.io/` opens the site. A `#section` is kept: `https://sadamdi.github.io/#projects`.
- `https://sadamdi.github.io/p/<project>/` has that project's name and summary in the preview and opens its details, for example `https://sadamdi.github.io/p/soko/`.

`index.html` is kept by hand. `p/` is built from the Sadamverse-Blog repo (`share/build.mjs`) by the workflow "Project share pages", every 6 hours or at once from the Actions tab. The Share buttons on the site hand out these links.

`og-card.html` is the source of `og.jpg` (1200x630).
