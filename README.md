# Map cells

Terrain, ground cover, taxiways and buildings for a flight simulator, in cells of 1° by 1°. There is no
program here, only data. A game loads them by itself; nobody has to fetch anything by hand.

They are in the [releases](../../releases), one for each 5° by 5°, named by its south-west corner:
`N47W123.<first 16 digits of its SHA-256>.<kind>`. `list/cells.efsc` says which there are.

| Kind | What | Whose data, and on which terms |
|---|---|---|
| `efst` | Terrain | Produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved |
| `efsl` | Ground cover | © ESA WorldCover project 2021 / Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `efsw` | Taxiways and runways | © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, Overture Maps Foundation, [ODbL 1.0](ODbL-1.0.txt); Federal Aviation Administration; OurAirports |
| `efsb` | Buildings | © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, [Overture Maps Foundation](https://docs.overturemaps.org/attribution/), [ODbL 1.0](ODbL-1.0.txt); Federal Aviation Administration |

The files `efsw` and `efsb` are databases derived from OpenStreetMap and Overture Maps. They are available
to anyone under the Open Database License 1.0. All data were changed: cut into cells, thinned out, packed.

Not for real navigation.
