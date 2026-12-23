# telecom-analysis
tutoriales tripleten
# Análisis de uso de ConnectaTel

## Objetivo

Analizar los patrones de uso de los servicios de ConnectaTel según el tipo de plan, incluyendo mensajes, llamadas y minutos de llamada. El análisis busca identificar segmentos de clientes, revisar la calidad de los datos y generar recomendaciones para mejorar la oferta comercial.

## Datasets utilizados

- **Datos de comunicaciones:** aproximadamente 40.000 registros, con campos como `id`, `user_id`, `type` (`text` o `call`) y medidas de longitud o duración.
- **Datos de clientes y uso agregado:** aproximadamente 4.000 registros, con variables como edad, plan y cantidad de mensajes, llamadas y minutos de llamada.

> Completa esta sección con los nombres y las rutas reales de los archivos utilizados: `[archivo.csv]`, `[archivo.csv]`.

## Etapas del análisis

1. Carga e inspección de los datos.
2. Revisión de tipos de variables, valores faltantes y valores inválidos; por ejemplo, el valor `-999` detectado en `age`.
3. Limpieza y preparación de los datos.
4. Análisis descriptivo de edad y niveles de uso.
5. Comparación de distribuciones por tipo de plan.
6. Visualización de patrones y revisión de valores atípicos.
7. Elaboración de insights y recomendaciones para el negocio.

## Cómo ejecutar el notebook

1. Abre Google Colab y selecciona **Archivo > Subir notebook**.
2. Sube el notebook `[nombre_del_notebook].ipynb`.
3. Sube los datasets requeridos o conecta Google Drive.
4. Revisa y, si es necesario, actualiza en el notebook las rutas de acceso a los archivos.
5. Selecciona **Entorno de ejecución > Ejecutar todas**.

## Guía breve de reproducción

- Usa los archivos de datos originales indicados en este README.
- Ejecuta las celdas del notebook en orden, desde la carga de datos hasta las conclusiones.
- No omitas los pasos de limpieza y validación.
- Si cambias los archivos o las rutas, confirma que los nombres de columnas coincidan con los usados en el notebook.
- Para reproducir los resultados, conserva las mismas reglas de tratamiento de valores faltantes e inválidos y las mismas versiones de las dependencias, si están especificadas.
