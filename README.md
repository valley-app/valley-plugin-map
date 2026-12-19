<p align="center">
  <img src="gallery/icon.svg" width="80" height="80" alt="">
</p>

<h1 align="center">Map</h1>

<p align="center">
  Put your notes, places and routes on an interactive map: pins from note properties, a route planner with an elevation profile, GPX, KML and GeoJSON files, and live maps inside your notes.
</p>

<p align="center">
  <a href="https://github.com/valley-app"><img src="https://img.shields.io/badge/Valley-plugin-4163e4" alt="Valley plugin"></a>
  <a href="manifest.json"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fvalley-app%2Fvalley-plugin-map%2Fmain%2Fmanifest.json&query=%24.version&label=version&color=4163e4" alt="Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/valley-app/valley-plugin-map?color=4163e4" alt="License"></a>
</p>

<p align="center">
  <a href="https://github.com/valley-app"><img src="https://github.com/valley-app.png?size=56" width="28" height="28" alt="" align="center"></a>&nbsp;
  A plugin for <a href="https://github.com/valley-app">Valley</a> by <a href="https://github.com/valley-app">valley</a>
</p>

<br>


<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/pins.png">
  <img src="gallery/light/pins.png" alt="Map page of a small lakeside town with coloured pins for clients, suppliers, lunch spots and photo spots taken from note properties, and the Map pins sidebar listing the four sources with the six clients unfolded">
</picture>

## Your notes on a map

Map pins turn notes into pins. A pin source matches notes by a property, such as `type: client`, and optionally a folder. It reads each note's address or coordinates and gives the pins their own colour and icon. Addresses are looked up in the background and remembered, so you never type coordinates. The **Map pins** tab lists every source and its notes. A click on a pin opens its note; hovering shows the fields you choose. Add a source with **Add pin source**, and hide one with its eye.

Saved places and routes live in **Favourite places** and **Favourite routes**, sorted into folders with icons and colours. With the Contacts plugin installed, the **Contacts** tab puts people's addresses on the map too.

## Routes with an elevation profile

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/route.png">
  <img src="gallery/light/route.png" alt="A saved walking route from the studio past the library to Pier 7 drawn on the map, the route folders in the left sidebar and the route planner on the right with travel time, distance, waypoints and the elevation profile">
</picture>

The route planner takes a start, stops along the way and a destination. Choose **Drive**, **Walk** or **Bike**, and Map shows the travel time, the distance and an elevation profile with the climb and descent. Drag stops into a new order, save the route into a folder, or export it as **GPX** or **GeoJSON**. Search for a place in the **Search** tab, then use **Directions** to route there or **Save place** to keep it.

## GPX, KML and GeoJSON files

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/track.png">
  <img src="gallery/light/track.png" alt="A GPX file of a run around the lake opened in its own map view, the recorded track drawn over the town">
</picture>

GPX, KML and GeoJSON files in your realm open as maps in their own tabs. Each map fits its file, and a click on a track or point shows its length, climb, elevation, times and the file's own properties. The file is only read, never changed or imported, and the map updates when the file changes.

## Maps inside your notes

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/embed.png">
  <img src="gallery/light/embed.png" alt="A meeting note with a live map of Pier 7 from a map code block and the walking route from a GPX file embedded below it">
</picture>

Embed a track with `![[Walk to Pier 7.gpx]]`, or show any spot with a `map` code block:

````md
```map
47.3601, 8.5498
zoom: 15
```
````

Both accept a map style (`streets`, `satellite`, `navigation`, `outdoors`), a provider (`free`, `mapbox`) and an appearance (`system`, `light`, `dark`), as in `![[run.gpx|satellite|light]]`. Scrolling the note never zooms the map; use **+** and **−**.

## Your data and the network

- **Your data.** Saved places, routes, their stops, pin sources and the remembered address look-ups are kept in the realm's `.valley/plugins/data/map/`. Pin icons are SVG files in `.valley/assets/icons/map-icon/`, where you can add your own. Map never changes your notes or map files.
- **Free maps, no account.** Out of the box, Map uses free services:
  - Street maps from CARTO (`basemaps.cartocdn.com`, Voyager in light and Dark Matter in dark).
  - Satellite images from Esri World Imagery (`server.arcgisonline.com`).
  - Place search and addresses from OpenStreetMap's Nominatim (`nominatim.openstreetmap.org`). Pin addresses are looked up one at a time, at most one request every 1.1 seconds; a found address is remembered for 7 days, a missing one for 15 minutes.
  - Routes from the FOSSGIS OSRM server (`routing.openstreetmap.de`), with the OSRM demo server (`router.project-osrm.org`) as the fallback for driving.
  - Elevation from Open-Elevation (`api.open-elevation.com`).
