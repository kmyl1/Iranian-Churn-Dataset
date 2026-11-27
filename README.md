# Iranian Churn Dataset

Ficha técnica del conjunto de datos seleccionado como propuesta para el Proyecto de mes 3 de Fundamentos de Inteligencia Artificial, bina 33.

## Descripción del problema

En una compañía de telecomunicaciones, identificar a los clientes que podrían abandonar el servicio permite considerar medidas de retención. El problema consiste en clasificar a cada cliente según su permanencia o abandono, a partir de información histórica sobre sus características y el uso del servicio.

Según la documentación, cada registro representa un cliente. Las variables predictoras reúnen información de los primeros nueve meses y la etiqueta corresponde al estado del cliente al finalizar el mes doce. Existe, por tanto, un intervalo de tres meses entre el cierre del periodo de observación y la determinación del objetivo.

## Procedencia y versión

| Campo | Información |
| --- | --- |
| Nombre original | Iranian Churn |
| Plataforma de descarga | [Kaggle](https://www.kaggle.com/datasets/alinoranianesfahani/iranian-churn-dataset) |
| Fuente original | [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/563/iranian+churn+dataset) |
| DOI | [10.24432/C5JW3Z](https://doi.org/10.24432/C5JW3Z) |
| Publicación original | 8 de abril de 2020 |
| Fecha de descarga de Kaggle | 23 de noviembre de 2026 |
| Archivo | [Customer Churn.csv](./Customer%20Churn.csv) |
| Tamaño | 131 728 bytes |
| Licencia de la fuente original | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

El CSV obtenido de Kaggle coincide byte por byte con el descargado de UCI. Se conserva el archivo sin modificaciones. El número de versión de la publicación de Kaggle está pendiente de confirmación.

SHA-256:

```text
90d5fb6bd1630cd4de4b4d28fcf8b4cb92a8f6ab7484605b0799d47386f7dbe1
```

## Características e inspección preliminar

| Característica | Cantidad |
| --- | ---: |
| Registros originales | 3150 |
| Columnas totales | 14 |
| Predictores originales | 13 |
| Clases | 2 |
| Valores faltantes | 0 |
| Columnas constantes | 0 |
| Repeticiones exactas adicionales | 300 |
| Registros tras retirar duplicados exactos (propuesta) | 2850 |
| Predictores candidatos tras los descartes propuestos | 11 |

La variable objetivo es `Churn`. En el archivo original, la clase 0 corresponde a la permanencia del cliente y la clase 1 al abandono.

| Clase | Original | Porcentaje original | Sin duplicados exactos (propuesta) |
| --- | ---: | ---: | ---: |
| 0 — Permanencia | 2655 | 84,29 % | 2404 |
| 1 — Abandono | 495 | 15,71 % | 446 |
| Total | 3150 | 100 % | 2850 |

Los conteos del escenario de preparación se obtuvieron mediante una inspección preliminar, el CSV publicado conserva los 3150 registros originales.

## Diccionario de variables

Los nombres de las columnas conservan los encabezados del CSV, incluidos los espacios dobles. Los significados se basan en la documentación de UCI y los dominios se contrastaron con el archivo original.

| Variable | Significado | Tipo o codificación | Uso propuesto |
| --- | --- | --- | --- |
| `Call  Failure` | Número de llamadas fallidas | Entero, 0–36 | Predictor |
| `Complains` | Existencia de quejas | 0: no; 1: sí | Predictor |
| `Subscription  Length` | Antigüedad de la suscripción en meses | Entero, 3–47 | Predictor |
| `Charge  Amount` | Nivel de gasto | Ordinal, 0–10 observados | Predictor |
| `Seconds of Use` | Duración total de las llamadas en segundos | Entero, 0–17090 | Predictor |
| `Frequency of use` | Número total de llamadas | Entero, 0–255 | Predictor |
| `Frequency of SMS` | Número total de mensajes de texto | Entero, 0–522 | Predictor |
| `Distinct Called Numbers` | Número de contactos telefónicos distintos según el atributo | Entero, 0–97 | Predictor |
| `Age Group` | Grupo de edad | Ordinal, 1: menor edad a 5: mayor edad | Predictor |
| `Tariff Plan` | Tipo de tarifa | 1: pago por uso; 2: contrato | Predictor |
| `Status` | Estado histórico del cliente | 1: activo; 2: inactivo | Predictor |
| `Age` | Valor de edad asociado al grupo en esta copia | 15, 25, 30, 45 o 55 | Descarte propuesto |
| `Customer Value` | Valor calculado del cliente | Numérico decimal | Descarte propuesto |
| `Churn` | Abandono del servicio | 0: permanencia; 1: abandono | Objetivo |

En la documentación de UCI, el nivel de gasto se describe con un rango de 0 a 9. Sin embargo, en el CSV existen siete registros con valor 10. No se modifica este valor durante la inspección preliminar. Tampoco se dispone de una definición detallada de los intervalos correspondientes a los grupos de edad.

## Variables admisibles y descartes propuestos

Se consideran inicialmente 11 predictores. Se propone excluir `Age` por su correspondencia exacta con `Age Group` y `Customer Value` porque su valor puede reconstruirse a partir de la edad, los segundos de uso y las frecuencias de llamadas y mensajes en las 3150 filas observadas. Estos descartes se plantean por redundancia, no como evidencia de fuga de información.

De acuerdo con la separación temporal descrita por UCI, `Status` y `Complains` son candidatos a predictores históricos. Su admisibilidad se fundamenta en que la información debe estar disponible antes de determinar el abandono; el archivo no incluye fechas individuales que permitan comprobar cada medición por separado.

## Partición propuesta

Durante la inspección se identificaron 2836 perfiles distintos y 14 perfiles con ambas etiquetas. No se presupone que las etiquetas diferentes sean errores, pues clientes distintos pueden presentar las mismas características y tomar decisiones diferentes.

Se propone retirar las repeticiones exactas y conservar las observaciones con etiquetas diferentes. Ante la ausencia de un identificador de cliente, se plantea agrupar por perfiles de las variables admisibles para evitar que perfiles idénticos aparezcan en distintas particiones. La prueba final será de aproximadamente el 20 % y la validación cruzada de tres particiones respetará los grupos y procurará mantener la proporción de clases. La viabilidad concreta de esta estrategia se comprobará durante el desarrollo; no se han generado particiones definitivas ni entrenado modelos.

## Viabilidad académica

El escenario preliminar de preparación supera los mínimos de 1000 registros utilizables y cinco predictores originales útiles. La clase minoritaria también supera los 30 casos recomendados. Con 11 variables candidatas es posible plantear la selección de características mediante un algoritmo genético, utilizando una máscara binaria por predictor original.

Esta ficha documenta unicamente la propuesta de dataset.

## Referencia y licencia

*Iranian Churn* [Conjunto de datos]. (2020). UCI Machine Learning Repository. https://doi.org/10.24432/C5JW3Z

El conjunto de datos original se distribuye bajo CC BY 4.0. Consulta [LICENSE.md](./LICENSE.md) para conocer la atribución y las condiciones de reutilización. Este repositorio es una republicación académica independiente.

