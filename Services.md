## Map service
### Command
The following command was used to create the Controller in Node.js (Sails): 
sails generate controller map name size
### Methods
* **Size**: Returns the width and the height (x, and y) as a json object to the client. The dimensions specify the number of tiles to render in the map.
* **Name**: (WIP)  

### JSON Calls
* **Size**: GET request to `http://server/map/size/`
* **Name**: GET request to `http://server/map/name/`