- **Optional accounts.** Mapbox (`api.mapbox.com`) adds the Navigation and Outdoors styles, search and routing. OpenRouteService (`api.heigit.org`) adds routing and elevation. Both are connected in Accounts and used only for the roles you give them under Map → **Provider roles**.
- **What is sent.** Map reaches only the hosts above, and sends each one what its request needs: the shown map area for tiles, search text and addresses for search, and the stops of a route for routing and elevation. Search, address, routing and elevation requests to the free services carry the header `User-Agent: Valley-Map (+https://github.com/valley-app/valley-plugin-map)`, as Nominatim's usage policy asks.
- **Credit.** Every map shows its sources: © CARTO and © OpenStreetMap contributors for street maps, © Esri, Maxar, Earthstar Geographics for satellite, and © Mapbox © OpenStreetMap for Mapbox styles. Search data © OpenStreetMap contributors, under the ODbL.
- **The pictures above** show an invented town drawn for this gallery, not a real place.

## Settings

Settings → **Map**:

| Setting | What it does | Default |
| --- | --- | --- |
| **Default basemap** | The map style a new map opens with. | Streets |
| **Default zoom** | The zoom a new map opens at. | 10 |
| **Provider roles** | Which service answers **Place search**, **Routing** and **Elevation**. | Nominatim, OSRM, Open-Elevation |
| **Map pins** | Pin sources: the matching property and folder, address or coordinates, label, hover fields, icon and colours. | Pins on |
| **Embed**, **Codeblock** | Provider, style and appearance for file embeds and `map` code blocks. | Use map settings |
| **Measurements** | Units for distance, elevation, area, speed, pace and coordinates, shared with the whole realm. | Valley's units |

## Commands

Map's commands can be run from the Valley CLI and by automations, among them **Map: Open map**, **Map: Search for a place**, **Map: Plan a route**, **Map: Go to coordinates**, **Map: Distance between two points** and **Map: Save the current route**, plus commands to list, show, update and delete saved places and routes.

## Troubleshooting

- **"Map is offline".** Network access is turned off for Valley; tiles, search and routes need it. Saved places and routes still show.
- **A pin is missing.** Its address has not been found yet, or the note lacks the source's property. Pin addresses are looked up one at a time, so many new notes take a little while. Coordinates (`47.37, 8.54`) never need a look-up.
- **No elevation profile.** A saved route shows its profile once it is planned again: switch the travel mode and back. Otherwise the elevation service did not answer; try again later.
- **The Navigation or Outdoors style is missing.** These styles need a Mapbox account; without one, Map uses Streets.

---

## About this repository

This repository owns Map's interface, backend, dependencies, schemas, tests, translations (English, German, Spanish, French and Simplified Chinese) and compiled releases. It uses Valley manifest API 5 and the injected SDK 8 (vendored `@valley/plugin-sdk` and `@valley/plugin-testkit` 8.4.0, `@valley/plugin-tools` 6.0.0). The plugin may reach only the hosts in `config.json`'s `permissions.network.hosts`; Mapbox and OpenRouteService keys stay in Valley's Accounts.

This is an external plugin and is not bundled with Valley. An installed copy lives in the realm's `.valley/plugins/packages/github/map/` (installed from GitHub) or `.valley/plugins/packages/local/map/` (installed from a local package). Core and external installations run with the same sandbox, permissions, and SDK/IPC contract. Saved plugin data stays in `.valley/plugins/data/map/`.

## Installation

Map is installed from its GitHub repository. In Valley, open Settings → **Plugins** → **GitHub**, choose **Add plugin**, paste `https://github.com/valley-app/valley-plugin-map` into **Repository URL** and choose **Check repository**. Pick a branch under **Branch** (normally `main`) and choose **Install**. The repository includes the compiled plugin, so installation needs neither Git nor npm. Once Map is listed in the Valley Community marketplace, it can also be installed from Settings → **Plugins** → **Community** with **Search community**.

