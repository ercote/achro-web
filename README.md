# achro-web

The website for [Achro](https://github.com/ercote/Achro), a black & white camera for iPhone, served at **https://achro.app**.

Plain static HTML and CSS: no build step, no JavaScript, no trackers.

| Path | What it is |
|---|---|
| `index.html` | The landing page |
| `privacy.html` | Privacy policy (also the App Store privacy policy URL) |
| `style.css` | All styles |
| `images/` | App screenshots (simulator, 720 px wide JPEG) |
| `.well-known/apple-app-site-association` | Universal links for the app (see below) |
| `CNAME` | Custom domain for GitHub Pages |
| `.nojekyll` | Stops GitHub Pages from running Jekyll, which would skip `.well-known` (dot-folders) |

## Preview locally

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

## Universal links (associated domain)

The app's entitlement is `applinks:achro.app`. iOS fetches `https://achro.app/.well-known/apple-app-site-association` (through Apple's CDN) when the app is installed, and opens the app for matching links:

- app ID: `QJQKX982W8.com.ercote.achro` (team ID + bundle ID)
- paths: `/open` and `/open/*` only. The rest of the site stays a website even on an iPhone with Achro installed.

Requirements: served over HTTPS at that exact path, no redirects, JSON body. GitHub Pages serves the extension-less file as `application/octet-stream`; Apple's CDN accepts that. Check with:

```sh
curl -sI https://achro.app/.well-known/apple-app-site-association
curl -s https://app-site-association.cdn-apple.com/a/v1/achro.app
```

## Hosting on GitHub Pages

1. GitHub Pages on a private repository needs a paid plan; otherwise make this repository public.
2. Settings → Pages → Deploy from branch `main`, folder `/`.
3. At the DNS provider for `achro.app`: `A` records for the apex to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (and `AAAA` to `2606:50c0:8000::153` … `8003::153`), optionally `CNAME www → ercote.github.io`.
4. Once the certificate is issued, tick **Enforce HTTPS**. `.app` is HSTS-preloaded: browsers only load it over HTTPS.
