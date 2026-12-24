# EverPeak | Análisis estadístico de pedidos

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/meloxddash-ship-it/everpeak-analysis/blob/main/notebooks/everpeak_analysis.ipynb)

Práctica del sprint 7 de TripleTen. El objetivo es identificar problemas de calidad en los pedidos de EverPeak, estudiar cómo se distribuyen los importes y clasificar las compras por edad y gasto.

El [notebook de análisis](notebooks/everpeak_analysis.ipynb) adapta el material didáctico proporcionado por TripleTen. Incluye revisión de nulos por columna, identificación de marcadores inválidos, limpieza, histogramas, diagramas de caja, comparación de IQR y puntuación Z y segmentación. El ejemplo de notas ilustra por qué dos grupos con la misma media pueden tener distribuciones distintas.

## Cómo reproducirlo

1. Abre el notebook con el botón de Colab o desde Jupyter. Utiliza Python con pandas, NumPy, Seaborn y Matplotlib.
2. Obtén en el curso los archivos `everpeak_retail.csv`, `everpeak_clean.csv` y `math_class.csv`. Los datos no forman parte del repositorio.
3. En Colab, sube los tres archivos al directorio de trabajo. En Jupyter puedes colocarlos en `data/`. En el entorno del curso se busca primero en `/datasets/`.
4. Ejecuta las celdas en orden. El proceso de limpieza escribe `everpeak_procesado.csv` por separado para conservar la versión de referencia del curso.

## Estructura

- `notebooks/everpeak_analysis.ipynb` contiene el análisis y los ejercicios.
- `README.md` explica el caso y su ejecución.

En Grocery, el gasto medio supera a la mediana. Para describir el pedido habitual usaría la mediana y revisaría las compras de alto importe por separado.
