## 🛠️ Developer Guide
### Tech Stack

Frontend: React + Tailwind + Bootstrap

Mapping: Leaflet

Map Data: Stored in the form of layers, as a JSON Object

### File Structure
`/src`  
| -  `/assets`       -> Favicon  
| -  `/components`   -> UI components (sidebar, popup, controls)  
| -  `/data`         -> Built-in and default maps  
| -  `/pages`        -> UI Pages - AboutPage, HowToUsePage and MapPage  
| -  `App.js`        -> Main file of the Reach application  

### Add a New Built-in Map/Dataset

Add a layer corresponding to the dataset in the variable `builtInMapsData` in `/src/data/layersData.js`. If the new dataset consists of an image file, place the file inside `/src/data/images` and import and use it accordingly in `layersData.js`