## Data formats

- GeoJSON
  - [Spec](https://geojson.org/geojson-spec.html) / [RFC 7946](https://datatracker.ietf.org/doc/html/rfc7946)
- [TopoJSON](https://github.com/topojson/topojson)
  - Extension of GeoJSON that encodes topology. Rather than representing geometries discretely, geometries in TopoJSON files are stitched together from shared line segments called arcs.
  - [Spec](https://github.com/topojson/topojson-specification)
  - Sources
    - [U.S. Atlas TopoJSON](https://github.com/topojson/us-atlas) ([jsdelivr example](https://cdn.jsdelivr.net/npm/us-atlas@3/counties-albers-10m.json)) converted from [Census Bureau’s](http://www.census.gov/)[cartographic boundary shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/carto-boundary-file.html) (2017 edition).  Unprojected and albers projected
- [Shapefiles](https://en.wikipedia.org/wiki/Shapefile)
  - Sources
    - https://datacatalog.worldbank.org/search/dataset/0038272/World-Bank-Official-Boundaries
    - https://hub.arcgis.com/search?collection=Dataset
    - https://www.census.gov/geographies/mapping-files.html
- KML
  - Google Earth / Maps

### Convert
- https://mapshaper.org/

## Articles
- [Introduction to GeoJSON](https://imfeld.dev/writing/introduction_to_geojson)
- [Loading Geographic Data in a Format You Can Actually Use](https://imfeld.dev/writing/loading_geographic_data_in_a_format_you_can_actually_use)
- [Administrative and Statistical Regions in Geospatial Analysis](https://imfeld.dev/writing/administrative_and_statistical_regions_in_geospatial_analysis)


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
  - Hospital Referral Region (HRR)
    - https://observablehq.com/@flixpar/region-selection-choropleth
    - https://data.cms.gov/summary-statistics-on-use-and-payments/medicare-geographic-comparisons/medicare-geographic-variation-by-hospital-referral-region
    - https://data.cms.gov/summary-statistics-on-use-and-payments/medicare-geographic-comparisons
- European nomenclature of territorial units for statistics
    - https://observablehq.com/@visionscarto/nuts
  - School districts
    - https://nces.ed.gov/programs/edge/Geographic/DistrictBoundaries
    - https://nces.ed.gov/programs/edge/geographic/schoollocations
    - https://www.census.gov/programs-surveys/sdrp/updates/school-district-boundaries.html
- [The World Bank](https://datacatalog.worldbank.org/search/dataset/0038272/World-Bank-Official-Boundaries)
- [ArcGIS Hub](https://hub.arcgis.com/search?collection=Dataset)
- https://simplemaps.com/data/world-cities
- https://observablehq.com/@visionscarto/geo
- https://observablehq.com/@mbostock/ancestry-by-u-s-county
- https://github.com/Jonty/airline-route-data
  - https://observablehq.com/@benoldenburg/global-airline-routes
- https://www.geonames.org/
  - https://download.geonames.org/export/dump/
  - https://www.npmjs.com/package/cities-with-1000
