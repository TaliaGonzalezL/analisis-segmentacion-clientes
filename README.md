# analisis-segmentacion-clientes
Análisis de datos de ventas para identificar clientes VIP usando Python y Pandas.
# Análisis de Segmentación de Clientes

## Resumen del Proyecto

Este proyecto es un análisis exploratorio de datos (EDA) realizado con Python y Pandas sobre un conjunto de datos de ventas de una tienda online. El objetivo principal es identificar y segmentar a los clientes en diferentes categorías basadas en su comportamiento de compra para poder responder a la pregunta de negocio: "¿Quiénes son nuestros mejores clientes?".

---

## Problema de Negocio

La empresa necesita una forma clara y basada en datos para identificar a sus clientes más valiosos (VIP). Esta segmentación permitirá al equipo de marketing dirigir campañas personalizadas, mejorar la retención de clientes y optimizar la asignación de recursos.

---

## Proceso de Análisis

El análisis se realizó siguiendo estos pasos:

1.  **Carga de Datos:** Se creó un DataFrame en Pandas con datos de transacciones, incluyendo ID de cliente, producto y precio.
2.  **Agregación de Datos:** Se utilizó la función `.groupby()` para agrupar todas las transacciones por cliente.
3.  **Cálculo de Métricas:** Para cada cliente, se calcularon dos métricas clave:
    *   `Gasto_Total`: La suma total de dinero gastado.
    *   `Numero_Compras`: El conteo total de transacciones realizadas.
4.  **Creación de Segmentos:** Se utilizó la función `np.where` para crear una nueva columna `Segmento`, clasificando a los clientes como "Cliente VIP" si su gasto total superaba los $1000, y "Cliente Regular" en caso contrario.
5.  **Análisis Final:** Se utilizó `.value_counts()` para obtener el conteo final de clientes en cada segmento.

---

## Resultados y Conclusiones

El análisis reveló la siguiente distribución de clientes:

*   **Clientes VIP:** [2]
*   **Clientes Regulares:** [3]

Esta segmentación inicial proporciona una base clara para que el negocio comience a tratar a sus clientes más valiosos de manera diferenciada, potencialmente aumentando la lealtad y el valor de vida del cliente.

---

## Herramientas Utilizadas

*   **Lenguaje:** Python
*   **Librerías:** Pandas, NumPy