Requires Valley desktop 1.0.0 or later and plugin API v5.

## Use in detail

### Map files

Open `.gpx`, `.kml`, or `.geojson` files in independent, read-only map tabs. Each tab fits its file automatically and provides pan, zoom, fit-to-content, and click-to-inspect feature details. File changes reload the geometry without changing the camera. Opening a file never imports it into saved places or routes.

- GPX: waypoints, routes, and tracks, including disconnected track segments.
- KML: points, paths, polygons with holes, MultiGeometry, and tracks. Linked content, image overlays, and 3D models are omitted with a notice.
- GeoJSON: geometries, features, and feature collections, including multipart geometries and geometry collections. Coordinates must use WGS84 longitude/latitude.

GPX and KML files are read by a WebAssembly module written in Rust (`src/wasm/`), which turns the file into the map's features in one pass instead of building and walking a document tree: about 4× faster for a 2 MB file and 9× for a 20 MB track. It returns exactly what the JavaScript parser in `src/mapFile.ts` returns, which stays the reference and takes over for files above 20 million characters (the module's 64 MiB memory), for hosts without WebAssembly, and for the rare constructs the module hands back. GeoJSON uses the browser's native JSON parser.

Rendering uses the configured basemap. Authored simplestyle colours, widths, and opacities (including converted KML styles) are kept; unstyled features use Map's route colour. Feature details show the geometry, coordinates, elevation, length, climb, and start/end times, followed by the file's own properties; styling and converter bookkeeping are hidden and descriptions are displayed as plain text. Files are never modified. Existing route import/export commands are unchanged.

### Appearance and details

The round control on the map switches between Light and Dark only. System, which follows Valley's appearance, is chosen in the right-sidebar Map mode field; both controls show the same mode. On the map page, the footer's Coordinates and Address describe the same point as the header, the map centre.

### Map pins

Map pins settings offers searchable source cards with chevrons for expandable details, folder filtering, coordinate or address properties, labels, and hover fields. Switching between the default address and coordinate modes also updates the default property name; custom property names are retained.

Settings and the left sidebar share the saved source order; drag the grips or use their arrow keys to reorder. Each source list has a standard-height header with an All sources visibility switch. Hidden and empty source definitions remain saved.

Pin artwork lives in `.valley/assets/icons/map-icon/`. The 27 bundled SVGs are added only when missing, preserving user edits. Add your own SVG files there, then choose them with the source's icon button. The searchable picker offers Open icon folder and Refresh; SVG edits update the sidebar and map pins. Invalid SVGs are reported and executable or external SVG content is removed before rendering.

### Contacts

With the Contacts plugin installed, the sidebar's Contacts tab lists every contact with its addresses. Each has an eye; the bar's eye hides or shows them all. Contacts whose eye is closed or whose address is not located yet are greyed out. Addresses picked from a suggestion in Contacts are placed at once; typed addresses are located by Map's address search like note pins. Each address shows its label (Home, Work…), and the tab carries the Contacts plugin's icon. A click shows the contact on the map, a double click opens it in Contacts.

### Package

- `manifest.json`: readable English identity, version, and paired `author` / `authorUrl` arrays.
- `config.json`: runtime entry points, permissions, contributions, and storage declarations.
- `src/`: plugin interface and background engine.
- `src/tabs/<tab>/`: the left sidebar's built-in tabs, one folder each (`search`, `favorite-place`, `favorite-route`, `note-pin`); each exports a `MapTab` description that `src/tabs/index.ts` lists.
- `src/wasm/`: the GPX/KML reader in Rust (built to `runtime/assets/mapfile.wasm`, declared in `config.json` under `runtime.wasm`).
- `locales/`: English, German, Spanish, French, and Simplified Chinese catalogs.
- `tests/`: package-owned checks using the portable SDK testkit.
- `runtime/`: compiled installation artifact, including the package’s locale catalogs.
- `vendor/`: pinned SDK, testkit, and build-tool archives for independent development.

The package’s `manifest.name` and `manifest.description` catalog entries translate its identity, including while disabled. Missing translations fall back to this package’s English catalog. A plugin never falls back to Valley’s catalog or another plugin’s catalog.

### Development and releases

