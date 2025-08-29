[Getting Started](https://github.com/ShrutiMone/MapMeld/wiki/Getting-Started)  |  [Using MapMeld](https://github.com/ShrutiMone/MapMeld/wiki/Using-MapMeld)  |  [Built-in Maps](https://github.com/ShrutiMone/MapMeld/wiki/Built%E2%80%90in-Maps-Library)  |  [Examples](https://github.com/ShrutiMone/MapMeld/wiki/Examples-and-Case-Studies)  |  [Developer Guide](https://github.com/ShrutiMone/MapMeld/wiki/Developers'-Guide)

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

### 🤝 Contributing

We welcome contributions!<br>
How to Contribute<br>
Fork the repo.<br>
Create a new branch.<br>
Add your feature or fix.<br>
Submit a Pull Request.<br>

### ➕ Good First Tasks

* Add a new dataset (GeoJSON).
* Improve the UI for layer management.
* Fix bugs (check Issues).

### ❓ FAQ & Troubleshooting

Q: My map is not loading!<br>
Check your internet connection.
Verify the dataset format (.geojson only).

Q: Why is the background turning black when popups appear?

This happens due to overlay CSS. Fix by adjusting .modal-backdrop opacity in styles.

Q: GitHub Pages deployment not working?

Make sure the repo is public.

In Settings → Pages, set branch to main and folder to /root.

### 🙌 Credits & License

Built with React + Leaflet/MapLibre.

Data sources: Forest Survey of India, OpenStreetMap, India Water Resources.

License: MIT – free to use, modify, and share.