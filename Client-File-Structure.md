In Sails.js it is possible to create View (with the extension .ejs) in the main view folder. However, for single-page apps, it could be also convenient to store a standard .html page in the "assets" Sails.js folder (e.g. named index.html). This is also good if you want to decouple the client page from the server, which is my case.
Then, by removing the default "homepage.ejs" view which comes with every Sails.js installation, once you start Sails.js, it will default to your index.html instead. So by basic file structure is:

### Client:
(Sails App root folder)  
==> `assets/` (Folder to store all static content)  
====> `Index.html` (Main page with the isometric map)  
====>  `styles/` (Folder with all the css files required)  
====>  `js/` (Folder with all the client-scripts required for the app to work)

### Server:
(no files so far, as I am first concentrating on setting up the isometric map features, will add Node.js scripts later for the server side).