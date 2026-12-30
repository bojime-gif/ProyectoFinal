# 🏠 Análisis de Airbnb y Contexto Demográfico (INE) en 7 Destinos de España

> **Exploración estadística en Python y dashboard interactivo en Power BI.**

## 📋 Descripción del Proyecto

Este proyecto realiza un análisis exploratorio, estadístico y visual de la oferta de alojamiento turístico de **Airbnb** combinada con indicadores demográficos y económicos del **Instituto Nacional de Estadística (INE)** en **7 destinos españoles**: Madrid, Barcelona, Valencia, Sevilla, Málaga, Mallorca y Menorca.

El objetivo principal es responder a tres preguntas clave:

1. **Situación de licencias:** ¿Qué destinos y tipologías de alojamiento concentran mayores tasas de anuncios «Sin licencia»?

2. **Presión turística y accesibilidad:** ¿Cómo se relaciona la densidad de anuncios por habitante con el tamaño poblacional, la estructura de edad y la renta neta mensual del INE?

3. **Factores de precio:** ¿Qué variables explican el precio por noche y cómo influye la distancia al centro en cada ciudad?

El flujo de trabajo combina **Python** (limpieza, cálculo de correlaciones de Spearman, contrastes de significancia y generación de visualizaciones) con un **dashboard interactivo en Power BI**.

## 📂 Estructura del Proyecto

```
ProyectoFinal/
│
├── data/
│   └── raw/
│       ├── Barcelona_Airbnb.csv
│       ├── Madrid_Airbnb.csv
│       ├── Malaga_Airbnb.csv
│       ├── Mallorca_Airbnb.csv
│       ├── Menorca_Airbnb.csv
│       ├── Sevilla_Airbnb.csv
│       ├── Valencia_Airbnb.csv
│       ├── Indicadores_de_renta_media_y_mediana.xlsx
│       └── Indicadores_demograficos.xlsx
│
├── notebooks/
│   └── Proyectofinal.ipynb
│
├── results/
│   ├── anuncios_de_airbnb_por_cada_mil_habitantes.png
│   ├── correlacion_global_con_el_precio.png
│   ├── impacto_de_la_distancia_al_centro_en_el_precio_por_ciudad.png
│   ├── noches_de_entire_home_equivalentes_a_1_mes_de_renta_del_INE.png
│   ├── porcentaje_de_anuncios_sin_licencia_por_destino.png
│   ├── presion_turistica_frente_a_estructura_demografica_del_ine.png
│   ├── presion_turistica_vs_poblacion_residente.png
│   ├── sin_licencia_por_ciudad_y_tipo_de_alojamiento.png
│   └── tasa_sin_licencia_habitacion_privada_frente_a_vivienda_completa.png
│
├── dashboard/
│   └── Proyectofinal.pbix
│
├── reports/
│   └── Informe_final_del_proyecto.pdf
│
└── README.md

```

## ⚙️ Instalación y Requisitos

### 1. Entorno de Python

Este proyecto utiliza **Python** y las siguientes bibliotecas:

* `pandas`

* `numpy`

* `matplotlib`

* `seaborn`

* `scipy`

### 2. Visualización en Power BI

* **Power BI Desktop** (última versión recomendada) para abrir, explorar o modificar el archivo `.pbix`.

## 📊 Resultados y Conclusiones

### 1. Anuncios «Sin licencia» por destino y tipología

La tasa global de anuncios *«Sin licencia»* es del **29,54 %** (`24.304` de `82.287`), pero muestra una fuerte brecha entre destinos urbanos peninsulares e insulares:

| Destino | Anuncios sin licencia | Total anuncios | % «Sin licencia» | % Private room sin lic. | % Entire home/apt sin lic. | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **Madrid** | 10.838 | 23.031 | **47,06 %** | 58,1 % | 42,5 % | 
| **Barcelona** | 5.406 | 15.174 | **35,63 %** | 47,2 % | 31,3 % | 
| **Valencia** | 2.763 | 7.875 | **35,09 %** | 52,1 % | 30,5 % | 
| **Sevilla** | 1.973 | 8.301 | **23,77 %** | 16,5 % | 25,0 % | 
| **Málaga** | 2.145 | 9.430 | **22,75 %** | 20,1 % | 23,1 % | 
| **Mallorca** | 1.004 | 14.857 | **6,76 %** | 17,7 % | 6,0 % | 
| **Menorca** | 175 | 3.619 | **4,84 %** | 2,5 % | 4,9 % | 

> **Nota clave:** Aunque en Madrid, Valencia, Barcelona y Mallorca la tasa porcentual es mayor en `Private room`, en **volumen absoluto** `Entire home/apt` sigue concentrando más anuncios sin licencia en todos los destinos.

### 2. Presión turística y contexto demográfico (INE)

* **Anuncios por cada 1.000 habitantes:** **Menorca** (`29,9`) y **Mallorca** (`11,6`) encabezan la intensidad relativa frente a **Málaga** (`4,8`), **Sevilla** (`3,9`), **Madrid** (`2,7`), **Valencia** (`2,6`) y **Barcelona** (`2,2`).

* La relación entre presión turística y tamaño poblacional es inversa y significativa (**Spearman** $\rho = -0,893$**,** $p = 0,0068$).

* Respecto a la edad de la población, la correlación con la presión turística es moderada-negativa para la **edad media** ($\rho = -0,50$), nula para **menores de 18 años** ($\rho = 0,09$) y fuerte-negativa para **mayores de 65 años** ($\rho = -0,74$).

### 3. Accesibilidad económica (noches equivalentes a 1 mes de renta INE)

* **Mallorca** presenta la menor brecha: **7,1 noches** de vivienda completa igualan 1 mes de renta neta del INE.

* En el extremo opuesto se sitúan **Madrid** (`18,4 noches`) y **Valencia** (`17,1 noches`), seguidas de Sevilla (`14,1`), Málaga (`14,0`), Barcelona (`13,0`) y Menorca (`12,1`).

### 4. Factores explicativos del precio y paradoja de Simpson

* **Nivel global (**$p < 0,001$**):** Los principales factores correlacionados con el precio son el precio medio del barrio (`precio_medio_neighbourhood`, $\rho = +0,440$), el número de anuncios del barrio ($\rho = +0,147$) y, de forma inversa, las noches mínimas (`minimum_nights`, $\rho = -0,256$).

* **Distancia al centro por ciudad:** Aunque globalmente parece positiva ($\rho = +0,120$), al desagregar por destino se vuelve **negativa y significativa (**$p < 0,05$**) en 6 de las 7 ciudades** (Madrid $\rho = -0,308$, Menorca $\rho = -0,222$, Sevilla $\rho = -0,185$, Málaga $\rho = -0,149$, Barcelona $\rho = -0,146$, Valencia $\rho = -0,111$). La única excepción es **Mallorca** ($\rho = -0,004$, $p = 0,647$), reflejo de un mercado policéntrico y costero.

### 5. Dashboard en Power BI (3 pestañas)

* **Visión general:** KPIs globales (`82.287` anuncios), oferta por `room_type` y situación de licencias.

* **Detalle territorial:** Mapa de coordenadas (`latitude`/`longitude`) con filtros en cascada por ciudad y barrio.

* **Análisis demográfico:** Métricas del INE (promedios), dispersión y comparativas generacionales.

## 📚 Fuentes de Datos

* Datos de alojamiento obtenidos de [Inside Airbnb](http://insideairbnb.com/).

* Indicadores demográficos y de renta obtenidos del [Instituto Nacional de Estadística (INE)](https://www.ine.es/).
