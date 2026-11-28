# Análisis de notas de estudiantes

**Proyecto de análisis y visualización de datos con Python en Google Colab**

**Integrantes:**

Luis Quiñones Hermosa

Verónica Quiñones Hermosa


Repositorio: [Luchoaqp00/notas-estudiantes](https://github.com/Luchoaqp00/notas-estudiantes) · Notebook principal: [`02_analisis_notas.ipynb`](https://colab.research.google.com/github/Luchoaqp00/notas-estudiantes/blob/main/notebooks/02_analisis_notas.ipynb)

---

## Contenido

1. [Introducción](#1-introducción)
2. [Marco teórico de las tecnologías y librerías usadas](#2-marco-teórico-de-las-tecnologías-y-librerías-usadas)
3. [Descripción del dataset usado](#3-descripción-del-dataset-usado)
4. [Descripción de los pasos realizados en el proyecto](#4-descripción-de-los-pasos-realizados-en-el-proyecto)
   - [4.1. Visualizaciones generadas](#41-visualizaciones-generadas)
5. [Conclusiones](#5-conclusiones)
6. [Bibliografía](#6-bibliografía)

---

## 1. Introducción

En un colegio, las notas de los estudiantes suelen guardarse en lugares distintos. Las calificaciones se registran en hojas de cálculo que los docentes exportan como archivos CSV, mientras que los datos de cada estudiante (nombre, sección, distrito) se guardan en una base de datos institucional. Para responder preguntas como *¿en qué curso hay más estudiantes en riesgo?* o *¿cómo evoluciona el rendimiento de cada sección durante el año?*, primero hay que unir ambas fuentes, limpiar los errores de registro y luego visualizar los resultados.

Este proyecto reproduce ese escenario. Su objetivo es construir un flujo de análisis de datos completo en **Google Colab** que:

- consuma un archivo **CSV** y una base de datos **SQL** usando la librería **Pandas**;
- detecte y corrija problemas de calidad en los datos;
- combine ambas fuentes en un único dataset final;
- genere visualizaciones con tres herramientas distintas: **Matplotlib** (gráficos estáticos), **Bokeh** (gráficos interactivos) y **PyGWalker** (exploración visual libre).

El repositorio contiene el dataset inicial, el script SQL de la base de datos, el notebook que la genera, el notebook de análisis y el dataset final.

| Archivo | Descripción |
|---|---|
| `data/notas.csv` | Dataset inicial (con errores intencionales) |
| `sql/estudiantes.sql` | Script SQL de la base de datos |
| `notebooks/01_crear_base_datos.ipynb` | Notebook que genera la base de datos SQLite |
| `notebooks/02_analisis_notas.ipynb` | Notebook principal del análisis |
| `data/notas_final.csv` | Dataset final, limpio y unido |


---

## 2. Marco teórico de las tecnologías y librerías usadas

### 2.1. Python

Python es un lenguaje de programación interpretado, de propósito general y de sintaxis legible. Se ha convertido en uno de los lenguajes más usados en ciencia de datos gracias a su amplio ecosistema de librerías científicas (NumPy, Pandas, Matplotlib, entre otras), que permiten cubrir todo el ciclo del análisis: obtención, limpieza, transformación, modelado y visualización de datos.

### 2.2. Google Colab y los notebooks de Jupyter

**Google Colaboratory (Colab)** es un servicio gratuito de Google que permite escribir y ejecutar código Python desde el navegador, sin instalar nada en la computadora. Funciona sobre el formato de **notebooks de Jupyter** (`.ipynb`), que combinan en un mismo documento celdas de código, sus resultados (tablas, gráficos) y texto explicativo en Markdown. Este formato favorece la **reproducibilidad**: cualquier persona puede abrir el notebook y volver a ejecutar el análisis paso a paso.

Colab trae preinstaladas las principales librerías de ciencia de datos y permite instalar otras con `pip`. Además, se integra con GitHub, lo que permite abrir un notebook directamente desde un repositorio. Una característica importante es que **el entorno es temporal**: los archivos creados durante una sesión se borran al cerrarla. Por eso, en este proyecto los datos se leen directamente desde GitHub y la base de datos se recrea en cada ejecución.

### 2.3. Pandas

**Pandas** es la librería de Python más utilizada para la manipulación y el análisis de datos tabulares. Su estructura principal es el **DataFrame**, una tabla bidimensional con filas y columnas etiquetadas, similar a una hoja de cálculo o a una tabla SQL. Las funciones de Pandas usadas en este proyecto son:

| Función | Uso en el proyecto |
|---|---|
| `pd.read_csv()` | Leer el archivo CSV de notas (incluso desde una URL) |
| `pd.read_sql()` | Ejecutar una consulta SQL y obtener el resultado como DataFrame |
| `info()`, `value_counts()`, `duplicated()`, `isna()` | Explorar el dataset y detectar problemas |
| `pd.to_numeric()`, `drop_duplicates()`, `dropna()` | Limpiar los datos |
| `merge()` | Unir las notas con los datos de los estudiantes |
| `groupby()`, `agg()`, `pivot()` | Calcular promedios y resúmenes |
| `pd.cut()` | Clasificar las notas en niveles de logro |
| `to_csv()` | Exportar el dataset final |

### 2.4. SQL y SQLite

**SQL** (*Structured Query Language*) es el lenguaje estándar para crear, consultar y administrar **bases de datos relacionales**, en las que la información se organiza en tablas relacionadas entre sí mediante claves. En este proyecto se usan las instrucciones `CREATE TABLE` (crear la tabla), `INSERT INTO` (cargar registros) y `SELECT ... GROUP BY ... ORDER BY` (consultar y agrupar).

**SQLite** es un motor de base de datos relacional que guarda toda la base en **un solo archivo** y no necesita un servidor. Python lo incluye en su biblioteca estándar a través del módulo `sqlite3`, por lo que no requiere instalación. Esto lo hace ideal para un entorno como Colab: el notebook descarga el script `estudiantes.sql`, crea el archivo `estudiantes.db` y lo consulta con Pandas en pocos segundos. Las consultas escritas para SQLite usan SQL estándar, por lo que el proyecto podría migrarse a MySQL o PostgreSQL cambiando solo la conexión.

### 2.5. Matplotlib

**Matplotlib** es la librería fundacional de visualización en Python. Genera **gráficos estáticos** (imágenes) de alta calidad, adecuados para informes y publicaciones, y ofrece un control detallado sobre cada elemento del gráfico: ejes, colores, etiquetas, líneas de referencia y leyendas. Muchas otras librerías (incluidos los gráficos integrados de Pandas) están construidas sobre ella. En el proyecto se usa para un **diagrama de cajas** (*boxplot*) y un **gráfico de barras horizontales**.

### 2.6. Bokeh

**Bokeh** es una librería para crear **visualizaciones interactivas** que se muestran en el navegador. A diferencia de Matplotlib, que produce imágenes fijas, Bokeh genera gráficos basados en JavaScript que permiten al usuario hacer zoom, desplazarse, ver el valor exacto de un punto al pasar el mouse (*tooltips*) u ocultar series desde la leyenda. En un notebook se activa con `output_notebook()` y los gráficos se muestran con `show()`.

### 2.7. PyGWalker

**PyGWalker** (*Python binding of Graphic Walker*) es una librería desarrollada por Kanaries que convierte un DataFrame de Pandas en una **interfaz de exploración visual tipo Tableau** dentro del notebook. El usuario construye gráficos **arrastrando y soltando** columnas en los ejes, el color o los filtros, sin escribir código. PyGWalker distingue dos tipos de campos:

- **Dimensiones:** variables categóricas que sirven para agrupar (sección, curso, distrito).
- **Medidas:** variables numéricas que se pueden agregar con suma, promedio, máximo, etc. (la nota).

Clasificar bien cada campo es importante. Si una variable numérica se toma como dimensión, los resultados son incorrectos. Por eso, en el proyecto se indica explícitamente el tipo de cada columna mediante `FieldSpec` (ver sección 4).

### 2.8. Git y GitHub

**Git** es un sistema de control de versiones que registra los cambios de los archivos de un proyecto. **GitHub** es una plataforma que aloja repositorios Git en la nube y permite compartirlos, documentarlos (README y wiki) y colaborar. En este proyecto, GitHub cumple además una función técnica: actúa como **fuente de datos**, ya que el notebook lee el CSV y el script SQL desde las direcciones *raw* del repositorio (`raw.githubusercontent.com`).

---

## 3. Descripción del dataset usado

> **Nota:** los datos son sintéticos (ficticios). Se generaron usando una semilla fija (`42`), por lo que el resultado es reproducible. Representan las notas de un año escolar de 120 estudiantes de un colegio de Arequipa.

### 3.1. Fuente 1: archivo CSV de notas (`data/notas.csv`)

Contiene **2415 registros**, uno por cada estudiante, curso y bimestre (120 estudiantes × 5 cursos × 4 bimestres = 2400, más 15 filas duplicadas).

| Columna | Tipo | Descripción |
|---|---|---|
| `id_estudiante` | Entero | Identificador del estudiante; relaciona el CSV con la base de datos |
| `curso` | Texto | Matemática, Comunicación, Ciencia y Tecnología, Inglés, Historia |
| `bimestre` | Entero | Periodo del año escolar (1 a 4) |
| `nota` | Texto / número | Calificación en escala vigesimal (0 a 20) |

Para practicar la limpieza de datos, el archivo incluye errores intencionales que imitan los de un registro real:

| Problema | Cantidad | Ejemplo |
|---|---|---|
| Nombres de curso escritos de varias formas | 40 | `matematica`, `MATEMÁTICA`, `ingles ` |
| Notas vacías | 25 | *(celda en blanco)* |
| Notas con texto en lugar de número | 8 | `AD`, `s/n`, `--` |
| Notas fuera del rango 0–20 | 6 | `25`, `32`, `-1`, `99` |
| Filas duplicadas | 15 | misma fila repetida |

### 3.2. Fuente 2: base de datos SQL (`sql/estudiantes.sql`)

Script SQL que crea la tabla `estudiantes` en SQLite e inserta 120 registros (61 hombres y 59 mujeres, 30 por sección).

```sql
CREATE TABLE estudiantes (
    id_estudiante INTEGER PRIMARY KEY,
    nombres       TEXT    NOT NULL,
    apellidos     TEXT    NOT NULL,
    sexo          TEXT    CHECK (sexo IN ('F', 'M')),
    seccion       TEXT    NOT NULL,
    distrito      TEXT    NOT NULL,
    anio_ingreso  INTEGER
);
```

| Columna | Descripción |
|---|---|
| `id_estudiante` | Clave primaria |
| `nombres`, `apellidos` | Datos del estudiante |
| `sexo` | F / M |
| `seccion` | A, B, C o D |
| `distrito` | Distrito de residencia: Cercado, Cayma, Yanahuara, Cerro Colorado, Paucarpata, Socabaya, J. L. Bustamante y Rivero, Miraflores |
| `anio_ingreso` | Año de ingreso al colegio (2022, 2023 o 2024) |

### 3.3. Dataset final (`data/notas_final.csv`)

Resultado de limpiar las notas y unirlas con la tabla de estudiantes. Contiene **2361 registros válidos** y **11 columnas**:

`id_estudiante`, `estudiante`, `sexo`, `seccion`, `distrito`, `anio_ingreso`, `curso`, `bimestre`, `nota`, `estado`, `nivel`

Las dos últimas columnas se crearon durante el análisis:

| Columna nueva | Regla |
|---|---|
| `estado` | **Aprobado** si la nota es 11 o más; **En riesgo** si es menor a 11 (nota mínima aprobatoria de la escala vigesimal) |
| `nivel` | **En inicio** (0–10), **En proceso** (11–13), **Logro esperado** (14–17), **Logro destacado** (18–20) |

Los nombres de los niveles toman como referencia la escala de calificación del Currículo Nacional de la Educación Básica del Perú (C, B, A y AD). Los **rangos numéricos** de cada nivel son una equivalencia definida para este proyecto.

---

## 4. Descripción de los pasos realizados en el proyecto

```
notas.csv (GitHub) ───────► pd.read_csv() ──► Exploración ──► Limpieza ──┐
                                                                         ├──► merge() ──► Nuevas columnas ──► Visualizaciones ──► notas_final.csv
estudiantes.sql (GitHub) ──► SQLite ──► pd.read_sql() ───────────────────┘
```

### Paso 1. Preparar el entorno

Se instalan las librerías que Colab no trae por defecto (`pip install pygwalker bokeh`), se importan las librerías y se define la dirección base del repositorio:

```python
BASE = "https://raw.githubusercontent.com/Luchoaqp00/notas-estudiantes/main"
```

Con esta dirección, el notebook lee los archivos **directamente desde GitHub**, sin clonar el repositorio ni subir archivos a Colab.

### Paso 2. Cargar los datos

**CSV:** se lee con Pandas desde la URL del repositorio.

```python
df_notas = pd.read_csv(f"{BASE}/data/notas.csv")
```

**Base de datos SQL:** se descarga el script `estudiantes.sql`, se ejecuta en SQLite para crear la base `estudiantes.db` y se lee la tabla con Pandas.

```python
script_sql = urllib.request.urlopen(f"{BASE}/sql/estudiantes.sql").read().decode("utf-8")
con = sqlite3.connect("estudiantes.db")
con.executescript(script_sql)
df_estudiantes = pd.read_sql("SELECT * FROM estudiantes", con)
```

También se muestra cómo ejecutar consultas SQL desde Pandas, por ejemplo para contar estudiantes por distrito con `GROUP BY`. El notebook `01_crear_base_datos.ipynb` realiza este mismo proceso por separado, como referencia.

### Paso 3. Explorar los datos

Antes de analizar, se revisa la calidad del CSV con `info()`, `duplicated()`, `isna()` y `value_counts()`. Así se identifican las 15 filas duplicadas, las 25 notas vacías, los 12 nombres de curso distintos (cuando deberían ser 5) y los valores de nota que no son números válidos.

### Paso 4. Limpiar los datos

| Problema | Solución aplicada | Resultado |
|---|---|---|
| Cursos escritos de varias formas | Quitar espacios, tildes y mayúsculas para compararlos y reemplazarlos por el nombre oficial | 5 cursos |
| Notas con texto (`AD`, `s/n`) | `pd.to_numeric(errors="coerce")` las convierte en vacías | — |
| Notas fuera de 0–20 | Se anulan las que no cumplen `between(0, 20)` | — |
| Filas duplicadas | `drop_duplicates()` por estudiante, curso y bimestre | 15 eliminadas |
| Notas vacías | `dropna()`, porque no se pueden promediar | 39 eliminadas |

Al final de la limpieza, la columna `nota` queda como número entero y el dataset pasa de **2415** a **2361** registros.

### Paso 5. Unir las fuentes y crear nuevas columnas

Las notas limpias se unen con la tabla de estudiantes mediante `merge()` usando la columna común `id_estudiante`. Luego se crean las columnas `estudiante` (nombre completo), `estado` y `nivel` (ver sección 3.3), y se calcula una tabla resumen por curso con el promedio, la nota mínima y máxima, y el porcentaje de notas en riesgo.

| Curso | Promedio | Nota mín. | Nota máx. | % en riesgo |
|---|---|---|---|---|
| Matemática | 12.2 | 5 | 19 | 26.0 % |
| Ciencia y Tecnología | 13.0 | 6 | 19 | 16.0 % |
| Inglés | 13.2 | 6 | 20 | 15.9 % |
| Comunicación | 13.8 | 8 | 20 | 5.6 % |
| Historia | 14.1 | 8 | 20 | 4.8 % |

### Paso 6. Visualizar

Se generan cuatro visualizaciones con las tres herramientas, descritas en la sección 4.1.

### Paso 7. Exportar el dataset final

El DataFrame final se guarda como `notas_final.csv` con `to_csv()`. En Colab el archivo se descarga automáticamente para subirlo a la carpeta `data/` del repositorio.

### 4.1. Visualizaciones generadas

#### Visualización 1: Distribución de notas por curso (Matplotlib)

![Diagrama de cajas de notas por curso](https://raw.githubusercontent.com/Luchoaqp00/notas-estudiantes/main/img/boxplot_notas_curso.png)

**Tipo:** diagrama de cajas (*boxplot*), estático.
**Qué muestra:** para cada curso, la caja abarca el 50 % central de las notas, la línea gruesa es la mediana y los "bigotes" llegan hasta los valores extremos. La línea roja punteada marca la nota mínima aprobatoria (11). Los cursos están ordenados de menor a mayor promedio.
**Lectura:** Matemática es el único curso cuya caja baja de 11 (su cuarto inferior de notas está entre 10 y 5), mientras que en Comunicación e Historia casi todas las notas están por encima del mínimo aprobatorio.

#### Visualización 2: Porcentaje de notas en riesgo por curso (Matplotlib)

![Barras con el porcentaje de notas en riesgo por curso](https://raw.githubusercontent.com/Luchoaqp00/notas-estudiantes/main/img/barras_riesgo_curso.png)

**Tipo:** barras horizontales con etiquetas de valor, estático.
**Qué muestra:** el porcentaje de notas menores a 11 en cada curso.
**Lectura:** Matemática concentra el mayor riesgo (26 %), unas cinco veces más que Historia (4.8 %) y Comunicación (5.6 %). Ciencia y Tecnología e Inglés quedan en un nivel intermedio (cerca del 16 %).

#### Visualización 3: Evolución del promedio por bimestre y sección (Bokeh)

![Líneas con el promedio por bimestre de cada sección](https://raw.githubusercontent.com/Luchoaqp00/notas-estudiantes/main/img/bokeh_evolucion_seccion.png)

**Tipo:** gráfico de líneas **interactivo** (la imagen es una captura; en el notebook se puede hacer zoom, ver el valor exacto de cada punto al pasar el mouse y ocultar secciones haciendo clic en la leyenda).
**Qué muestra:** el promedio general de cada sección en los cuatro bimestres. Cada línea tiene su etiqueta al final para identificarla sin depender solo del color, y el notebook incluye la misma información en una tabla.
**Lectura:** todas las secciones mejoran del primer al cuarto bimestre. La sección A tiene el mejor rendimiento durante todo el año (de 13.6 a 14.5), la D el más bajo (de 12.1 a 12.9), y las secciones B y C terminan prácticamente empatadas. La sección B es la que más mejora (+1.4 puntos).

#### Visualización 4: Exploración libre (PyGWalker)

**Tipo:** interfaz interactiva de arrastrar y soltar, similar a Tableau.
**Qué muestra:** el dataset final completo. Permite construir gráficos propios sin escribir código, eligiendo qué columna va en cada eje, en el color o en los filtros. En el notebook se proponen tres exploraciones:

- **Promedio por distrito:** `distrito` en X y `nota` en Y, cambiando la agregación de *sum* a *mean*.
- **Aprobados por sección:** `seccion` en X, conteo en Y y `estado` en Color.
- **Comparación por sexo:** `curso` en X, `nota` (promedio) en Y y `sexo` en Color.

Durante el desarrollo se detectó que PyGWalker clasificaba `nota` como **dimensión** (porque solo tiene valores enteros del 0 al 20) y, en lugar de promediar, sumaba las notas distintas de cada grupo: por eso el eje llegaba a 200. Se corrigió declarando el tipo de cada campo con `FieldSpec` (`nota` como medida; `id_estudiante`, `anio_ingreso` y `bimestre` como dimensiones). También se desactivó la consulta automática de actualizaciones de la librería, que mostraba un error de su servidor externo.

---

## 5. Conclusiones

**Sobre los resultados del análisis**

1. **Matemática es el curso con menor rendimiento:** tiene el promedio más bajo (12.2) y el mayor porcentaje de notas desaprobatorias (26 %). Es el curso que más necesitaría acciones de refuerzo.
2. **Historia y Comunicación tienen el mejor rendimiento**, con promedios de 14.1 y 13.8 y menos del 6 % de notas en riesgo.
3. **El rendimiento mejora a lo largo del año** en las cuatro secciones, del primer al cuarto bimestre.
4. **Hay diferencias claras entre secciones:** la A mantiene el mejor promedio (14.1) y la D el más bajo (12.5) durante todo el año.

**Sobre el proceso y las herramientas**

6. **La limpieza es indispensable antes de analizar.** Sin normalizar los cursos, Pandas habría contado 12 cursos en vez de 5, y las notas con texto o fuera de rango habrían distorsionado los promedios. El 2.2 % de los registros tuvo que descartarse.
7. **Pandas permite integrar fuentes de distinto tipo** (archivo plano y base de datos relacional) con muy poco código, gracias a `read_csv()`, `read_sql()` y `merge()`.
8. **Cada herramienta de visualización cumple un rol distinto:** Matplotlib para gráficos estáticos y precisos que se pueden incluir en un informe; Bokeh para que el lector interactúe y consulte valores exactos; y PyGWalker para explorar los datos rápidamente y descubrir cruces nuevos sin programar.
9. **Las herramientas automáticas necesitan supervisión:** PyGWalker interpretó mal la columna de notas y produjo un gráfico engañoso. Revisar críticamente cada resultado es parte del análisis.
10. **Leer los datos desde GitHub hace el proyecto reproducible:** cualquier persona puede abrir el notebook en Colab y ejecutar todo el análisis sin descargar ni configurar nada.

**Limitaciones**

Los datos son sintéticos. Las diferencias entre cursos, secciones y bimestres provienen de las reglas con las que se generaron, por lo que las conclusiones sirven para demostrar el método, no para describir un colegio real. En la generación, el distrito y el sexo no influyen en la nota, así que las pequeñas diferencias que aparezcan por esas variables en PyGWalker se deben al azar. El mismo flujo puede aplicarse a datos reales reemplazando `notas.csv` y `estudiantes.sql` con la misma estructura de columnas.

---

## 6. Bibliografía

Bokeh Development Team. (s. f.). *Bokeh documentation*. https://docs.bokeh.org/

Google. (s. f.). *Google Colaboratory*. https://colab.research.google.com/

Kanaries. (s. f.). *PyGWalker: Turn your pandas dataframe into a Tableau-style user interface for visual analysis* [Repositorio de GitHub]. https://github.com/Kanaries/pygwalker

Matplotlib Development Team. (s. f.). *Matplotlib: Visualization with Python*. https://matplotlib.org/

McKinney, W. (2022). *Python for data analysis: Data wrangling with pandas, NumPy, and Jupyter* (3.ª ed.). O'Reilly Media.


Python Software Foundation. (s. f.). *sqlite3: DB-API 2.0 interface for SQLite databases*. https://docs.python.org/3/library/sqlite3.html

SQLite. (s. f.). *About SQLite*. https://www.sqlite.org/about.html

The pandas development team. (s. f.). *pandas documentation*. https://pandas.pydata.org/docs/