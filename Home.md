AKMI-Raketentechnik
===================

## [1. Treffen, 04. Dezember 2014](https://github.com/IfL-VK/AKMI-Raketentechnik/wiki/Dokumentation-Workshop%2301---04-12-2014)

### Thema des Treffens: OSM, Rendering Engines und TileMap Server

#### Ziel des Treffens: 

- Bereitstellung eines TileMap-Servers als Testumgebung zum einbinden in die tambora.org Developer-Seiten, _am Beispiel_ der im tambora-Projekt geforderten Tiles.

Dazu gehört dann auch (nach den erklärten Zielen der AKMI) die Dokumentation zur _Erstellung_ und _Bereitstellung_ maßgeschneiderter
- Bitmap-Tiles auf Basis vorgefilterter OSM-Teilmengen (Regionen, Flüsse, etc.) in verschiedenen Projektionen
- evtl. Geometrien auf Basis vorgefilterter OSM-Teilmengen (Shapefiles, GeoJSON, etc.)
- Stile für das Rendering mittels  Mapnik (TileMill und/oder über Mapnik XML)
- Schriftliche Zusammenfassung des neuestens Wissensstands im AKMI, speziell über
   - die erlernte und generell verfügbare OSM-Tools mit Kurzinfo über deren Einsatzzwecke
   - Möglichkeitsbeschreibung zur Zusammenführung verschiedener kartographischer Basisdatensätze <br/>
   (z.B. mittels Mapnik?) sowie 
   - Dokumentation der diversen Datenquellen (mit detaillierten praktischen Infos zur Datenquelle wie z.B. Aktualisierungszeitraum, Abgedeckter Bereich, Besonderheiten der Datenquelle, etc..)
   - Dokumentation zu dem konzipierten (bzw. dann vielleicht auch schon implementierten) "System zur fortlaufenden Aktualisierung" der Renderings mittels Systemprogrammierung (Shell üder Python) <br/>
- in Form einer übersichtlichen HTML-Seite anzufertigen.

### Themensammlung

* Mapnik Rendering Engine - Nutzungshinweise
* Recherche und Kurzvorstellung zu Webserver Setups (Caching, Best Practices?)
* Recherche und Kurzvorstellung zu den diversen verfügbaren/offenen Quellen kartographischer Basisdaten
* Kurze Einführung in Systemprogrammierung mit Shell oder Python zur fortlaufenden Aktualisierung der Tiles
* ...

#### Weitere Quellen

Blogbeitrag über Schummerung mit Mapnik und CartoCSS (via Tile Mill)
"This works in the development version of TileMill which is leveraging the [raster-colorizer](https://github.com/mapnik/mapnik/wiki/RasterColorizer), a functionality added to Mapnik by the Koordinates team." [Link zum Artikel](https://www.mapbox.com/blog/tilemill-raster-colorizer/#sts=TileMill%20Colorization)

### Installationsempfehlung

* Ubuntu 14.04.1 LTS auf euren Laptops
*  ...

### Themenwahl

#### Sebastian K
* Filterung und Extraktion (Bitmap und Vektor) von OSM Teilmengen unter Einsatz von Osmosis <br/>
  http://wiki.openstreetmap.org/wiki/Osmosis
* Interessant? https://github.com/Ahlzen/TopOSM

#### Sebastian S
* Schummerung - was geht mit GDAL und Mapnik?
* NaturalEarth für die oberen Ebenen (Vektor, DGM). Detailliertere Geländemodelle? Übergang? Maßstabsebenen?
* Erfahrungen Sebastian L? (klang so)
* Multiscale mapping design?, see @[ScaleMaster](http://www.personal.psu.edu/cab38/ScaleMaster/)

#### Malte
* Vorstellung von Mapnik XML Stylefiles / Vorstellung der Ausdrucksmöglichkeiten dieser <br/>
  Hintergrund: Mapnik XML Stylefiles könenn mithilfe von TileMill erstellt werden, eventuell sind die Ausdrucksmöglichkeiten von Mapnik XML Stylefiles jedoch größer.)