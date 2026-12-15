# UFO Atlas — Globo 3D + Mapamundi de avistamientos UAP

Un solo archivo (`index.html`, ~36 KB) autocontenido: sin build, sin backend,
sin archivos de datos locales. Todo se streamea online desde APIs/CDNs gratuitas.

## Cómo abrirlo

Necesita internet (CDNs y APIs) y un servidor estático cualquiera:

```bash
python -m http.server 8000
# abrir http://localhost:8000
```

También funciona tal cual en cualquier hosting estático (GitHub Pages, Vercel, Netlify…).

## Qué hace

- **Globo 3D** (globe.gl/Three.js) **sin textura de imagen**: disco plano oscuro
  con retícula (graticules) y solo los contornos de todos los países (hover =
  nombre del país). Más liviano/rápido y sin artefactos de sombreado.
- **Modo calor** (vista alejada): hexágonos coloreados por densidad de casos
  sobre el globo; al acercar, cambian a **pines individuales** por caso.
- **Streaming por área visible**: al hacer zoom, se descargan de la API solo los
  países que entran en pantalla (cache por sesión), se filtran por el casco
  visible y se muestran hasta 2.500 pines (muestreo por stride si hay más).
- **Click en un pin** → sidebar con fecha/hora, lugar (reverse-geocode
  Nominatim, con fallback a coordenadas + timeout 6 s), forma, duración,
  **qué se observó** (resumen on-demand) y botón al **reporte original** (fuente).
- **Switch a mapamundi Mercator** (Leaflet): misma lógica — calor a zoom bajo,
  pines al acercar. Sin tiles de imagen: solo contornos GeoJSON de países
  renderizados en canvas sobre fondo oscuro.
- **Multilingüe ES/EN/PT**: diccionario propio inline (sin librerías ni APIs),
  con detección del locale del navegador (`navigator.language`), selector
  ES/EN/PT y persistencia en `localStorage`. Si el navegador trae otro idioma,
  la UI se traduce on-demand vía **MyMemory** (gratis, sin key, no-Google),
  cacheada por idioma; si falla, cae a inglés. Los nombres de países del
  GeoJSON quedan en inglés. Selector único de idioma (un `<select>`).
- **Móvil**: header, menú de herramientas (botón ☰) y leyenda colapsables;
  sidebar a ancho completo; targets táctiles más grandes.
- **Buscador de ubicación** (país/estado/ciudad, nivel grueso): países por
  match local instantáneo; estados y ciudades vía Nominatim filtrado
  (boundary administrativo / place, sin boroughs ni suburbios). Vuela el
  globo o encuadra el Mercator al destino.
- **Leyenda** (esquina inferior derecha): qué significa cada color/marca.
- **Traducir resumen** en la sidebar: los reportes vienen en inglés (o francés
  GEIPAN); botón on-demand vía MyMemory al idioma de la UI, cacheado por caso.
- **Filtros**: por forma (luz, triángulo, disco…) reclaculando el heat al
  instante desde la muestra, y toggle «Solo GEIPAN» (casos oficiales franceses
  investigados; su heat se construye desde el GeoJSON GEIPAN).
- **Play temporal**: anima el año «hasta» desde el «desde» elegido (loop).
- **Burbujas con conteo**: si una zona supera 2.500 pines, las celdas densas
  se agrupan en burbujas con el número de casos (click = caso representante).
- **Paleta daltónica** (viridis) conmutable desde la leyenda, para globo y
  Mercator.
- **Tour guiado**: saltos entre casos famosos (Rendlesham, Roswell, Phoenix
  Lights, Nimitz, Manises…), abriendo el caso cargado más cercano en cada parada.
- **Link compartible**: el estado (idioma, años, vista, posición, filtros)
  viaja en el hash `#…` y se restaura al abrir.

Modo manual con el botón «Modo»: auto / forzar calor / forzar pines.

## Fuentes de datos (búsqueda realizada)

