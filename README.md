📱 Análisis del comportamiento de clientes de ConnectaTel en Latinoamérica

📌 Introducción

Este proyecto tiene como objetivo analizar el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones con operaciones en México y Colombia, mediante el procesamiento y análisis de datos relacionados con el uso de servicios móviles, específicamente llamadas y mensajes.

A través de técnicas de exploración, limpieza y transformación de datos con Python, se busca identificar patrones de consumo, detectar comportamientos atípicos y comprender las diferencias entre segmentos de clientes según su edad, país y plan contratado.

El análisis permitirá generar información relevante para optimizar la oferta comercial, diseñar mejores planes de telefonía y mejorar la experiencia y satisfacción de los usuarios.

🎯 Objetivo del proyecto

Integrar y analizar información de clientes, planes contratados y actividad de uso de ConnectaTel para identificar patrones de consumo, detectar valores atípicos y establecer diferencias entre segmentos de usuarios.

Los resultados permitirán comprender mejor las necesidades de los clientes y generar recomendaciones comerciales basadas en datos.

💡 Preguntas del negocio

¿Qué segmentos de clientes muestran mayor o menor uso de llamadas y mensajes?

¿Qué usuarios presentan valores atípicos que puedan indicar comportamientos inusuales, fraude o errores de registro?

¿Cómo varía el uso según la edad y el tipo de plan contratado?

¿Qué patrones pueden ayudar a diseñar mejores planes, optimizar la oferta y mejorar la satisfacción del cliente?

🗂️ Origen de datos

Para el desarrollo del proyecto se utilizaron tres fuentes principales de información:

Planes (plans.csv): contiene información sobre los planes disponibles, incluyendo precios, minutos y GB incluidos, así como los costos por consumo adicional.

Clientes (users_latam.csv): contiene información de los usuarios, como edad, ciudad, país, fecha de registro, plan contratado y estado de permanencia (churn).

Uso (usage.csv): contiene información sobre la actividad real de los clientes, incluyendo llamadas, duración y longitud de los mensajes.

📅 Periodo de análisis

El análisis se desarrolla utilizando los registros disponibles en los datasets proporcionados para estudiar el comportamiento de los clientes y su consumo de servicios móviles.

🛠️ Herramientas utilizadas

Jupyter Notebook

Python

pandas

numpy

seaborn

matplotlib

🔄 Flujo general del proyecto

Carga y exploración de datos: importación de los tres datasets y revisión de su estructura, dimensiones y tipos de datos.

Identificación de problemas de calidad: detección de valores nulos, datos inconsistentes, valores especiales (sentinels) y fechas fuera de rango.

Limpieza y transformación: estandarización de tipos de datos, tratamiento de valores faltantes y corrección de inconsistencias.

Análisis estadístico: cálculo de medidas como media, mediana, percentiles y otras estadísticas descriptivas para comprender el comportamiento de los usuarios.

Visualización y detección de outliers: utilización de histogramas y diagramas de caja (boxplots) para identificar distribuciones, sesgos y valores atípicos.

Segmentación de clientes: clasificación de usuarios según edad, país, plan contratado y patrones de consumo.

Análisis de resultados: identificación de patrones de uso y oportunidades comerciales a partir de los resultados obtenidos.

Documentación y publicación: organización del análisis en un Jupyter Notebook y documentación del proyecto mediante este README para su publicación en GitHub.

📊 Análisis y visualizaciones

Durante el desarrollo del proyecto se utilizan diferentes herramientas estadísticas y gráficas para comprender el comportamiento de los clientes.

Entre los análisis realizados se encuentran:

Distribución del consumo de llamadas y mensajes.

Comparación del uso entre clientes de México y Colombia.

Análisis del consumo según grupos de edad.

Comparación de patrones de uso entre los diferentes planes contratados.

Identificación de valores atípicos mediante boxplots.

Análisis de proporciones y distribución de los segmentos de clientes.

📈 Hallazgos principales

El análisis busca identificar los segmentos de clientes con mayores y menores niveles de consumo, así como detectar usuarios cuyo comportamiento se aleja de los patrones habituales.

También permite evaluar posibles diferencias en el uso de llamadas y mensajes según la edad, el país y el plan contratado.

Los resultados servirán para identificar oportunidades de mejora en la oferta comercial y comprender mejor las necesidades de los distintos grupos de usuarios.

📝 Recomendaciones

A partir de los resultados obtenidos, se busca proponer acciones orientadas a:

Diseñar planes que se ajusten mejor a los patrones reales de consumo.

Identificar clientes que podrían beneficiarse de un cambio de plan.

Revisar comportamientos atípicos que puedan representar errores de registro o situaciones que requieran investigación.

Desarrollar estrategias comerciales diferenciadas según la edad, el país y el nivel de consumo.

Mejorar la experiencia del cliente mediante ofertas más alineadas con sus necesidades.

📁 Estructura del proyecto

ConnectaTel/
│
├── data/
│   ├── plans.csv
│   ├── users_latam.csv
│   └── usage.csv
│
├── notebooks/
│   └── connectatel_analysis.ipynb
│
└── README.md

🚀 Conclusión

Este proyecto demuestra cómo el análisis de datos puede ayudar a una empresa de telecomunicaciones a comprender mejor el comportamiento de sus clientes.

Mediante la integración, limpieza, exploración y visualización de diferentes fuentes de información, es posible transformar datos de consumo en información útil para la toma de decisiones comerciales, la optimización de planes y el fortalecimiento de la relación con los usuarios.
