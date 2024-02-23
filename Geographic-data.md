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