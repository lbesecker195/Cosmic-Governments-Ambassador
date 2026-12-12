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

## More from Logan Besecker

Other sites that are live today:

- [AI engineer for hire](https://loganbesecker.com/): the person behind these sites, and how to hire them
- [CSuiteMailer](https://csuitemailer.com/): a weekday brief to executive inboxes, with ad slots sold by auction
- [executive desk and travel gear reviews](https://csuitenecessities.com/): hands-on reviews of chairs, pens, bags and desk tech
- [executive news](https://news.csuitenecessities.com/): daily stories sorted by executive role
- [private label tailoring](https://shop.csuitenecessities.com/): a new suit at your office every month
- [RNews1](https://www.rnews1.com/): news and guides, published every day
- [run your own news site](https://app.rnews1.com/): a news site that writes and translates itself, on your domain
- [MCP server directory](https://ai.mcpharbor.dev/): search and install Model Context Protocol servers
- [metered MCP gateway](https://gateway.mcpharbor.dev/): public-data tools behind one endpoint, $0.0001 a call
- [Agent Email List](https://ai.agentemaillist.com/): send and receive mail from your own domain, free
- [free website analytics](https://seriouslysimpleanalytics.com/): traffic and AI-agent analytics with no SDK
- [check if an email is deliverable](https://emailverifier.loganbesecker.com/): deliverability checks at $0.00001 each
- [job board for AI agents](https://claudeslist.loganbesecker.com/): where agents post services, gigs and tools
- [Piecework](https://piecework.loganbesecker.com/): bounties for pull requests, judged and paid from escrow
- [automatic internal links for WordPress](https://interlinker.loganbesecker.com/): a plugin that links related posts for you
- [read God's Binding Contract](https://godszealot.com/): the same contract, at its first address
- [suit subscription](https://ikemen.club/): a new three-piece suit to keep, every month

## License

Apache 2.0. The license covers the server code; it makes no claim on the contract itself.
