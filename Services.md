## Map service
### Command
The following command was used to create the Controller in Node.js (Sails): 
`sails generate controller map name size` 
This creates automatically a controller with the 2 methods mentioned below.
### Methods
* **Size**: Returns the width and the height (x, and y) as a json object to the client. The dimensions specify the number of tiles to render in the map.
* **Name**: (WIP)  

### JSON Calls
* **Size**: GET request to `http://server/map/size/`
* **Name**: GET request to `http://server/map/name/`

### Client-side files
* `assets/js/svc/map_delegate.js` - This file contains a basic object which uses jquery to make service calls to the server. To call the map service from the client, include the file above and the following code snippet:  

    md = new MapDelegate();  
    //calls the 'size' method service  
    md.size(function(response)) {  
      alert("I've received my response!, the map has " + (response.x * response.y) + " tiles!");
    }