# 🚲 Modelado Bayesiano de la Demanda de Bicicletas en Seúl (PyMC + NUTPIE)

Este proyecto extiende un [análisis previo](https://github.com/mirpuertas/seoul-bike-demand)  incorporando un **modelo bayesiano de regresión Binomial Negativa** para explicar la demanda horaria de bicicletas públicas en Seúl. Utiliza **armónicas temporales**, un **polinomio cúbico para la temperatura**, y muestreo eficiente mediante **NUTPIE (sampler en Rust)**.

Trabajo académico de **Estadística e Inferencia II (2.º Cuatrimestre 2025, UNSAM)**.

## Objetivo

Modelar y predecir la demanda horaria de bicicletas públicas incorporando:

- patrones cíclicos diarios (oscilaciones AM/PM)
- no linealidades de la temperatura
- efectos estacionales
- sobredispersión presente en datos de conteo
- inferencia completa mediante **MCMC Bayesiano**

## Contenido

```
bayesian-bike-sharing/
├── notebooks/                              
│   └── bicicletas-en-seul-bayesiano.ipynb                      # Notebook del trabajo                    
├── docs/                             
│   └── Presentación — Modelado bayesiano y aplicaciones.pdf    # Presentación expositiva completa del Trabajo Final
├── data/                              
│   └── SeoulBikeData.csv                                       # Dataset original (licenciado bajo CC BY 4.0)                     
├── plots/                                                      # Gráficos exportados del análisis    
```

## Dataset

El dataset utilizado es [Seoul Bike Sharing Demand](https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand), proporcionado por el UCI Machine Learning Repository.
> **Licencia:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)  

Variables principales:
- rented_bike_count (objetivo)
- hour (codificada con armónicas de 24h y 12h)
- temperature (polinomio cúbico)
- seasons, holiday, functioning_day

## Modelo Bayesiano

### Distribución
- **Binomial Negativa** (adecuada por la alta sobredispersión observada)

### Enlace
- **log**

### Features incluidas

**Armónicas temporales (para capturar el ciclo AM/PM):**

- sin(2π·hour/24), cos(2π·hour/24)  
- sin(2π·hour/12), cos(2π·hour/12)

**Temperatura (no lineal):**

- temperatura estandarizada  
- temperatura²  
- temperatura³  

**Efectos estacionales:**
- Modelo con **dummies**
- Modelo **jerárquico** (medias de estaciones agrupadas)

### Muestreo

Debido a problemas de memoria con el muestreador NUTS estándar, se utilizó:

- **NUTPIE (sampler en Rust)**  
  - más eficiente  
  - menor uso de memoria  
  - ideal para GLMs con transformaciones no lineales  

## Comparación de modelos

Los modelos bayesianos fueron evaluados mediante **LOO (Leave-One-Out cross-validation)** para comparar variantes del GLM Negativo Binomial.

Se ajustaron las siguientes versiones:
1. NB + 1 armónica + T
2. NB + 2 armónicas + T
3. NB + 2 armónicas + T³
4. NB + 2 armónicas + T³ + estaciones (dummies) 
5. NB + 2 armónicas + T³ + estaciones (jerárquico)

### Conclusiones clave del análisis

- **El modelo base NB con dos armónicas + temperatura cúbica (NB 2H + T³)** fue el mejor entre todos los GLM probados.
- Al incluir las estaciones del año:
  - Los modelos **con dummies** y **jerárquico** mostraron un desempeño **estadísticamente indistinguible** según LOO  
    (la diferencia en el ∆elpd_loo fue menor que su error estándar).
  - Debido a su **simplicidad e interpretabilidad**, se eligió la versión **con dummies**.
- El patrón estacional estimado (Primavera como categoría base) mostró:
  - **Otoño:** incremento relativo en la demanda.
  - **Verano:** incremento relativo en la demanda.
  - **Invierno:** disminución clara respecto a Primavera.
- El patrón horario exhibió:
  - Un **primer pico** alrededor de las **10–11 h**.
  - Un **segundo pico** vespertino.
  - Un **valle nocturno pronunciado**, coherente con la actividad real del sistema.
- Se confirmó la **sobredispersión** en los datos (α ≈ 2.6), justificando la elección de la Binomial Negativa.

## Créditos

Trabajo realizado en el marco de una entrega grupal junto a Federico Nicolás Llanes.
El modelado bayesiano, la implementación en PyMC, la codificación y los análisis incluidos en este repositorio fueron desarrollados por Miguel Ignacio Rodríguez Puertas.

## Autor
Miguel Ignacio Rodríguez Puertas · [@mirpuertas](https://github.com/mirpuertas)