| Fuente | Casos | Acceso | Veredicto |
|---|---|---|---|
| **UFOSINT** (UFOCAT + UPDB/PUBLIUS + UFO-search + Capella) | **702.572** (493.845 geocodificados) | API `/api/map` con bbox, gratis, sin auth… **pero sin CORS** (probado: header ausente; proxies públicos allorigins/codetabs/corsproxy fallaron o exigen key) | El mayor repo hallado, **inutilizable desde browser** estático hoy. Si habilita CORS, es un swap de una función (`fetchCountry`). |
| **The UAP Atlas API** (NUFORC) | **156.459** (1905–hoy) | `GET /api/export?format=json&country=XX&limit=&offset=` — CORS `*`, sin key, paginado hasta 50.000/página, `X-Total-Count`/`total` | **Elegida.** Sin bbox (verificado: params ignorados): el filtro espacial server-side es *por país* + recorte fino en cliente. Trae `sourceUrl` al reporte. |
| The UAP Atlas GeoJSON por década | mismos 156.459 + resumen | `theuapatlas.com/data/sightings/<década>.geojson` (~11 MB gzip total) | Se usa **on-demand al clickear** para traer el resumen indexado por id de reporte (no se bajan enteros al inicio). |
| GEIPAN/CNES (Francia, oficial) | 2.657 | GeoJSON en el mismo Atlas | Se suma cuando Francia está en pantalla. |
| planetsig/ufo-reports (NUFORC geocodificado, el de Kaggle/CORGIS) | 81.185 | CSV GitHub | Descartado: sin links a los reportes individuales. |
| UAPDrop | ~decenas de miles | JSON único ~35 MB | Descartado: sin query API (archivo estático), `sourceUrl` suele ser cita textual, muchas fechas nulas. |
| PhenomIndex | clusters NUFORC + FAA | `graph.json` único | Descartado: agregados por área/decada, sin coordenadas por caso. |
| HF `kcimc/NUFORC` (147.890) / `latterworks/nuforc-split` (161.993) | datasets-server | **401 gated** al momento de la prueba | Descartado por inaccesible sin auth. |

### Cómo se streamea, en concreto

1. **Heat global**: muestra de 24 páginas × 2.000 registros en offsets
   equiespaciados de la API (≈48k casos, densidad proporcional). No se bajan
   los 156k para el mapa de calor (≈3–4 MB gzip, en paralelo).
2. **Pines por área**: bbox del casco visible (globo) o del viewport
   (Mercator) → países intersectantes (bbox por país desde el GeoJSON de
   fronteras) → `country=XX` paginado, cache en memoria → filtro fino por
   lat/lng en cliente.
3. **Resumen**: al clickear, se baja (una sola vez por década, cacheado) el
   GeoJSON de esa década y se busca por id NUFORC.
4. **Lugar legible**: Nominatim reverse-geocode al clickear.

Librerías vía CDN: globe.gl, Leaflet (jsDelivr). Fronteras `world.geo.json`
(jsDelivr). Sin texturas de imagen en ninguna vista: solo contornos.

## Limitaciones honestas

- La API no tiene bbox: el streaming es por **país** (grueso) + recorte en
  cliente (fino). EEUU solo son 137k casos: la primera visita a esa zona
  descarga ~8 MB gzip (luego queda en memoria de la sesión).
- El heat es una **muestra proporcional**, no el conteo exacto por celda.
- Coordenadas a nivel ciudad/región (no el punto exacto): por eso hay jitter
  determinístico ±0,02° para que pines de una misma ciudad no se tapen.
- Sesgo de la fuente: NUFORC es US-céntrico (≈88 % USA). El mapa de calor
  refleja reportes, no necesariamente fenómenos.
- El resumen es un extracto; el texto completo vive en el reporte original
  (link en cada pin). Crédito: «NUFORC via The UAP Atlas» + GEIPAN/CNES.
- Filtro por forma sobre la muestra del heat: subconjuntos raros se ven
  ralos (es proporcional, no el total exacto). «Solo GEIPAN» solo cubre
  Francia. Exportar baja solo los países ya cargados en la sesión.
- El tour abre el caso cargado más cercano a cada destino histórico, no
  necesariamente el reporte canónico de ese evento.

## Fuentes

- The UAP Atlas — https://theuapatlas.com/data (API + GeoJSON)
- NUFORC Data Bank — https://nuforc.org/databank/
- GEIPAN/CNES — https://cnes-geipan.fr/
- Fronteras: https://github.com/johan/world.geo.json
