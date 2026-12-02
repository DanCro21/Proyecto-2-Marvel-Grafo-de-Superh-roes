# Proyecto 2: Marvel — Grafo de Superhéroes (Apache Spark)

Análisis de la red de co-apariciones del Universo Marvel usando **PySpark** (RDDs y DataFrames).

## ¿Qué resuelve?

1. **Superhéroe más popular:** cuenta las apariciones de cada ID con `flatMap` → `map` → `reduceByKey` y cruza el resultado con el diccionario de nombres.
2. **Superhéroe menos popular:** con DataFrames, filtra a los personajes con el mínimo de conexiones (calculado dinámicamente) y hace `join` con los nombres.
3. **Grados de separación (BFS):** implementa Búsqueda en Anchura distribuida sobre un RDD para calcular qué tan lejos están dos superhéroes (ej. Spider-Man e Iron Man) y mostrar el camino.

## Dataset

Red de coapariciones de Marvel: <https://github.com/josepgarcia/datos/tree/main/superhero>

- `Marvel+Names`: diccionario `ID "Nombre"`.
- `Marvel+Graph`: cada línea es un cómic (primer ID = protagonista, resto = acompañantes).

Los datos **no** están en este repositorio; el notebook los descarga automáticamente con `wget` en la carpeta `DATOS/`.

## Cómo ejecutarlo

```bash
pip install pyspark jupyter
jupyter notebook marvel_grafo.ipynb
```

Ejecuta todas las celdas en orden (requiere Java instalado para Spark y conexión a internet para descargar los datos).

## Estructura

```
.
├── marvel_grafo.ipynb   # Notebook con las 3 actividades
├── README.md
└── .gitignore           
```

# Integrantes
- Josue Sifuentes Valdez
- Daniel Croche Soto
- Marco Antonio Galicia Flores
- Felipe Jose Gonzalez Navarrete
- 
  
