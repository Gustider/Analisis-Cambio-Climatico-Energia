# Análisis de la Transición Energética y su impacto en Emisiones de CO2  
Argentina y Contexto Global (1990–2018)

Procesamiento, limpieza y análisis exploratorio de datos energéticos, emisiones de CO₂, población y PBI para entender la evolución de la matriz energética y su relación con el cambio climático.

![Dashboard principal](img/dashboard_screenshot.png)

## Objetivo del proyecto

Evaluar el avance de las energías renovables y también su impacto real en la reducción de emisiones de CO₂, tanto a nivel local (Argentina) como global, integrando variables socioeconómicas clave (población y PBI per cápita).

## Tecnologías utilizadas

- **Python** 3.12  
- **Pandas** – ETL y transformación de datos  
- **Seaborn / Matplotlib** – Visualización exploratoria   
- **Power BI** – Dashboard final interactivo

## Consideraciones

Este proyecto fue desarrollado como parte de un bootcamp de análisis de datos, utilizando exclusivamente los datasets provistos por la cursada. Por este motivo, los datos no se encuentran actualizados a los últimos años disponibles públicamente. El foco del proyecto está puesto en demostrar el proceso analítico, la limpieza de datos, el modelado y la generación de insights, más que en la actualización puntual de los valores.

## Estructura del repositorio

```plaintext
CAMBIO_CLIMATICO/
├── dashboard/
│   └── Proyecto_cambio_climatico.pbix           # Dashboard interactivo final
├── datos/
│   ├── raw/                            # Datos originales sin modificar
│   ├── intermediate/                   # Datos intermedios de limpieza 
│   └── processed/                      # Datos limpios y estandarizados
│       ├── BI/                         # Archivos optimizados para Power BI
│       ├── energia_mundial/            # Dataset energético global
│       └── PBI_poblacion_mundial/      # Dataset unificado PBI + población
├── img/                                # Capturas y visualizaciones clave
│   ├── dashboard_screenshot.png
│   └── matriz_correlacion.png
└── notebooks/
    ├── 01_co2_arg.ipynb
    ├── 02_renovables_Arg.ipynb
    ├── 03_poblacion_BM.ipynb
    ├── 04_PBI_BM.ipynb
    └── 05_energia_mundial.ipynb

---

