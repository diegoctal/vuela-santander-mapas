# Santander en 3D: datos del mapa base

**Español** · [English](README.en.md)

![Edificios del centro de Santander en 3D, hechos con estos datos](docs/preview.jpg)

![La ciudad entera vista desde la bahía](docs/preview_city.jpg)

Mapa base en 3D de Santander (Cantabria): edificios en 3D, calles, costa y muelles, arbolado, relieve, nombres de lugares y modelos 3D de 46 monumentos. Son los datos con los que está hecho el mapa de [vuelasantander.es](https://vuelasantander.es), sin nada del juego.

## Contenido

| Ruta | Formato | Qué es |
|---|---|---|
| `data/buildings.geojson` | GeoJSON, polígonos | 13.509 huellas de edificio |
| `data/roads.geojson` | GeoJSON, líneas | 7.727 ejes de calle, muelle flotante y vía de tren |
| `data/coast.geojson` | GeoJSON, líneas | Costa natural y muelles |
| `data/trees.geojson` | GeoJSON, puntos | 13.500 árboles |
| `data/places.geojson` | GeoJSON, puntos | 54 calles, plazas, playas, muelles, hitos y barrios con nombre |
| `data/landmarks.geojson` | GeoJSON, puntos | 46 monumentos con su modelo 3D |
| `terrain/terrain_city.tif` | GeoTIFF float32 | Relieve de la ciudad, unos 21 m por celda |
| `terrain/terrain_horizon.tif` | GeoTIFF float32 | Relieve de la bahía, Somo y Peña Cabarga, a menor resolución |
| `models/buildings.glb` | glTF 2.0 binario | Todos los edificios en 3D, con paredes y tejados, listos para cargar |
| `models/*.glb` | glTF 2.0 binario | Modelos de monumentos; `*_hi.glb` es la versión de alto detalle |
| `data/manifest.json` | JSON | Recuentos, sistemas de referencia, límites y fuentes |

Los vectores están en **EPSG:4326** (lon, lat) y el relieve en **EPSG:25830** (ETRS89 / UTM 30N). Todas las altitudes (`*_alt_m`) son metros sobre el nivel del mar.

## Campos

**Edificios**
- `base_alt_m`: el pie de los muros. Va 2,5 m por debajo del punto más bajo del terreno bajo la huella, para que no queden huecos en las cuestas. La altura sobre el suelo es más o menos `top_alt_m − (base_alt_m + 2,5)`.
- `top_alt_m`: la cornisa.
- `roof`: `flat` o `pitched`.
- `ridge_alt_m`: la cumbrera, solo si el tejado es inclinado.
- `glazed_balconies`: fachada con miradores acristalados, típicos de Santander.

**Calles**
- `class`: `avenue`, `street`, `lane`, `pedestrian`, `promenade`, `path`, `cycleway`, `steps`, `rail` o `pontoon`.
- `width_m`: anchura total.
- `name`: el nombre de OSM, si lo tiene.

**Costa**
- `kind`: `rock` (natural) o `quay` (muelle).
- La tierra queda a la izquierda del sentido de la línea, como en la costa de OSM.

**Árboles**
- `type`: `pine`, `broadleaf`, `palm` o `bush`.
- `scale`: tamaño relativo, en torno a 1.

**Lugares**
- `kind`: tipo de lugar.
- `tier`: importancia, de 1 (más) a 3.
- `radius_m`: tamaño aproximado del lugar, útil para colocar la etiqueta.

**Monumentos**
- `model` y `model_hi`: el modelo GLB y su versión de alto detalle.
- `base_alt_m`: la altitud del origen del modelo.
- `rotation_y_deg`: giro sobre el eje vertical, en grados, en sentido antihorario visto desde arriba. Con 0, el eje −Z del modelo apunta al norte de la cuadrícula UTM 30N y el +X al este.
- `replaces_footprints_within_m`: se quitan de `buildings` las huellas cuyo **centroide** cae a menos de esa distancia del punto.
- `replaces_footprints_at`: se quitan las huellas cuyo **centroide** está a menos de 6 m de esos puntos.

**Edificios en 3D** (`models/buildings.glb`)
- Salen de `data/buildings.geojson`: paredes del pie a la cornisa y tejado. Los de cuatro lados llevan tejado a cuatro aguas; el resto, faldones hasta una corona plana. Sin texturas: un material para las paredes y otro para los tejados.
- No incluye las huellas que sustituyen los monumentos, así que se puede cargar junto a ellos.
- X = este, Y = altitud sobre el mar, Z = sur, en metros. En UTM 30N: E = 435500 + X y N = 4813000 − Z.
- No lleva normales: se sombrea plano, como pide glTF.

**Modelos**
- Están en metros y tienen el eje Y hacia arriba.
- El origen se coloca en el punto del monumento, a la altitud `base_alt_m`.

## Qué es real y qué es estimado

| Dato | Origen |
|---|---|
| Huellas, calles, costa, nombres | Reales, de OpenStreetMap |
| Altura de los edificios | Estimada. Sale de `building:levels` de OSM (unos 3,15 m por planta más 1,4 m) o de `height` cuando existe. Si no hay nada, se inventa según el tamaño de la huella (unos 630 edificios). |
| Forma del tejado | Estimada con `roof:shape` de OSM, el tipo de edificio y la ortofoto PNOA. |
| Árboles | Unos 10.000 son árboles reales de OSM. Unos 3.500 están repartidos al azar dentro de parques y bosques. `type` y `scale` se sortean en todos. |
| Relieve | Real, del MDT05 y del MDT25 del IGN, remuestreado. El mar sale como −4 o −5 m y no está marcado como «sin datos». |
| Barrios (`kind: barrio`) | Nodo `place=*` de OSM. |
| Monumentos | Posición y giro ajustados a mano sobre la huella real. Los modelos son interpretaciones a escala, hechos con OSM, la ortofoto PNOA y fotos públicas. |

Algunas huellas tienen defectos heredados: unas pocas se cortan a sí mismas, hay algún duplicado y los patios interiores salen rellenos.

## Origen y licencias

- **Edificios, calles, costa, árboles, lugares y monumentos** (`data/*.geojson`): base de datos derivada de OpenStreetMap. © colaboradores de OpenStreetMap, con licencia [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Las cotas y los tejados usan además el relieve y la ortofoto del IGN, que se citan abajo.
- **Relieve** (`terrain/`): obra derivada de MDT05 y MDT25, CC-BY 4.0 scne.es (© Instituto Geográfico Nacional).
- **Ortofoto** (solo se usa para estimar tejados y para los modelos): obra derivada de PNOA, CC-BY 4.0 scne.es.
- **Modelos 3D** (`models/`): obra propia con licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Están hechos a partir de datos de OpenStreetMap y del PNOA, así que también hay que citarlos. Mira `LICENSE` sobre los logotipos, rótulos, esculturas y edificios de terceros.

Si usas estos datos, cita: «© colaboradores de OpenStreetMap (ODbL) · MDT05, MDT25 y PNOA CC-BY 4.0 scne.es · Modelos 3D: Vuela Santander (CC BY 4.0)». Las bases de datos derivadas de `data/` deben compartirse con la misma licencia ODbL.
