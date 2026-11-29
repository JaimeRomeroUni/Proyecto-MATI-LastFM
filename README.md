# Análisis de redes musicales en Last.fm

Proyecto desarrollado por Julia Rodríguez, Jaime Romero, Iván Ruiz y Donato Julián Trigueros para la asignatura Matemática Aplicada a las Tecnologías de la Información de la Escuela Técnica Superior de Ingeniería Informática (ETSII), Universidad de Sevilla.

<p align="center">
  <img src="images/rosalia/com_louvain_pond.svg" alt="Partición óptima de comunidades mediante Louvain ponderado" width="750">
</p>

## Descripción

Este repositorio contiene el código reproducible, los conjuntos de datos extraídos, las visualizaciones vectoriales y las tablas completas de resultados del estudio sobre la red egocéntrica de artistas similares a ROSALÍA en Last.fm (radio $r = 2$ con cierre de frontera: 246 nodos y 1.492 aristas no dirigidas).

El trabajo replica el enfoque topológico binario de Silvia Donker (2019) sobre Spotify y lo amplía mediante un modelo ponderado construido a partir del índice de afinidad (`match`) de la API de Last.fm, contrastando métricas de centralidad, algoritmos de detección de comunidades y el filtrado progresivo de lazos débiles (hipótesis de Granovetter).

## Estructura del repositorio

```text
Proyecto-MATI-LastFM/
├── MATI_LastFM.ipynb                  # Notebook principal con extracción, análisis y exportación
├── datos/
│   └── rosalia/
│       ├── artistas.csv               # Metadatos de los 246 artistas
│       └── relaciones.csv             # Lista de 1.492 aristas no dirigidas con peso (match)
├── gephi/
│   └── red_rosalia.gexf               # Grafo enriquecido listo para importar en Gephi
├── images/
│   └── rosalia/                       # 15 visualizaciones (.svg) exportadas desde Gephi
└── resultados/
    └── rosalia/                       # 7 tablas resumen generadas por el notebook (.csv)
```

## Requisitos e instalación

El notebook está desarrollado en Python 3 y requiere las siguientes librerías:

```bash
pip install networkx pandas numpy scipy matplotlib requests
```

## Guía de ejecución y reproducibilidad

### 1. Reproducir el estudio con los datos ya extraídos (sin API Key)
Los ficheros congelados de la red de ROSALÍA ya están incluidos en `datos/rosalia/`, por lo que no es necesario realizar peticiones a la API para reproducir los cálculos:

1. Abra `MATI_LastFM.ipynb`.
2. Ejecute las celdas de Configuración (celdas 1-4) y Funciones de consulta/construcción (celdas 5-6).
3. Omita la celda de ejecución de descarga (`construir_red_api` y `guardar_datos_csv`) para no sobrescribir los datos ni esperar tiempos de red.
4. Ejecute directamente desde Creación del grafo (`crear_grafo()`) hasta el final del notebook.

### 2. Generar la red de cualquier otro artista
Si desea construir y analizar la red egocéntrica de otro artista desde cero:

1. Obtenga una clave gratuita en [Last.fm API](https://www.last.fm/api/account/create).
2. En la segunda celda de código del notebook, introduzca su clave en `API_KEY` (o defina la variable de entorno `LASTFM_API_KEY`).
3. En la tercera celda, modifique `ARTISTA_INICIAL` (y opcionalmente `LIMITE_SIMILARES` o `PROFUNDIDAD`).
4. Ejecute todas las celdas en orden; el notebook creará automáticamente las subcarpetas correspondientes en `datos/`, `resultados/` y `gephi/`.

## Uso del grafo en Gephi

El archivo `gephi/red_rosalia.gexf` incluye el tamaño inicial de los nodos escalado por número de oyentes (`listeners`), todas las métricas de centralidad calculadas y las 6 particiones de comunidades precalculadas (`com_gn_bin`, `com_gn_pond`, `com_cnm_bin`, `com_cnm_pond`, `com_louvain_bin`, `com_louvain_pond`).

1. Abra `gephi/red_rosalia.gexf` en Gephi.
2. En el panel Distribución (Layout), seleccione ForceAtlas 2, active *Evitar el solapamiento (Prevent Overlap)* y pulse Ejecutar hasta estabilizar la disposición espacial.
3. En Apariencia → Nodos → Partición, seleccione cualquiera de los 6 atributos de comunidad para colorear los grupos sobre la misma estructura espacial, o cambie el Tamaño (Ranking) según métricas como `intermediacion_pond` o `fuerza`.

## Referencia principal

* Donker, S. (2019). *Networking data. A network analysis of Spotify's socio-technical related artist network*. International Journal of Music Business Research, 8(1), 67-101.