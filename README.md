# Mapa Cientifico — Islas Shetland del Sur, Antartica

Pipeline reproducible en Python para generar mapas cartograficos de calidad cientifica (publication-ready) a partir de datos KML de estaciones de investigacion antarticas.

![Mapa de las Islas Shetland del Sur](outputs/png/mapa_shetland_del_sur.png)

## Stack

| Componente | Tecnologia |
|---|---|
| Lenguaje | Python 3.10+ |
| Datos geoespaciales | GeoPandas, Fiona, Shapely, PyProj |
| Visualizacion | Matplotlib, Cartopy (Natural Earth 10m/50m) |
| Ajuste de etiquetas | adjustText |
| Configuracion | PyYAML |
| Parsing KML | lxml |
| Formato intermedio | GeoPackage (.gpkg) |
| Proyeccion | PlateCarree / Stereographic local |

## Librerias

```txt
geopandas>=0.14
matplotlib>=3.8
cartopy>=0.22
shapely>=2.0
pyproj>=3.6
fiona>=1.9
adjustText>=1.2
pandas>=2.1
numpy>=1.26
pyyaml>=6.0
lxml>=5.0
```

### Instalacion

```bash
cd mapa_cientifico
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Estructura del proyecto

```
mapa_cientifico/
├── config/
│   ├── styles.yaml          # Paleta de colores, tipografia, DPI
│   └── labels.yaml          # Toponimos geograficos (islas, estrechos, bahias)
├── notebooks/
│   ├── 01_exploracion_kml.ipynb       # Inspeccion y limpieza del KML
│   ├── 02_mapa_base.ipynb             # Proyeccion, extent, colores base
│   ├── 03_mapa_cientifico.ipynb       # Puntos, etiquetas, toponimos
│   └── 04_layout_y_exportacion.ipynb  # Inset, escala, norte, exportacion
├── outputs/
│   └── png/                 # Mapas exportados
├── data/                    # (no versionado) KML y GeoPackages
├── scripts/                 # (no versionado) Pipeline por etapas (01-07)
└── requirements.txt
```

## Datos

El KML original contiene **8 estaciones de investigacion** en las Islas Shetland del Sur (Antartica). Los datos se procesan a GeoPackage con campos estandarizados.

### Ejemplo de una estacion (GeoPackage procesado)

```
id:          S01
nombre:      Comandante Ferraz
nombre_alt:  —
tipo:        estacion
categoria:   estacion_antartica
longitude:   -58.391343
latitude:    -62.085443
geometry:    POINT (-58.39134 -62.08544)
```

### Todas las estaciones

| ID | Estacion | Pais | Longitud | Latitud |
|----|----------|------|----------|---------|
| S01 | Comandante Ferraz | Brasil | -58.39 | -62.09 |
| S02 | Marsh | Chile | -58.98 | -62.34 |
| S03 | Captain Arturo Prat Base | Chile | -59.66 | -62.48 |
| S04 | Base Bellingshausen | Rusia | -58.96 | -62.20 |
| S05 | Isla Decepcion | — | -60.56 | -62.94 |
| S06 | Great Wall | China | -58.96 | -62.22 |
| S07 | Jubany (Carlini) | Argentina | -58.67 | -62.24 |
| S08 | King Sejong | Corea del Sur | -58.79 | -62.22 |

## Notebooks interactivos

Cada notebook tiene secciones `# CONFIGURABLE` para ajustar parametros y re-ejecutar:

| Notebook | Que se configura |
|----------|-----------------|
| `01_exploracion_kml` | Inspeccion del KML, limpieza, exportacion a GPKG |
| `02_mapa_base` | Proyeccion, extent, colores tierra/mar/costa |
| `03_mapa_cientifico` | Puntos, etiquetas, toponimos, jerarquia tipografica |
| `04_layout_y_exportacion` | Inset, escala, norte, offset por estacion, formatos de exportacion |

## Uso rapido

1. Colocar el archivo KML en `data/raw/sitios.kml`
2. Ejecutar los notebooks en orden (01 a 04)
3. Ajustar parametros en las secciones `# CONFIGURABLE`
4. Exportar desde el notebook 04 (PNG 300dpi, PDF, SVG, TIFF 600dpi)

## Licencia

Datos geograficos base: [Natural Earth](https://www.naturalearthdata.com/) (dominio publico).
