## Data formats

- GeoJSON
  - [Spec](https://geojson.org/geojson-spec.html) / [RFC 7946](https://datatracker.ietf.org/doc/html/rfc7946)
- [TopoJSON](https://github.com/topojson/topojson)
  - Extension of GeoJSON that encodes topology. Rather than representing geometries discretely, geometries in TopoJSON files are stitched together from shared line segments called arcs.
  - [Spec](https://github.com/topojson/topojson-specification)
  - Sources
    - World / all
      - [Highcharts - Map Collection](https://code.highcharts.com/mapdata/) (TopoJSON and GeoJSON)
    - World
      - [World Atlas TopoJSON](https://github.com/topojson/world-atlas)
        - [Visionscarto revision](https://github.com/visionscarto/world-atlas) ([explanation](https://observablehq.com/@visionscarto/world-atlas-topojson))
    - US
      - [U.S. Atlas TopoJSON](https://github.com/topojson/us-atlas) ([jsdelivr example](https://cdn.jsdelivr.net/npm/us-atlas@3/counties-albers-10m.json)) converted from [Census Bureau’s](http://www.census.gov/)[cartographic boundary shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/carto-boundary-file.html) (2017 edition).  Unprojected and albers projected
    - UK
      - https://github.com/gicentre/data/tree/main/uk
    - Germany
      - https://github.com/AliceWi/TopoJSON-Germany
    - France
      - https://france-geojson.gregoiredavid.fr/
    - Italy
      - https://github.com/openpolis/geojson-italy
    - Netherlands
      - https://cartomap.github.io/nl/
    - Belgium
      - https://github.com/bmesuere/belgium-topojson
    - https://github.com/nvkelso/natural-earth-vector/tree/master/geojson
    - Latin America (Peru / Ecuador)
      - https://github.com/ccalobeto/latam-atlas
- [Shapefiles](https://en.wikipedia.org/wiki/Shapefile) (SHP)
  - Sources
    - https://datacatalog.worldbank.org/search/dataset/0038272/World-Bank-Official-Boundaries
    - https://hub.arcgis.com/search?collection=Dataset
    - https://www.census.gov/geographies/mapping-files.html
    - https://www.statsilk.com/maps/download-free-shapefile-maps
    - https://www.naturalearthdata.com/downloads/
      - https://github.com/nvkelso/natural-earth-vector
- KML / KMZ
  - Google Earth / Maps
- GPX / GML
- DXF / DGN

### Convert
- https://mapshaper.org/
- https://mygeodata.cloud/converter/
- https://github.com/calvinmetcalf/shapefile-js

## Geocoding (address lat/long)
- https://www.geocod.io/
- https://docs.mapbox.com/api/search/geocoding/
- https://developers.google.com/maps/documentation/geocoding
- https://radar.com/
- https://aws.amazon.com/pm/location/
- https://www.here.com/platform/geocoding

## Articles
- [Introduction to GeoJSON](https://imfeld.dev/writing/introduction_to_geojson)
- [Loading Geographic Data in a Format You Can Actually Use](https://imfeld.dev/writing/loading_geographic_data_in_a_format_you_can_actually_use)
- [Administrative and Statistical Regions in Geospatial Analysis](https://imfeld.dev/writing/administrative_and_statistical_regions_in_geospatial_analysis)
- [Hands-On Data Visualization](https://handsondataviz.org/)
  - [Chapter 13 Transform Your Map Data](https://handsondataviz.org/transform.html)


## Datasets
- https://observablehq.com/@observablehq/us-geographic-data
- [vega-datasets](https://github.com/vega/vega-datasets)
- https://www.zillow.com/research/data/
- https://github.com/mhkeller/layercake/tree/main/src/_data
- Cartographic Boundary Files
  - [Diagram](https://www2.census.gov/geo/pdfs/reference/geodiagram.pdf)
  - https://www.census.gov/geographies/mapping-files.html
  - https://www.census.gov/programs-surveys/geography/guidance/geo-areas/zctas.html
  - https://www.census.gov/geographies/mapping-files/time-series/geo/cartographic-boundary.html
  - https://www.census.gov/geographies/mapping-files/time-series/geo/carto-boundary-file.html
  - https://github.com/topojson/us-atlas/blob/master/prepublish 
  - https://mapshaper.org/
  - [How to turn your data into TopoJSON for mapping with D3](https://github.com/jsoma/d3-topojson-data-guide/blob/master/README.md)
  - https://www.baruch.cuny.edu/confluence/display/geoportal/ESRI+USA+Data
  - https://github.com/gweissman86/three_digit_zips
  - https://www.statsilk.com/maps/convert-esri-shapefile-map-geojson-format
  - Core-Based Statistical Area (CBSA)
    - https://en.wikipedia.org/wiki/Core-based_statistical_area
    - https://www.census.gov/geographies/reference-files/time-series/demo/metro-micro/delineation-files.html
    - https://observablehq.com/@swoloszynski/us-metro-areas-topology
    - https://observablehq.com/d/3f1f9c36deecc03b
  - Hospital Referral Region (HRR) / Hospital Service Area (HSA)
    - https://observablehq.com/@flixpar/region-selection-choropleth
    - https://data.cms.gov/summary-statistics-on-use-and-payments/medicare-geographic-comparisons/medicare-geographic-variation-by-hospital-referral-region
    - https://data.cms.gov/summary-statistics-on-use-and-payments/medicare-geographic-comparisons
- European nomenclature of territorial units for statistics
    - https://observablehq.com/@visionscarto/nuts
  - School districts
    - https://nces.ed.gov/programs/edge/Geographic/DistrictBoundaries
    - https://nces.ed.gov/programs/edge/geographic/schoollocations
    - https://www.census.gov/programs-surveys/sdrp/updates/school-district-boundaries.html
    - https://observablehq.com/@krwarner/force-directed-school-district-map
- [The World Bank](https://datacatalog.worldbank.org/search/dataset/0038272/World-Bank-Official-Boundaries)
- [ArcGIS Hub](https://hub.arcgis.com/search?collection=Dataset)
- https://public.opendatasoft.com/

- https://observablehq.com/@visionscarto/geo
- https://observablehq.com/@mbostock/ancestry-by-u-s-county
- https://www.geonames.org/
  - https://download.geonames.org/export/dump/
  - https://www.npmjs.com/package/cities-with-1000
- https://www.statsilk.com/open-data/sources-global-open-data-national-regional-and-city-levels-links-public-databases
- https://www.maptiler.com/countries/

### Boundaries
- Country
- Region
- State
- County
- Zip code
  - [USA ZIP Code Boundaries](https://www.arcgis.com/home/item.html?id=d6f7ee6129e241cc9b6f75978e47128b#)
  - https://observablehq.com/@pbogden/zip-codes
    - https://pbogden.github.io/single/data/zips.json
  - https://simple.wikipedia.org/wiki/List_of_ZIP_Code_prefixes
  - https://faq.usps.com/s/article/ZIP-Code-The-Basics
  - https://en.wikipedia.org/wiki/ZIP_Code
- [Core-Based Statistical Area (Metro area)](https://www.census.gov/geographies/reference-files/time-series/demo/metro-micro/delineation-files.html)
  - [example](https://observablehq.com/@swoloszynski/us-metro-areas-topology)
  - [example 2](https://observablehq.com/d/3f1f9c36deecc03b)
- [Hospital Referral Region (HRR)](https://data.cms.gov/summary-statistics-on-use-and-payments/medicare-geographic-comparisons/medicare-geographic-variation-by-hospital-referral-region)
    - [example](https://observablehq.com/@flixpar/region-selection-choropleth)
  - https://simplemaps.com/data/us-zips
  - https://data.dartmouthatlas.org/supplemental/
- Climate Divisions (NOAA)
  - https://www.ncei.noaa.gov/access/monitoring/reference-maps/conus-climate-divisions
  - https://observablehq.com/@ktrudeau/find-your-climate-division
  - [Köppen-Geiger Climate Zones](https://observablehq.com/d/c53692a3dda5253e)
  - [Climate Change triggered transition in the US](https://observablehq.com/@designyk/climate-change-triggered-transition-in-the-us)
- US congressional districts
  - https://observablehq.com/@iashishsingh/find-us-congressional-district
  - https://observablehq.com/@krwarner/force-directed-congressional-district-map
  - https://www.amcharts.com/demos/us-congressional-districts/
- Timezones
  - https://www.naturalearthdata.com/downloads/10m-cultural-vectors/timezones/
  - https://github.com/evansiroky/timezone-boundary-builder
    - [releases](https://github.com/evansiroky/timezone-boundary-builder/releases)
  - https://geocode.earth/data/boundary/timezone/

### City names
- US
  - https://github.com/plotly/datasets/blob/master/us-cities-top-1k.csv/ (1k)
  - https://simplemaps.com/data/us-cities (30k - 109k)
- World
  - https://simplemaps.com/data/world-cities (43k - 4.4M)

### Roads, Interstates, and Highways
- https://catalog.data.gov/dataset?res_format=HTML&_metadata_type_limit=0&q=%22Federal+Highways%22
- https://catalog.data.gov/dataset/gps-roads/resource/b6ec6509-f91f-4a67-b031-3719a8e95050
- https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/Transportation/MapServer/3
- http://www.mattdzugan.com/highways/
  - https://github.com/mattdzugan/Control-Cities
  - https://observablehq.com/@ambassadors/mapping-the-cities-of-us-highway-signs
- https://gist.github.com/sujinleeme/a63b64ade1609f9641e29b7d7479dd6b

### Collections
- https://github.com/plotly/datasets
- https://eric.clst.org/tech/usgeojson/

## Other
- Earthquakes
  - https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php
- Airline
  - [Global airline routes data](https://github.com/Jonty/airline-route-data)
    - https://observablehq.com/@benoldenburg/global-airline-routes
- http://geocommons.com/

## Tiles
- https://data.maptiler.com/downloads/dataset/osm/

## Unorganized
- https://whosonfirst.org/
- https://geocode.earth/data
- https://geocode.earth/data/whosonfirst