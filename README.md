# Agua y ciudad · Guadalajara

Mapa satelital interactivo de la Zona Metropolitana de Guadalajara para entender cómo el crecimiento urbano cubrió cauces, vegetación y zonas de recarga, y su relación con las inundaciones y el déficit de los acuíferos.

Ver el mapa: https://daniellacamarena.github.io/agua-ciudad-guadalajara/

## Partidas
- **Ríos y vegetación:** cauces naturales, intervenidos y desaparecidos (IMEPLAN, a partir de ortofotos 1944–1971); vegetación INEGI serie VII.
- **Crecimiento 1985–2025:** huella urbana por año, cauces que la ciudad fue cubriendo, vegetación de cada época e imagen satelital del año.
- **Atlas de riesgos:** inundación (riesgo alto y muy alto, sitios que se inundan cada año, lluvia extrema); tormentas (rayos reportados, densidad de rayos por satélite, granizadas, estaciones meteorológicas); incendios 2008–2025 y predios incendiados que después se urbanizaron; hundimientos registrados y barrancas y cauces rellenados susceptibles a hundimiento; temperatura de la superficie y sequía; antigüedad de la red de agua de SIAPA y zonas de autoabasto, acueductos y líneas principales; acuíferos con su balance, sistemas hidrogeológicos, cuánta agua llega al acuífero (recarga relativa, Estudio de Hidrología Subterránea del AMG 2023), áreas prioritarias para infiltrar, rendimiento del subsuelo para pozos (INEGI), pozos que abastecen colonias, pozos con agua fuera de norma y pozos de monitoreo de CONAGUA.
- **Geología:** tipo de roca y suelo (unidades geológicas del Atlas de riesgos) con su nombre sobre el mapa y cómo deja pasar el agua; fallas del INEGI y sombreado del relieve.
- **Zona ◎ (Av. Juan Palomar y Arias × Av. Universidad, Zapopan):** hidrología, geología, flora, fauna, pozos, zonas inundables, relieve y edificios en 3D, sombra de los edificios según la hora y el día, uso de suelo permitido, red de agua (SIAPA o autoabasto) y paradas de transporte.

## Fuentes
- IMEPLAN, SIGmetro (geoserver.imeplan.mx, geoserver2.imeplan.mx): cauces, inundación, sitios recurrentes, acuíferos (datos de CONAGUA), colectores, microcuencas, geología, hundimientos, curvas de nivel, arbolado, pozos concesionados, paradas y transporte masivo.
- IMEPLAN: recarga relativa y sistemas hidrogeológicos (Estudio de Hidrología Subterránea del AMG 2023), áreas prioritarias de infiltración, pozos de abasto (SIAPA y organismos municipales), unidades geológicas del Atlas de riesgos.
- INEGI (servicio WMS): uso de suelo y vegetación series I–VII, unidades geohidrológicas, fallas y fracturas. Imágenes descargadas y recoloreadas para leerse sobre el satélite.
- CONAGUA: pozos de monitoreo de calidad del agua 2012–2018.
- DLR: World Settlement Footprint Evolution 1985–2015 y WSF 2019. Esri / Impact Observatory: Sentinel-2 Land Cover 2020–2025.
- GBIF.org: registros de flora y fauna (la mayoría de iNaturalist y eBird; varias licencias CC, incluida CC BY-NC).
- Microsoft Global ML Building Footprints (ODbL). Altura de cada edificio: GlobalBuildingAtlas (TUM 2025, CC BY-NC 4.0); donde no hay dato, Comisión Europea GHSL GHS-BUILT-H 2018.
- Imagen, calles y nombres: Esri, Maxar, Earthstar Geographics. Landsat WELD vía NASA GIBS. Relieve: Mapzen / AWS Terrain Tiles.

## Advertencias
- La superficie de los incendios se mide con el polígono dibujado; las cifras reportadas en los datos de origen mezclan unidades. De 2008 a 2014 solo hay puntos.
- Los rayos reportados vienen del Atlas de Riesgos de Jalisco 2007 y atlas municipales (43 eventos, casi sin fecha ni detalle). La densidad de rayos es el promedio del satélite LIS 1998–2013 en celdas de ~10 km: muestra zonas, no calles.
- "Desaparecido" significa que el cauce existía en 1944–1971 y hoy no corre en superficie: puede estar entubado, rellenado o convertido en calle.
- El año en que la ciudad alcanzó cada cauce sale de cruzar la huella urbana satelital con el trazo del cauce; 1985 incluye todo lo urbanizado antes. Desde 2020 la huella viene de otra fuente y no es comparable píxel a píxel.
- La altura de cada edificio viene del Global Building Atlas (estimada con imágenes de satélite, error típico de 1.5 a 9 m); 6% de los edificios sin dato usan el promedio de la celda de ~90 m del GHSL 2018. Las sombras son aproximadas. El atlas es CC BY-NC: uso no comercial.
- Algunos acentos de los datos de IMEPLAN venían dañados desde el servidor y se repararon con un diccionario.

Para verlo localmente hace falta un servidor (por ejemplo `npx serve .`); abierto con doble clic el navegador bloquea algunas capas.
