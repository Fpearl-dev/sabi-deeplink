# Sabi landing page

The public landing page for Sabi, a quiet social app: a chronological feed,
circles instead of followers, and a private journal.

| What | Address |
| --- | --- |
| This landing page | https://sabi-deeplinkkp.vercel.app |
| The Sabi app | https://sabi-deeplink.vercel.app |

The two addresses differ by only two letters, so check which one you mean.
The app's source code is not in this repository.

## Files

```
index.html      the whole page: markup, styles and script
og-image.jpg    1200x630 preview image shown when the link is shared
```

## Running it

There is nothing to install or build. Open `index.html` in a browser, or serve
the folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploying

Vercel deploys this repository. Production is built from `main`.

## Links to keep right

- **Open Sabi button and globe:** these open the app. If the app's address
  changes, update both links, the globe's `aria-label`, the `text` variable that
  draws the address on the globe, and the visible address on the page.
- **Share preview:** `og:url`, `og:image` and `twitter:image` must be full
  addresses on this landing page, because `og-image.jpg` is hosted here.
  Apps such as WhatsApp cache previews, so a change can take time to appear.
