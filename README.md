# Análisis Exploratorio de Ventas utilizando Python, Plotly y DuckDB

## Descripción del proyecto

Este proyecto corresponde al Trabajo Final del módulo **Introducción a SQL y Python para Análisis de Datos**.

Se desarrolló un Análisis Exploratorio de Datos utilizando un conjunto de datos de ventas ficticias, aplicando técnicas de limpieza, exploración, visualización y consultas SQL para obtener información relevante que apoye la toma de decisiones empresariales.

---

## Objetivo

Realizar un análisis exploratorio de un dataset de ventas mediante Python, utilizando pandas para el procesamiento de datos, Plotly para la generación de visualizaciones interactivas y DuckDB para ejecutar consultas SQL directamente sobre DataFrames.

---

## Dataset

El proyecto utiliza un dataset de ventas ficticias que contiene información sobre:

- Fecha
- País
- Ciudad
- Segmento
- Categoría
- Producto
- Cantidad
- Precio Unitario
- Descuento
- Ventas
- Costo
- Utilidad
- Vendedor
- Canal

---

## Tecnologías utilizadas

- Python
- Pandas
- NumPy
- Plotly
- DuckDB
- Google Colab

---

## Etapas desarrolladas

### Carga del dataset

Se importó el archivo Excel utilizando pandas.

### Exploración inicial

Se revisó la estructura del dataset mediante:

- head()
- tail()
- info()
- shape

### Calidad de datos

Se analizaron:

- Valores nulos
- Registros duplicados
- Tipos de datos

### Estadística descriptiva

Se calcularon estadísticas descriptivas para variables numéricas y categóricas.

### Visualizaciones

Se desarrollaron gráficos interactivos con Plotly para analizar:

- Ventas por país
- Ventas por categoría
- Utilidad por segmento
- Evolución mensual de ventas
- Distribución de ventas
- Distribución de utilidades
- Relación entre ventas y utilidad
- Productos con mayores ventas

### Consultas SQL

Se realizaron consultas SQL utilizando DuckDB para:

- Filtrar registros
- Agrupar información
- Calcular indicadores
- Obtener rankings
- Analizar ventas y utilidades

---

## Principales resultados

El análisis permitió identificar diferencias en las ventas y utilidades entre países, categorías y segmentos, además de demostrar cómo Python y SQL pueden integrarse para realizar análisis exploratorios de forma eficiente.

---

## Cómo ejecutar el proyecto

1. Abrir el notebook en Google Colab.
2. Instalar las librerías necesarias.
3. Cargar el archivo **ventas_empresa.xlsx**.
4. Ejecutar todas las celdas en orden.

---

## Nombre y Apellido:

María Vasquez Julca
