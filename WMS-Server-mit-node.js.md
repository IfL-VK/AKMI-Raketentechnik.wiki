# Aufsetzen eines WMS Servers mit Hilfe von node.js + mapnik

## Setup (node, mapnik + landspeed.js)

* [Install Node on Ubuntu](http://howtonode.org/how-to-install-nodejs)
* `git clone https://github.com/mapbox/landspeed.js.git`
* `cd landspeed.js`
* `npm install`

Bei Installationsproblemen:

* Version checken: `node -v` , ggf. Upgrade
* ..

## Usage

**Eine Demo zum Einstieg.**

Es liegt eine shape file namens `world_latlon.shp` im Ordner `landspeed.js/demo/data`.

**Server starten und HTML Datei (inkl. mapping library) aufrufen:**

Im Verzeichnis `/landspeed.js` folgendende Befehlskette:

`xdg-open demo/leaflet.html && ./server.js demo/world_latlon.xml`

* [Hinweis xdg-open](http://linux.die.net/man/1/xdg-open)

## Erläuterungen 

### tilemill + landspeed.js

* tilemill starten, Projekt anlegen, Daten reinladen
* Layout der Karte [siehe Styling with TileMill](https://github.com/IfL-VK/AKMI-Raketentechnik/wiki/Styling-with-TileMill-for-WMS-(Landspeed)) 
* Export als `Mapnik XML`
* Übergabe der exportierten Mapnik XML an: `server.js <MapnikFile>`

