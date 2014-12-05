# Workshop#01 - 04-12-2014

## Spontan formulierte Ziele:

 * Ein WMS aufsetzen nach eigenem Kartenstil aufsetzen - [Check!] 12.05
 * MB Tiles Server aufsetzen - [Check!] 15.35
 * Terminal basierte Generierung von Mapnik XML Stylefiles - In progress
 * Dateiverzeichnisstruktur für CartoCSS und Shapefiles einrichten - 
 * .. 

## Einstieg

 * Node.js - javascript runtime environment [Install Node on Ubuntu](http://howtonode.org/how-to-install-nodejs)
 * npm install - node package manager
 * package.json - verifizierbar
 * linux - terminal und unix crash kurs
 * git - this

## Goals achieved

 * Setup Network ;)
 * Setup TileMill on all laptops
 * Looked at CartoCSS language and filters
 * Looked at Mapnik XML Stylefile - combines datasources Layer & Style
 * Started to write overview on dataformats (of interest for us)
 * Sketch of production Pipeline
 * Introduction to set of available tools
 * WMS Server [Doku](https://github.com/IfL-VK/AKMI-Raketentechnik/wiki/WMS-Server-mit-node.js)
 * Styling mit TileMill für landspeed.js [Doku](https://github.com/IfL-VK/AKMI-Raketentechnik/wiki/Styling-with-TileMill-for-WMS-(Landspeed))

## Open goals

 * Setup VM
 * Write ifl base style in cartoCss to be used in some generic web-application
 * Write list of more base map styles

## Dataformats

 * Shapefile: .shp (Geometries), .dbf (Attributes), .shx (Some Index-file?)
 * Webformats: TopoJSON (Minified GeoJSON), GeoJSON
 * .mbtiles = SQLite Database
 * ..


## Datenquellen

Liste von interessanten Datenquellen für die Generierung von Tiles.

 * http://www.mapzen.com/metro-extracts/ - 24 Hour OSM Data as Shapefiles  / Many Layers
 * Natural Earth - Konstante, Weltkartendaten


## Offene Fragen / No's / Was Heute nicht wichtig war

 * No cleanup of datasources needed
 * No .sld 
 * No mapcss introduction
 * ..
 