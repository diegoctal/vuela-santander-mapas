# Santander in 3D: base map data

[Español](README.md) · **English**

![Buildings of central Santander in 3D, built from this data](docs/preview.jpg)

![The whole city seen from the bay](docs/preview_city.jpg)

3D base map of Santander (Cantabria, Spain): 3D buildings, streets, coastline and quays, trees, terrain, place names and 3D models of 46 landmarks. This is the data behind the map of [vuelasantander.es](https://vuelasantander.es), without any of the game.

## Contents

| Path | Format | What it is |
|---|---|---|
| `data/buildings.geojson` | GeoJSON, polygons | 13,509 building footprints |
| `data/roads.geojson` | GeoJSON, lines | 7,727 street centrelines, floating pontoons and railway tracks |
| `data/coast.geojson` | GeoJSON, lines | Natural coastline and quays |
| `data/trees.geojson` | GeoJSON, points | 13,500 trees |
| `data/places.geojson` | GeoJSON, points | 54 named streets, squares, beaches, quays, landmarks and neighbourhoods |
| `data/landmarks.geojson` | GeoJSON, points | 46 landmarks with their 3D model |
| `terrain/terrain_city.tif` | GeoTIFF float32 | City terrain, about 21 m per cell |
| `terrain/terrain_horizon.tif` | GeoTIFF float32 | Terrain of the bay, Somo and Peña Cabarga, at lower resolution |
| `models/buildings.glb` | glTF 2.0 binary | All buildings in 3D, with walls and roofs, ready to load |
| `models/*.glb` | glTF 2.0 binary | Landmark models; `*_hi.glb` is the high-detail version |
| `data/manifest.json` | JSON | Counts, coordinate systems, bounds and sources |

Vectors are in **EPSG:4326** (lon, lat) and terrain in **EPSG:25830** (ETRS89 / UTM 30N). All altitudes (`*_alt_m`) are metres above sea level.

## Fields

**Buildings**
- `base_alt_m`: foot of the walls. It sits 2.5 m below the lowest ground point under the footprint, so there are no gaps on slopes. Height above ground is roughly `top_alt_m − (base_alt_m + 2.5)`.
- `top_alt_m`: the eaves.
- `roof`: `flat` or `pitched`.
- `ridge_alt_m`: the ridge, only for pitched roofs.
- `glazed_balconies`: façade with glazed balconies (*miradores*), typical of Santander.

**Roads**
- `class`: `avenue`, `street`, `lane`, `pedestrian`, `promenade`, `path`, `cycleway`, `steps`, `rail` or `pontoon`.
- `width_m`: total width.
- `name`: the OSM name, if any.

**Coast**
- `kind`: `rock` (natural) or `quay`.
- Land is on the left of the line direction, as in OSM coastlines.

**Trees**
- `type`: `pine`, `broadleaf`, `palm` or `bush`.
- `scale`: relative size, around 1.

**Places**
- `kind`: type of place.
- `tier`: importance, from 1 (most) to 3.
- `radius_m`: approximate size of the place, useful for label placement.

**Landmarks**
- `model` and `model_hi`: the GLB model and its high-detail version.
- `base_alt_m`: altitude of the model origin.
- `rotation_y_deg`: rotation about the vertical axis, in degrees, counter-clockwise seen from above. At 0, the model's −Z axis points to UTM 30N grid north and +X to the east.
- `replaces_footprints_within_m`: remove from `buildings` the footprints whose **centroid** is closer than this distance to the point.
- `replaces_footprints_at`: remove the footprints whose **centroid** is within 6 m of these points.

**3D buildings** (`models/buildings.glb`)
- Built from `data/buildings.geojson`: walls from the foot to the eaves, plus roof. Four-sided buildings get a hipped roof; the rest get slopes up to a flat crown. No textures: one material for walls and one for roofs.
- Footprints replaced by landmarks are left out, so it can be loaded together with them.
- X = east, Y = altitude above sea level, Z = south, in metres. In UTM 30N: E = 435500 + X and N = 4813000 − Z.
- No normals: it is flat-shaded, as glTF requires.

**Models**
- Units are metres, Y axis up.
- The origin goes at the landmark point, at altitude `base_alt_m`.

## What is real and what is estimated

| Data | Source |
|---|---|
| Footprints, streets, coastline, names | Real, from OpenStreetMap |
| Building heights | Estimated. From OSM `building:levels` (about 3.15 m per floor plus 1.4 m), or `height` when present. Otherwise made up from the footprint size (about 630 buildings). |
| Roof shape | Estimated from OSM `roof:shape`, building type and the PNOA orthophoto. |
| Trees | About 10,000 are real OSM trees. About 3,500 are scattered at random inside parks and woods. `type` and `scale` are random for all of them. |
| Terrain | Real, from IGN MDT05 and MDT25, resampled. The sea comes out as −4 or −5 m and is not flagged as no-data. |
| Neighbourhoods (`kind: barrio`) | OSM `place=*` node. |
| Landmarks | Position and rotation fitted by hand on the real footprint. The models are scale interpretations made from OSM, the PNOA orthophoto and public photos. |

Some footprints carry inherited defects: a few self-intersect, there are some duplicates and inner courtyards come out filled.

## Sources and licences

- **Buildings, roads, coast, trees, places and landmarks** (`data/*.geojson`): database derived from OpenStreetMap. © OpenStreetMap contributors, licensed under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Altitudes and roofs also use IGN terrain and orthophoto, credited below.
- **Terrain** (`terrain/`): obra derivada de MDT05 y MDT25, CC-BY 4.0 scne.es (© Instituto Geográfico Nacional).
- **Orthophoto** (only used to estimate roofs and for the models): obra derivada de PNOA, CC-BY 4.0 scne.es.
- **3D models** (`models/`): original work licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). They are built from OpenStreetMap and PNOA data, so those must be credited too. See `LICENSE` about third-party logos, signs, sculptures and buildings.

If you use this data, credit: «© OpenStreetMap contributors (ODbL) · MDT05, MDT25 y PNOA CC-BY 4.0 scne.es · 3D models: Vuela Santander (CC BY 4.0)». Derived databases from `data/` must be shared under the same ODbL licence.

`LICENSE` is in Spanish and is the binding text.
