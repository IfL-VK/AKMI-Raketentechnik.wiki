# Dokumentation

## Ziel:

 * Ein WMS aufsetzen nach eigenem Kartenstil aufsetzen - [Check!] 12.05
 * MB Tiles Server aufsetzen ..
 * Terminal basierte Generierung von Mapnik XML Stylefiles
 * Dateiverzeichnisstruktur für CartoCSS und Shapefiles einrichten

## Einstieg

 * node - javascript runtime environment
 * npm install - node package manager
 * package.json - verifizierbar
 * linux - terminal und unix crash kurs
 * git - this
 * geoserver - weboberfläche, WFS

### Node Modules

 * carto - node library mapnik stylesheet compiler (can convert tilemole project file: .mml)
 * millstone - middleware for map styles and datasources
 * osm2shp - java tool to convert osm data to shapefile
 * landspeed - node http server and mapnik renderer ? (XMLs + Shapes)
 * TileMill - gui to edit cartocss

## Goals achieved

 * Setup Network ;)
 * Setup TileMill on all laptops
 * Looked at CartoCSS language and filters
 * Looked at Mapnik XML Stylefile - combines datasources Layer & Style
 * Started to write overview on dataformats (of interest for us)
 * Generate some maps
 * ..

## Open goals

 * Setup server
 * Write ifl base style in cartocss to be used in some generic web-application
 * 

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
 