Use Node 24.19.0 and npm 11.17.0, and Rust from `rustup` (the toolchain pinned in `rust-toolchain.toml`) with binaryen's `wasm-opt` at the version plugin-tools names. From this repository, run:

```sh
npm ci
npm run check
```

The standalone rendering check uses synthetic in-memory files in a sandboxed browser frame and the compiled map runtime. It does not launch the application or access a realm:

```sh
npm run build
npx playwright install chromium
npm run test:render
```

To use an installed Chrome instead, run `MAP_TEST_BROWSER_CHANNEL=chrome npm run test:render`. The browser uses a temporary isolated profile; all external requests are blocked. The check verifies points, lines, polygon holes, track gaps, feature details, independent tab controls, file updates, and cleanup in light and dark themes, and saves screenshots to a temporary directory.

The check validates types and package boundaries, builds the file reader twice (the bytes must match each other and the `sha256` in `config.json`), runs the package tests, including `tests/mapFileReader.test.ts`, which requires the module to answer every fixture exactly like the JavaScript parser, and rebuilds `runtime/`. After a reader change, commit the digest the build reports. It requires no Valley source checkout. Keep the rebuilt runtime, locale files, dependency lock, and vendored tools with each release. Increment the package and manifest versions together.

Valley release maintainers explicitly import the compiled artifact into the application’s `plugins.lock.json`; building Valley does not build or read this repository. All privileged work uses declared SDK capabilities, authenticated IPC, and explicit grants. Disabling or unloading the plugin releases its subscriptions and resources.

Measurements in Map settings updates shared realm units for distance, elevation, area, large area, speed, pace, and coordinates. Changes apply live across map views and other plugins without moving the map camera.

### Maps sidebar extensions

The `map.sidebarTab@1.0.0` extension lets other plugins add an icon and a panel through Valley interop IPC. Declare it in `provides`, keep a self-contained copy of `src/sidebarContract.ts`, and publish a descriptor with `id`, `label`, SVG path icon, `getSnapshot`, `subscribe` and async `run`. Snapshots contain fields, actions, result rows, busy/error/status text. Optional `setActive` lets a provider suspend polling when its tab is hidden. Unregister and release timers on plugin disposal. The SBB plugin uses this contract.

Drag sidebar icons or use Alt+Left/Right to reorder. `sidebarTabOrder` persists through the settings SDK and retains positions for temporarily disabled plugins. Wheel scrolling over a Markdown map fence scrolls the note; map zoom controls remain explicit. Geographic file views use the host breadcrumb only; read-only status appears in Info.

### Embedded maps

Settings → Map → Embed and Codeblock each have independent provider, map style, and appearance defaults. File embeds accept pipe overrides: `![[route.gpx|satellite|mapbox|light]]` (also KML and GeoJSON). Supported styles are `streets`, `satellite`, `navigation`, and `outdoors`; use `free` or `mapbox` as the provider and `system`, `light`, or `dark` for appearance. A missing or unusable account falls back to free maps; navigation and outdoors then use streets.

Map code blocks accept the same pipe options after coordinates or in the fence metadata, and named lines:

```map
47.3769, 8.5417
zoom: 14
style: satellite
provider: mapbox
theme: light
```

Scrolling the note preserves a static copy of the last map while its interactive renderer is suspended. Drag to pan and use the +/− controls to zoom. Wheel scrolling moves the note without zooming the map.

### Workflow integration

The backend explicitly registers its supported blocks through `registerWorkflowContribution`. Workflow calls the owning operations with their original authentication, cancellation, grants, revisions, and receipts. The catalogue publishes Draft-07 parameter and port contracts; credential administration and approval bypasses are excluded. Workflow availability is configured separately in Workflow → Plugins. Existing account, connection, and profile settings remain owned by this plugin.

Workflow output collections are explicit: `listConnections` → `$.connections`, `geocode` → `$.places`, `reverseGeocode` → `$.places`, `elevation` → `$.elevations`, `public.search` → `$.json`, `public.route` → `$.json.routes`, `public.elevation` → `$.json.results`. Selectors are relative to each execution item’s `json`. Route coordinates remain geometry inside a single route and have no collection selector. Public route alternatives and elevation results have explicit selectors; a reverse lookup remains a single result.

## License

MIT, see [LICENSE](LICENSE).
