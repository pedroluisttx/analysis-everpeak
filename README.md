# analysis-everpeak

Este repositorio contiene el análisis exploratorio e integración de datos de indicadores económicos, ambientales y de congestión vial en **15 ciudades de América Latina** (7 países).

El proyecto integra dos fuentes de datos complementarias:
- **`oecd_city_economy.csv`**: contiene **30 registros** y **7 columnas** correspondientes a los años **2023 y 2024** con indicadores de PIB per cápita, desempleo, calidad del aire (`PM2.5`) y población, incluyendo problemas de formato local y anomalías puntuales (como en Fortaleza 2023 y Santiago 2024).
- **`tomtom_traffic.csv`**: contiene **1,004,464 registros** y **12 columnas** con métricas intradiarias de congestión vehicular (`jams_delay`, `traffic_index_live`, tiempos de viaje, etc.).

## 📂 Contenido del repositorio

- `notebooks/city_economy_traffic_analysis.ipynb`
  → Notebook principal con inspección inicial, estandarización de columnas (`snake_case`), limpieza de tipos de datos, auditoría de anomalías, cruce de datasets (`merge`), visualizaciones y conclusiones.
- `data/oecd_city_economy.csv`
  → Dataset con indicadores económicos, ambientales y demográficos por ciudad y año.

## ▶ Cómo abrir el notebook en Google Colab

Haz clic en el siguiente botón:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](URL_DEL_NOTEBOOK_EN_GITHUB)

O:

1. Abre el archivo `.ipynb` en GitHub
2. Haz clic en **Open in Colab**

## 📘 Cómo reproducir el análisis

1. Abre `notebooks/city_economy_traffic_analysis.ipynb`
2. Ejecuta las celdas en orden
3. El notebook carga los datasets desde `/data/` o desde un enlace público (según corresponda)

## 🧠 Objetivo del análisis

- Identificar problemas de formato, tipos de datos y anomalías en las fuentes originales
- Construir un pipeline de limpieza y estandarización reproducible (`snake_case`, conversión numérica y de fechas `UTC`)
- Integrar indicadores macroeconómicos y ambientales (`OECD`) con métricas de congestión vial (`TomTom`)
- Evaluar la relación entre el PIB per cápita (`city_gdp_capita`) y los niveles de congestión (`jams_delay`) en las ciudades analizadas
- Generar insights y recomendaciones visuales claras para el análisis urbano y de movilidad
