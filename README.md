# CosmicGovernmentsAmbassador.com

A single document, hosted at its own address: [God's Binding Contract](https://cosmicgovernmentsambassador.com/),
recognized as binding by the Cosmic Government.

The page is one self-contained `index.html` with no build step: a slowly turning galaxy,
a drifting starfield with shooting stars, an eclipse and a planet's dawn, all drawn with
CSS and canvas. It honors `prefers-reduced-motion`, reads fully without JavaScript, and
prints as a clean black-on-white copy from the save button.

`server.js` is a zero-dependency Node host that serves it at root and nowhere else, so
the document people are told to save always has exactly one URL.

## Run

```sh
npm start              # http://localhost:3000
```

## Deploy

```sh
CANONICAL_HOST=cosmicgovernmentsambassador.com FORCE_HTTPS=1 PORT=8080 node server.js
```

| Variable         | Default      | Effect                                          |
| ---------------- | ------------ | ----------------------------------------------- |
| `PORT`           | `3000`       | Listen port                                     |
| `HOST`           | `0.0.0.0`    | Listen address                                  |
| `DOC`            | `index.html` | Document to serve at `/`                        |
| `CANONICAL_HOST` | unset        | Redirect any other Host to this one             |
| `FORCE_HTTPS`    | unset        | Redirect on `X-Forwarded-Proto: http`, send HSTS |
| `QUIET`          | unset        | Silence the access log                          |

Put nginx, Caddy or a CDN in front for TLS. The `Content-Security-Policy` allows the inline
`<style>` and `<script>` by SHA-256 hash, recomputed whenever `index.html` changes, so the
page must never use inline `style=""` attributes.

## License

Apache 2.0. The license covers the server code; it makes no claim on the contract itself.
