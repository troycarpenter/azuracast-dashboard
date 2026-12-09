<img src="favicon.svg" alt="" width="100" height="100" />

# AzuraCast Dashboard

A lightweight, framework-free web dashboard for [AzuraCast](https://www.azuracast.com/).

The dashboard provides:

- Station selection and playback
- Multiple AzuraCast server configurations with per-visitor server selection
- Compact and full views, with independent preferences per server
- Current song, artist, artwork, progress, and next track
- Song history (in full view)
- Song requests (in full view)
- Real-time now-playing updates using AzuraCast's SSE feed
- Accurate per-track elapsed time for live streams
- Browser Media Session integration for compatible devices and vehicle head units
- A "Go-Live" button to resync audio and metadata after pausing

## Requirements

- One or more existing AzuraCast installations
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
    servers: [
        {
            id: "main-radio",
            url: "https://radio.example.com",
            siteTitle: "My Radio Network",
            defaultView: "compact",
            historyLength: 5
        },
        {
            id: "secondary-radio",
            url: "https://another-radio.example.com",
            siteTitle: "Another Radio Network",
            defaultView: "full",
            historyLength: 10
        }
    ]
};
```

Each entry in `servers` defines one AzuraCast installation:

- `id`: required, unique, stable identifier. Use letters, numbers, hyphens, and underscores. Keep it unchanged if the server URL changes so saved preferences remain associated with that server.
- `url`: AzuraCast base URL. Leave it empty when the dashboard is served from the same origin as AzuraCast.
- `siteTitle`: text shown in the browser title, dashboard heading, and server selector.
- `defaultView`: `"compact"` or `"full"`; initial view until the visitor chooses a different view.
- `historyLength`: positive integer controlling the number of song-history entries shown in Full view.

The first server in the array is the default. It is selected when a visitor has no saved active-server preference or their previously selected server is no longer configured.

Each visitor's active server and per-server view preference are saved in that browser's `localStorage`. Configured `defaultView` and `historyLength` values are used until saved preferences override them. History length is stored per server for future customization, but it does not currently have a user-facing control.

### Backward compatibility and migration

Existing deployments do not need to change their configuration to use this version. The previous single-server format remains supported:

```js
const DASHBOARD_CONFIG = {
    azuracastUrl: "https://radio.example.com",
    siteTitle: "My Radio Network",
    defaultView: "compact",
    historyLength: 5
};
```

With this format, the dashboard treats the configuration internally as a one-entry server list, assigns that server the ID `default`, and hides the server selector. You can keep using this format indefinitely if you only have one server.

When you are ready to add another server, migrate the existing settings into the new `servers` array. Put the existing server first and **keep its ID as `default`** if you want visitors to retain their saved active-server selection and per-server preferences:

```js
const DASHBOARD_CONFIG = {
    servers: [
        {
            id: "default",
            url: "https://radio.example.com",
            siteTitle: "My Radio Network",
            defaultView: "compact",
            historyLength: 5
        },
        {
            id: "secondary-radio",
            url: "https://another-radio.example.com",
            siteTitle: "Another Radio Network",
            defaultView: "full",
            historyLength: 10
        }
    ]
};
```

Then append the remaining servers, giving each a unique stable ID. The first entry remains the default; no default flag is needed. The server selector appears automatically when at least two servers are configured.

The server ID is the key used to associate saved preferences with a server; the URL is not used for that purpose. If you give the existing server a different ID during migration (for example, changing `default` to `main-radio`), its previous saved preferences will not be carried over to the new ID. Visitors will instead get the configured defaults for that ID. Changing a server's URL while keeping its ID does preserve its saved preferences.

In short: keep your current single-server configuration as-is until you need multiple servers. When you migrate, put the existing server first and retain its ID `default` to make the transition seamless for returning visitors.

`config.js` is intentionally ignored by Git. Do not put API keys, passwords, tokens, or other secrets in it.

Favicon / branding — swap /favicon.svg and any station-specific styling/colors in the stylesheet if you want branding distinct from the original.


If you have a station website, listening page, embedded player, or stream URL but aren't sure which AzuraCast base URL to use, [AzuraCast Server Discovery](https://github.com/troycarpenter/azuracast-server-discovery) can help identify and verify the server URL for your dashboard configuration.

## Deployment

Serve the repository directory as a normal static website. Make sure `config.js` exists alongside `index.html`, `app.js`, and `style.css`.

When the dashboard loads, it discovers the stations exposed by the active AzuraCast server's public now-playing API. There is no station list to maintain in the dashboard configuration.

## CORS

When the dashboard and AzuraCast are hosted on different origins, the AzuraCast installation must allow the dashboard origin to access the required API endpoints.

The most common problem if CORS is not configured properly at the server is that song requests will not work.  If you do not own the server, it is likely you will have to live with this.

Same-origin deployment is generally the simplest option because it avoids cross-origin API and SSE configuration.

## Security

This dashboard is a client-side application. It does not provide authentication for AzuraCast.

Do not add private credentials or authenticated AzuraCast API keys to the repository or to `config.js`.

The dashboard is intended to consume AzuraCast's public now-playing and station-facing endpoints. Access to the underlying AzuraCast installation should be secured independently.

## License

MIT License. See [LICENSE](LICENSE) for details.
