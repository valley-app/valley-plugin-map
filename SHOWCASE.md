# Map

## Notes, places and routes on one map

Put your notes, places and routes on an interactive map: pins from note properties, a route planner with an elevation profile, GPX, KML and GeoJSON files, and live maps inside your notes.

![Map page of a small lakeside town with coloured pins for clients, suppliers, lunch spots and photo spots taken from note properties, and the Map pins sidebar listing the four sources with the six clients unfolded](gallery/dark/pins.png)

## Your notes on a map

Map pins turn notes into pins. A pin source matches notes by a property, such as `type: client`, and optionally a folder. It reads each note's address or coordinates and gives the pins their own colour and icon. Addresses are looked up in the background and remembered, so you never type coordinates. The **Map pins** tab lists every source and its notes. A click on a pin opens its note; hovering shows the fields you choose. Add a source with **Add pin source**, and hide one with its eye.

Saved places and routes live in **Favourite places** and **Favourite routes**, sorted into folders with icons and colours. With the Contacts plugin installed, the **Contacts** tab puts people's addresses on the map too.

## Routes with an elevation profile

![A saved walking route from the studio past the library to Pier 7 drawn on the map, the route folders in the left sidebar and the route planner on the right with travel time, distance, waypoints and the elevation profile](gallery/dark/route.png)

The route planner takes a start, stops along the way and a destination. Choose **Drive**, **Walk** or **Bike**, and Map shows the travel time, the distance and an elevation profile with the climb and descent. Drag stops into a new order, save the route into a folder, or export it as **GPX** or **GeoJSON**. Search for a place in the **Search** tab, then use **Directions** to route there or **Save place** to keep it.

## GPX, KML and GeoJSON files

![A GPX file of a run around the lake opened in its own map view, the recorded track drawn over the town](gallery/dark/track.png)

GPX, KML and GeoJSON files in your realm open as maps in their own tabs. Each map fits its file, and a click on a track or point shows its length, climb, elevation, times and the file's own properties. The file is only read, never changed or imported, and the map updates when the file changes.

## Maps inside your notes

![A meeting note with a live map of Pier 7 from a map code block and the walking route from a GPX file embedded below it](gallery/dark/embed.png)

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

[repository]: https://github.com/valley-app/valley-plugin-map
