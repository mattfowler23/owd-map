# Old West Durham map

An interactive map of the Old West Durham neighborhood (Durham, NC) for the neighborhood association board: every parcel inside the association's bylaws boundary, colored by land use, owner-occupancy, assessed value or years with the current owner, with businesses and neighborhood stories.

Built with [MapLibre GL JS](https://maplibre.org/). Basemaps: [OpenFreeMap](https://openfreemap.org/) (light streets), OpenStreetMap, and NC OneMap 6-inch orthoimagery.

## Data
- `data/parcels.geojson`: Durham County Tax Administration parcel map, downloaded Dec 14, 2026, cut to a draft boundary drawn from bylaws Article II.
- `data/businesses.geojson`: commercial parcels, typed from the county land-use class.
- `data/history.geojson`: places from "West Durham Remembered: Jim Bock with John Schelp" (July 15, 2026).
- `data/parks.geojson`: Durham Parks and Recreation property.

Owner-occupied means the owner's tax mailing address is the property itself. Years with current owner uses the deed date; county records begin in 1997.
