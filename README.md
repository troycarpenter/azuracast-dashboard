# AzuraCast Dashboard

A lightweight, framework-free web dashboard for [AzuraCast](https://www.azuracast.com/).

The dashboard provides:

- Station selection and playback
- Compact and full views
- Current song, artist, artwork, progress, and next track
- Song history (in full view)
- Song requests (in full view)
- Real-time now-playing updates using AzuraCast's SSE feed
- Accurate per-track elapsed time for live streams
- Browser Media Session integration for compatible devices and vehicle head units
- A "Go-Live" button to resync audio and metadata after pausing

## Requirements

- An existing AzuraCast installation
- Public now-playing data enabled for the stations you want to display
- A web server capable of serving static HTML, CSS, and JavaScript

No Node.js, build system, framework, or database is required.

## Configuration

The repository does not contain a real deployment configuration.

Copy the example configuration:

```sh
cp config.js.example config.js
```

Then edit `config.js`:

```js
const DASHBOARD_CONFIG = {
    azuracastUrl: "https://radio.example.com",
    siteTitle: "My Radio Network",
    defaultView: "compact",
    historyLength: 5
};
```

If the dashboard is served from the same origin as AzuraCast, `azuracastUrl` can be empty:

```js
azuracastUrl: ""
```

This makes the dashboard use relative API paths such as `/api/nowplaying`.

The optional display settings are:

- `defaultView`: `"compact"` or `"full"`; selects the view shown when the dashboard first loads. Defaults to `"compact"`.
- `historyLength`: a positive integer controlling how many song-history entries appear in Full view. Defaults to `5`.

For example, set `defaultView: "full"` to start in Full view, or increase `historyLength` to show more history entries. These settings do not prevent users from switching views during a session.

`config.js` is intentionally ignored by Git. Do not put API keys, passwords, tokens, or other secrets in it.

The dashboard automatically uses the favicon configured by the AzuraCast installation. It reads the icon URL from the first station's public page, so this works with either a custom Browser Icon uploaded under Administration → Branding → Custom Assets or AzuraCast's built-in default. If the dashboard is hosted on a different origin, AzuraCast must allow the dashboard origin to fetch that public station page via CORS; otherwise, the dashboard keeps its bundled favicon.

## Deployment

Serve the repository directory as a normal static website. Make sure `config.js` exists alongside `index.html`, `app.js`, and `style.css`.

When the dashboard loads, it discovers the stations exposed by AzuraCast's public now-playing API. There is no station list to maintain in the dashboard configuration.

## CORS

When the dashboard and AzuraCast are hosted on different origins, the AzuraCast installation must allow the dashboard origin to access the required API endpoints.

Same-origin deployment is generally the simplest option because it avoids cross-origin API and SSE configuration.

## Security

This dashboard is a client-side application. It does not provide authentication for AzuraCast.

Do not add private credentials or authenticated AzuraCast API keys to the repository or to `config.js`.

The dashboard is intended to consume AzuraCast's public now-playing and station-facing endpoints. Access to the underlying AzuraCast installation should be secured independently.

## License

MIT License. See [LICENSE](LICENSE) for details.

