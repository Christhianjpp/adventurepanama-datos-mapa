# Datos del mapa de Adventure Panamá

Los datos con que la app Adventure Panamá dibuja su mapa de Panamá. Se publican acá, bajo la Open Database License (ODbL) 1.0, para que cualquiera que vea ese mapa pueda bajar la base de datos de la que sale (ODbL §4.6).

Hoy el repositorio tiene un solo archivo de datos: los límites de Panamá sin islotes (ADM1).

## 1. Qué es: límites de Panamá sin islotes (ADM1)

- **Archivo:** `panama-adm1-sin-islotes.geojson`, 325.537 B.
- **sha256:** `56728337fbeae26b83fd70094079f40f4fcf181a1459dec70b91437734b523c2`
- **Contenido:** los límites ADM1 de Panamá, las 10 provincias (incluida Panamá Oeste) y las 3 comarcas, sin las islas de menos de 4 km². Son 13 unidades, 45 partes (polígonos) y 13.908 puntos.
- **Formato:** GeoJSON (`FeatureCollection`), longitud y latitud en CRS84, como el original. Cada unidad conserva las propiedades del original (`shapeName`, `shapeISO`, `shapeID`, `shapeGroup`, `shapeType`).

## 2. Para qué lo usa la app

Adventure Panamá muestra en las publicaciones de Inicio un mapa chico de Panamá con sus provincias y comarcas, y un marcador en el punto de la ruta. Ese mapa es una imagen producida a partir de este archivo (ODbL §4.3). La app no lleva el GeoJSON: lleva solo las dos imágenes (tema claro y oscuro) y los números con que ubica el marcador.

El aviso «© OpenStreetMap» está en cada mapa, y los créditos completos, en Ajustes → Legal → «Créditos del mapa».

## 3. Fuente

- **Conjunto:** geoBoundaries gbOpen, PAN ADM1, versión simplificada, 2017.
- **URL exacta del snapshot:** https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/PAN/ADM1/geoBoundaries-PAN-ADM1_simplified.geojson
- **Bajado el:** 2026-12-09.
- **Tamaño:** 400.838 B.
- **sha256 del original:** `26748eb8e91cd6ce4282b90e1919c30136749dc157789780b9d9bf7afc738554`
- **Metadatos de geoBoundaries** (`https://www.geoboundaries.org/api/current/gbOpen/PAN/ADM1/`, leídos el 2026-12-09):
  - `boundarySource`: "OpenStreetMap, Wambacher"
  - `boundaryLicense`: "Open Data Commons Open Database License 1.0"
  - `licenseSource`: https://www.openstreetmap.org/copyright
  - `buildDate`: Nov 02, 2026

El original no está en este repositorio: bájalo de esa URL y comprueba su sha256.

## 4. Método

- De cada unidad se quita toda parte cuyo anillo exterior mide menos de 4 km²: quedan las de 4 km² o más. El área es la fórmula del cordón (shoelace) en grados × cos(latitud media del anillo) × 111,32². La latitud media cuenta todos los puntos del anillo, también el de cierre.
- Los huecos de las partes que quedan se conservan. Ninguna unidad queda vacía.
- Una unidad que queda con una sola parte es un `Polygon`; con más, un `MultiPolygon`. Todo lo demás (las claves y su orden, las propiedades, `name` y `crs`) se copia del original.
- No se mueve ni se simplifica ningún punto: la geometría ya viene simplificada por geoBoundaries (es su versión `_simplified`), y el corte solo saca partes enteras.
- **Resultado:** 82 → 45 partes (salen 37), 13.908 puntos, 13 unidades. La parte más chica que queda mide unos 4,05 km² y la más grande que sale, unos 3,30 km².
- **Cómo se escribe:** JSON compacto (`JSON.stringify`, sin espacios) y un salto de línea (LF) al final.

Lo hace el script `build-panama-map.mjs` del repositorio de la app, que no es público. Corta con `MIN_PART_KM2 = 4` y acepta solo dos entradas, por su sha256: este original o el derivado mismo (con cualquiera de las dos escribe exactamente este archivo). Con el original, falla si no salen 13 unidades, 82 → 45 partes y 13.908 puntos. El script de la sección 5 hace el mismo corte por su cuenta y da el mismo archivo, byte a byte.

