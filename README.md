# Proyecto 6 — Análisis de ConnectaTel

## Objetivo del proyecto

Analizar el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones con operaciones en México y Colombia, utilizando datos registrados hasta 2024. El objetivo es conocer cómo utilizan las llamadas y los mensajes, detectar datos incorrectos y consumos atípicos, y encontrar oportunidades para mejorar los planes ofrecidos.

## Datasets utilizados

- **plans.csv:** información de los planes, precios y beneficios.
- **users_latam.csv:** información de los clientes, como edad, ciudad, fecha de registro y plan contratado.
- **usage.csv:** registros de uso de llamadas y mensajes, incluyendo duración y longitud.

Los archivos se leen desde la carpeta `/datasets/` en el notebook.

## Herramientas

- Python
- pandas y NumPy
- Matplotlib y Seaborn
- Jupyter Notebook

## Etapas del análisis

1. **Carga y exploración:** se cargaron los tres datasets y se revisaron las primeras filas, columnas y tipos de datos.
2. **Calidad de datos:** se identificaron valores nulos, sentinels y fechas fuera del período de análisis.
3. **Limpieza:** se sustituyó el valor inválido `-999` en `age` por la mediana, se convirtió `?` en `city` a valor nulo y se marcaron como faltantes las fechas de registro posteriores a 2024. Se conservaron los nulos estructurales en duración y longitud según el tipo de actividad.
4. **Resumen por usuario:** se agruparon los registros de uso para calcular cantidad de mensajes, cantidad de llamadas y total de minutos de llamadas por cliente.
5. **Estadísticas y visualizaciones:** se calcularon estadísticas descriptivas y se crearon histogramas para comparar las distribuciones de edades y consumo por plan.
6. **Outliers:** se utilizaron boxplots y el método IQR para identificar valores atípicos en mensajes, llamadas y minutos.
7. **Segmentación:** se clasificaron los clientes en grupos de edad (Joven, Adulto y Adulto Mayor) y de uso (Bajo uso, Uso medio y Alto uso).
8. **Conclusiones:** se redactaron observaciones y recomendaciones comerciales a partir de los resultados.

## Resultados principales

- El grupo de **Uso medio** es el más numeroso.
- El grupo de edad **Adulto (30 a 59 años)** concentra la mayor cantidad de clientes.
- El método IQR identificó **46** valores atípicos en cantidad de mensajes, **30** en cantidad de llamadas y **109** en minutos de llamadas. Estos datos no se eliminaron automáticamente, ya que podrían representar consumo real.
- Los resultados sugieren estudiar planes más flexibles para clientes con diferentes niveles de consumo.

## Cómo ejecutar el notebook

1. Descarga o clona este repositorio.
2. Abre el archivo `.ipynb` del proyecto en Jupyter Notebook o Google Colab.
3. Asegúrate de tener instaladas las librerías necesarias: `pandas`, `numpy`, `matplotlib` y `seaborn`.
4. Coloca los archivos `plans.csv`, `users_latam.csv` y `usage.csv` en la carpeta `/datasets/`, o ajusta las rutas de `pd.read_csv()` a donde guardaste los archivos.
5. Ejecuta las celdas en orden, desde la importación de librerías hasta las conclusiones.

## Guía breve de reproducción

El notebook primero carga y valida los datos; luego realiza la limpieza, genera una tabla agregada por usuario (`usage_agg`) y la combina con la tabla de clientes para crear `user_profile`. A partir de este DataFrame se elaboran estadísticas, gráficos, análisis de outliers y segmentos. Para reproducir los resultados, utiliza los mismos tres archivos CSV y ejecuta todas las celdas en el orden indicado.

## Nota

Este es un proyecto educativo de análisis de datos. Los valores atípicos son señales para investigar y no necesariamente errores o indicios de fraude.
