# ¿Qué hace que una carrera de Fórmula 1 sea emocionante?

**Análisis exploratorio de los factores que determinan la valoración (SCORE) que el público da a un Gran Premio de F1.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-4c72b0)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

Proyecto de *Open Data* (Reto Oracle) del grado en **Ingeniería Matemática aplicada al Análisis de Datos**, Universidad Europea (2024).

---

## Resultado principal

![Factores asociados al SCORE](images/resumen_score.png)

Analizamos los 235 Grandes Premios que tienen valoración de la audiencia (2008–2020). Con ellos:

- **Los adelantamientos son el factor más relacionado con la valoración** (r = 0,42). Cuantas más posiciones cambian en pista, mejor puntúa el público la carrera.
- **La lluvia sube la nota.** Las carreras en mojado obtienen un SCORE medio de **7,86** frente a **6,61** en seco (r = 0,32), aunque solo el 13 % de las carreras de la historia se han disputado en mojado.
- **Los abandonos también suman** (r = 0,30): la incertidumbre que generan las retiradas hace la carrera más imprevisible.
- **Salir primero es una gran ventaja:** el **42 %** de las victorias se consiguen desde la *pole position*.

> Son correlaciones, no relaciones causales. Además, la muestra con valoración es pequeña (235 carreras, 30 de ellas en mojado).

## Datos

Seis tablas históricas de la F1 (1950–2021), proporcionadas en el reto:

| Tabla | Filas | Contenido |
|---|---:|---|
| `RACES` | 1.042 | Carreras, circuito, clima, abandonos, adelantamientos y **SCORE** (0–10) |
| `RESULTS` | 25.357 | Resultado de cada piloto en cada carrera |
| `DRIVER_STANDINGS` | 33.394 | Clasificación del campeonato tras cada carrera |
| `LAP_TIMES` | 304.954 | Tiempo de cada vuelta de cada piloto |
| `PIT_STOPS` | 8.828 | Paradas en boxes |
| `SAFETY_CAR` | 136 | Apariciones del coche de seguridad |

## Metodología

El notebook [`notebooks/analisis_formula1.ipynb`](notebooks/analisis_formula1.ipynb) recorre todo el proceso:

1. **Diccionario de datos.** Documentamos cada variable de las seis tablas.
2. **Limpieza y calidad del dato.**
   - Eliminamos columnas vacías y duplicados y revisamos ceros y nulos en cada columna. Los ceros que tienen sentido en el dominio (0 puntos, 0 victorias…) se conservan y se justifican.
   - **Imputación basada en la lógica del dominio:** reconstruimos variables derivadas a partir de otras (por ejemplo, `DELTA_POINTS = POINTS − POINTS_OF_LOWER_POSITION`) y usamos desplazamientos por piloto y carrera (`groupby().shift()`).
   - **Imputación estadística justificada con diagramas de caja:** mediana si la distribución es asimétrica y media si es simétrica y no tiene valores atípicos. Para el coche de seguridad, usamos la media del mismo circuito con el mismo número de apariciones.
   - **Ingeniería de variables:** tiempos acumulados por piloto y medianas por vuelta en `LAP_TIMES`.
3. **Análisis exploratorio:** mapas de correlación, efecto del clima, abandonos a lo largo del tiempo, estrategia de paradas, dominio de pilotos y equipos, y ventaja de la *pole*.

<table>
  <tr>
    <td><img src="images/correlacion_score.png" alt="Matriz de correlación del SCORE"></td>
    <td><img src="images/victorias_desde_pole.png" alt="Victorias desde la pole"></td>
  </tr>
  <tr>
    <td><img src="images/paradas_pits_por_anio.png" alt="Paradas en boxes por año"></td>
    <td><img src="images/carrera_mas_rapida_por_anio.png" alt="Carrera más rápida de cada año"></td>
  </tr>
</table>

## Cómo ejecutarlo

```bash
git clone https://github.com/46Wen/f1-race-score-analysis.git
cd f1-race-score-analysis
pip install -r requirements.txt
jupyter notebook notebooks/analisis_formula1.ipynb
```

El notebook lee los datos originales de `data/raw/` y guarda las versiones limpias en `data/processed/`.

## Estructura

```
├── data/
│   ├── raw/            # CSV originales
│   └── processed/      # CSV limpios (los genera el notebook)
├── images/             # Gráficos destacados
├── notebooks/
│   └── analisis_formula1.ipynb
└── requirements.txt
```

## Autoría

Proyecto universitario realizado en grupo de tres personas. Esta versión del repositorio la publica y mantiene
**Wenjie Jiang** ([@46Wen](https://github.com/46Wen)).
