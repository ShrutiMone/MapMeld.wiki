## 🛠️ Developer Guide
### Tech Stack

Frontend: React + Tailwind + Bootstrap

Mapping: Leaflet

Map Data: Stored in the form of layers, as a JSON Object

File Structure
/src
  /assets       -> Favicon
  /components   -> UI components (sidebar, popup, controls)
  /data         -> Built-in and default maps
  /pages        -> UI Pages - AboutPage, HowToUsePage and MapPage

Add a New Built-in Dataset

Place your GeoJSON in /src/maps/.

Import it into mapsConfig.js.

Add metadata (name, type, category).

Restart the app → dataset appears in the Built-in Maps list.