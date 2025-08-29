## 🛠️ Developer Guide
### Tech Stack

Frontend: React + Tailwind + Bootstrap

Mapping: Leaflet / MapLibre

Data: GeoJSON

File Structure
/src
  /components   -> UI components (sidebar, popup, controls)
  /maps         -> Built-in datasets (GeoJSON files)
  /utils        -> Helpers for map rendering

Add a New Built-in Dataset

Place your GeoJSON in /src/maps/.

Import it into mapsConfig.js.

Add metadata (name, type, category).

Restart the app → dataset appears in the Built-in Maps list.