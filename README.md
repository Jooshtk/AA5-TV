# AA5 · Técnicas de Visualización: exploración multivariada y reducción dimensional

**Autor:** Joseph Mateo Montaño Silva. Ingeniería en Ciencia de Datos e Inteligencia Artificial, UNACH Online, periodo 2026-2S.
**Actividad:** Actividad Autónoma 5. Unidad 3: Multidimensionalidad. Tema 1: Múltiples variables y dimensiones.

## Contenido

| Archivo | Descripción |
|---|---|
| `Montano_Joseph_Unidad3_Tema1.ipynb` | Cuaderno ejecutable con la matriz de dispersión, las coordenadas paralelas normalizadas, el PCA con p = 2, la segmentación por k-medias, los glifos de estrella, las curvas de Andrews y la interpretación. |
| `taxis.csv` | Copia del conjunto de datos: 6 433 viajes de taxi de Nueva York de marzo de 2019, de NYC TLC, distribuido por seaborn. |

## Cómo ejecutarlo

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jooshtk/AA5-TV/blob/main/Montano_Joseph_Unidad3_Tema1.ipynb)

1. Abre el cuaderno en Google Colab con el botón de arriba.
2. Elige **Entorno de ejecución → Ejecutar todas**.
3. El cuaderno carga los datos con `seaborn.load_dataset("taxis")`. Si no hay conexión, lee `taxis.csv`, que en Colab debe subirse a la sesión.

Librerías: pandas, numpy, scikit-learn, matplotlib, seaborn y plotly. Todas vienen instaladas en Colab.

## Datos

NYC Taxi & Limousine Commission (2019). *TLC trip record data*. Muestra distribuida en el repositorio público de datos de seaborn (Waskom, 2021).
