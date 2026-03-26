# Sentinel-2 Radiometric Correction (TOA to BOA) via DOS Method

Este repositorio contiene el código fuente para la descarga automatizada, preprocesamiento y corrección atmosférica de imágenes satelitales del programa Sentinel-2. El flujo de trabajo implementa el método de Sustracción del Objeto Oscuro (DOS) para transformar imágenes crudas con distorsión atmosférica de nivel TOA (*Top of Atmosphere*) a reflectancia de superficie nivel BOA (*Bottom of Atmosphere*).

## Características Principales

* **Acceso Directo y Abierto a Datos:** Utiliza la API STAC (*SpatioTemporal Asset Catalog*) de Element 84 alojada en AWS para buscar y descargar las bandas espectrales. No requiere creación de cuentas, inicios de sesión ni navegación manual en catálogos como Copernicus Data Space o USGS Earthdata.
* **Optimización Espacial (Bounding Box):** Implementa un recorte automatizado basado en un Área de Interés (AOI) definida por coordenadas geográficas antes del procesamiento pesado. Esto evita problemas de memoria RAM y elimina los graves sesgos radiométricos generados por los bordes negros (valores *nodata*) de la trayectoria del satélite.
* **Arquitectura de Alta Eficiencia:** Combina la flexibilidad de Python para la orquestación y consulta de datos con el alto rendimiento de las herramientas nativas de **GDAL** (vía Bash/línea de comandos) para el álgebra de mapas y las operaciones espaciales pesadas.

## Flujo de Trabajo (Workflow)

El siguiente diagrama ilustra la arquitectura de procesamiento de los datos, desde la definición espacial hasta la obtención de los resultados corregidos:

```mermaid
graph TD
    A[Definición del Área de Interés <br> Bounding Box Lats/Lons] --> B(Consulta a API STAC <br> Element 84 / AWS)
    B --> C{Selección de Escena <br> Menor Cobertura de Nubes}
    C --> D[Descarga de Bandas Espectrales <br> Nivel TOA]
    D --> E[Recorte Espacial al AOI <br> Utilizando GDAL]
    E --> F[Cálculo de Mínimos de Reflectancia <br> por Banda]
    F --> G[Sustracción del Objeto Oscuro DOS <br> Álgebra de Mapas GDAL]
    G --> H[Imágenes Corregidas <br> Nivel BOA]
    H --> I[Generación de Composiciones RGB <br> Comparativa Visual]
```

## Requisitos del Entorno

Para ejecutar este flujo de trabajo, el sistema debe contar con los siguientes componentes fundamentales:
* **Python 3.x**
* **GDAL (Geospatial Data Abstraction Library)** instalado y configurado a nivel de sistema para ejecución por línea de comandos.
* Librerías de Python principales: `pystac-client`, `planetary-computer` (si aplica), `rasterio`, `numpy`, `matplotlib`.

## Base Teórica: Método DOS

Las imágenes satelitales en nivel TOA sufren de radiancia de trayectoria o dispersión atmosférica, lo que añade un brillo artificial (velo azul-verdoso) que reduce el contraste global. El método DOS (*Dark Object Subtraction*) es una corrección radiométrica *image-based* que asume la existencia de píxeles en la escena cuya reflectancia real es cercana a cero. Al aislar este valor mínimo y restarlo del resto de la imagen, se mitiga el efecto de la bruma, permitiendo recuperar la verdadera firma espectral de la superficie terrestre.