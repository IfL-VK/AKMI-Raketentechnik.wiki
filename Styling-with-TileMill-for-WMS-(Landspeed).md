
### Styling

Organize your style in classes `.` not IDs (`#`).

### Layer

Import layers: Make sure your projection is set on every layer, otherwise the landspeed server will not start up.

### Fonts

?

### Export

"Export" > "Mapnik XML File"

### Startup server with your exported Mapnik XML file

`./server.js ../../Downloads/LeipzigProject.xml`

For more, see [WMS Server mit node.js](https://github.com/IfL-VK/AKMI-Raketentechnik/wiki/WMS-Server-mit-node.js)

### Caveats

 * Make sure all your `Datasource` layers have their projection attribute set, e.g.:
   <pre>`<Parameter name="type">shape</Parameter>`</pre>
 * Make sure all your `Layers` have their type parameter set, e.g.: for .shp layers:
   <pre>`<Layer name="leipziggermany2" srs="+proj=longlat +ellps=WGS84 +datum=WGS84 +no_defs">`</pre>