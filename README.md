# 🗺️ Visor Territorial de Lanco

Visor web interactivo con información territorial de la comuna de **Lanco**, Región de Los Ríos (Chile). Reúne en un solo mapa límites administrativos, uso de suelo, hidrografía, vialidad, edificaciones y equipamiento, junto con herramientas para consultar datos, dibujar y descargar información.

Funciona directamente en el navegador (computador o celular): no requiere instalar nada ni crear una cuenta.

---

## 📚 Información disponible

| Tema | Capas |
|---|---|
| **Límites administrativos** | Límite comunal, distritos censales, límite urbano censal, manzanas urbanas, áreas pobladas, pueblos (Censo 2017) y zonificación del Plan Regulador Comunal |
| **Relieve** | Relieve sombreado (hillshade) calculado con el modelo digital de elevación ALOS PALSAR |
| **Uso de suelo** | Uso y cobertura del suelo 2024, con leyenda |
| **Hidrografía** | Subcuenca, subsubcuencas y red hidrográfica (ríos y esteros) |
| **Vialidad y transporte** | Red vial del MOP, ejes viales del INE, red ferroviaria y puentes |
| **Edificaciones** | Edificaciones rurales clasificadas por uso |
| **Servicios y equipamiento** | Establecimientos educacionales, de salud, compañías de Bomberos, unidades de Carabineros y plantas de tratamiento de aguas servidas |

Cada capa tiene un botón **ⓘ** con una explicación breve de qué es y qué campos contiene.

## 🧰 Herramientas

- **▦ Tabla de atributos:** consulta los datos de cualquier capa dentro del visor. Permite buscar, ordenar, elegir columnas, filtrar solo lo visible en el mapa, ubicar cada registro con un clic y descargar la tabla en CSV.
- **✏️ Dibujar:** marca puntos, líneas y polígonos sobre el mapa, con nombre, descripción y color. Muestra longitud y área, permite editar los vértices e incluye una guía paso a paso.
- **⬇️ Descargar:** exporta las capas del visor o tus propios dibujos en **GeoPackage (.gpkg)**, Shapefile, GeoJSON, KML y CSV, listos para abrir en QGIS, ArcGIS o Google Earth.
- **⬆️ Subir archivos:** carga tus propios datos (Shapefile en .zip, GeoPackage, GeoJSON, KML/KMZ, GPX o CSV con coordenadas) para verlos junto a las capas del visor.
- **🗺️ Mapas base:** calles (OpenStreetMap, Carto, Esri), satélite (Sentinel-2 de 10 m, Landsat de 30 m e imágenes de Esri) y relieve (Topográfico Esri, OpenTopoMap). Cada uno indica su resolución y la galería avisa cuáles responden en tu conexión.
- **📍 Coordenadas y escala:** lectura de coordenadas del cursor (WGS84 y UTM), barra de escala y botón de impresión.

## 🚀 Cómo usarlo

1. Activa las capas que te interesan desde el panel izquierdo (en el celular, con el botón **Capas**).
2. Haz clic sobre cualquier elemento del mapa para ver sus datos.
3. Abre la **Tabla de atributos** para revisar los registros completos de una capa.
4. Usa **✏️ Dibujar** para marcar lugares o áreas y descárgalos cuando termines.

> Lo que dibujas o subes se guarda **solo en tu navegador**: no se envía a ningún servidor.

## 🔎 Datos y fuentes

- Capas vectoriales de la comuna de Lanco en EPSG:4326 (WGS 84): división político-administrativa y censal, Plan Regulador Comunal, uso de suelo 2024, red vial, hidrografía y equipamiento público.
- Relieve: modelo digital de elevación ALOS PALSAR.
- Mapas base: © OpenStreetMap contributors · © CARTO · Esri, Maxar, Earthstar Geographics, HERE, Garmin, USGS · © OpenTopoMap (CC-BY-SA) · Sentinel-2 cloudless by EOX IT Services GmbH (datos modificados de Copernicus Sentinel; uso no comercial) · NASA EOSDIS GIBS (Landsat).

Los mapas base requieren conexión a internet; las capas, la tabla y las herramientas de dibujo funcionan con los datos incluidos en el propio visor.

## ⚙️ Tecnología

Aplicación de una sola página (`index.html`) construida con [Leaflet](https://leafletjs.com), con JSZip, sql.js, shpjs y togeojson incluidos en el archivo.
