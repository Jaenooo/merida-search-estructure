# MéridaSearch — Benchmark de Estructuras de Datos

Análisis y comparación de rendimiento entre distintas estructuras de datos y algoritmos de búsqueda aplicados al catálogo oficial de códigos postales de México (SEPOMEX).

## Contenido del repositorio

* **Notebook (`.ipynb`):** Carga y limpieza del catálogo, implementación de las estructuras de datos y ejecución de pruebas de tiempo de búsqueda.
* **`meridasearch_benchmarks.png`:** Gráfica comparativa con los tiempos de ejecución obtenidos en cada prueba.

## Resultados

![Benchmarks de búsqueda](meridasearch_benchmarks.png)

## Conjunto de datos (`CPdescarga.txt`)

El archivo crudo de datos no se incluye en este repositorio para mantener ligero el historial de versiones. Para ejecutar el notebook de forma local:

1. Descarga el catálogo nacional de códigos postales en formato **TXT** desde el portal oficial de **SEPOMEX** (Correos de México), el cual contiene los 159,591 registros.
2. Guarda el archivo con el nombre `CPdescarga.txt` en la misma carpeta donde se encuentra el archivo `.ipynb`.
3. Ejecuta las celdas del notebook en orden.