## 5. Cómo reproducirlo

1. Baja el original y comprueba su sha256:

   ```sh
   curl -LO https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/PAN/ADM1/geoBoundaries-PAN-ADM1_simplified.geojson
   shasum -a 256 geoBoundaries-PAN-ADM1_simplified.geojson
   ```

2. Guarda esto como `reproducir.mjs`:

   ```js
   // Uso: node reproducir.mjs <ruta a geoBoundaries-PAN-ADM1_simplified.geojson>
   // Escribe reproducido.geojson en la carpeta actual e imprime su sha256 y los conteos.
   import { createHash } from 'node:crypto';
   import { readFileSync, writeFileSync } from 'node:fs';

   const ORIGINAL_SHA256 = '26748eb8e91cd6ce4282b90e1919c30136749dc157789780b9d9bf7afc738554';
   const MIN_KM2 = 4;
   const KM_PER_DEGREE = 111.32;

   const sha256 = (data) => createHash('sha256').update(data).digest('hex');

   // Área del anillo en km²: cordón (shoelace) en grados × 111,32² × cos(latitud media del anillo, con el punto de cierre).
   const ringAreaKm2 = (ring) => {
       const meanLat = ring.reduce((sum, position) => sum + position[1], 0) / ring.length;
       let twiceArea = 0;
       for (let i = 0; i < ring.length; i++) {
           const [x1, y1] = ring[i];
           const [x2, y2] = ring[(i + 1) % ring.length];
           twiceArea += x1 * y2 - x2 * y1;
       }
       return Math.abs(twiceArea / 2) * KM_PER_DEGREE * KM_PER_DEGREE * Math.cos((meanLat * Math.PI) / 180);
   };

   const bytes = readFileSync(process.argv[2]);
   if (sha256(bytes) !== ORIGINAL_SHA256) throw new Error('No es el original esperado (sha256 distinto)');

   const collection = JSON.parse(bytes.toString('utf8'));
   let before = 0;
   let after = 0;
   let points = 0;
   const features = collection.features.map((feature) => {
       const parts = feature.geometry.type === 'Polygon' ? [feature.geometry.coordinates] : feature.geometry.coordinates;
       const kept = parts.filter((rings) => ringAreaKm2(rings[0]) >= MIN_KM2);
       before += parts.length;
       after += kept.length;
       points += kept.reduce((sum, rings) => sum + rings.reduce((n, ring) => n + ring.length, 0), 0);
       const geometry =
           kept.length === 1
               ? { ...feature.geometry, type: 'Polygon', coordinates: kept[0] }
               : { ...feature.geometry, type: 'MultiPolygon', coordinates: kept };
       return { ...feature, geometry };
   });

   const text = `${JSON.stringify({ ...collection, features })}\n`;
   writeFileSync('reproducido.geojson', text);
   console.log(`unidades ${features.length}, partes ${before} → ${after}, puntos ${points}`);
   console.log(`sha256 ${sha256(text)}`);
   ```

3. Córrelo y compara:

   ```sh
   node reproducir.mjs geoBoundaries-PAN-ADM1_simplified.geojson
   cmp reproducido.geojson panama-adm1-sin-islotes.geojson && echo "idénticos"
   ```

   Imprime `unidades 13, partes 82 → 45, puntos 13908` y el sha256 de la sección 1. Probado con Node 25.9.0 el 2026-12-14.

## 6. Licencia y atribución

Este archivo es una base de datos derivada de OpenStreetMap y se distribuye bajo la Open Database License (ODbL) 1.0 (https://opendatacommons.org/licenses/odbl/1-0/). © OpenStreetMap contributors (https://www.openstreetmap.org/copyright). Fuente intermedia: geoBoundaries (https://www.geoboundaries.org).

El aviso de licencia está en [`LICENSE`](LICENSE).

## 7. Aviso

No es consejo legal.
