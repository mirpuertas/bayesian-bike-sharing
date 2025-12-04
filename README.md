# 🚲 Modelado bayesiano de la demanda de bicicletas en Seúl (PyMC + NUTPIE)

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
│   └── Presentación — Modelado bayesiano y aplicaciones.pdf    # Presentación expositiva completa del Trabajo Final (Ref. parte 2.A)
├── data/                              
│   └── SeoulBikeData.csv                                       # Dataset original (licenciado bajo CC BY 4.0)                        
```

## Dataset

El dataset utilizado es [Seoul Bike Sharing Demand](https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand), proporcionado por el UCI Machine Learning Repository.
> **Licencia:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)  

Variables principales:
- `rented_bike_count` (objetivo)
- `hour` (codificada con armónicas de 24h y 12h)
- `temperature` (polinomio cúbico)
- `seasons`, `holiday`, `functioning_day`

## Modelo Bayesiano

### Distribución
- **Binomial Negativa** (adecuada por la alta sobredispersión observada)

### Enlace
- **log**

### Features incluidas

- **Armónicas temporales (para capturar el ciclo AM/PM):**

  - sin(2π·hour/24), cos(2π·hour/24)  
  - sin(2π·hour/12), cos(2π·hour/12)

- **Temperatura (no lineal):**

  - temperatura estandarizada  
  - temperatura²  
  - temperatura³  

- **Efectos estacionales:**
  - Modelo con **dummies**
  - Modelo **jerárquico** (medias de estaciones agrupadas)

### Muestreo

Debido a problemas de memoria con el muestreador NUTS estándar, se utilizó:

- **NUTPIE (sampler en Rust)**  
  - más eficiente  
  - menor uso de memoria  
  - ideal para GLMs con transformaciones no lineales  

## Comparación de modelos

Se evaluaron múltiples variantes del GLM NB mediante **LOO**:

1. NB + 1 armónica + temperatura lineal
2. NB + 2 armónicas + temperatura lineal
3. NB + 2 armónicas + temperatura cúbica (T³)
4. NB + 2 armónicas + T³ + estaciones (dummies) 
5. NB + 2 armónicas + T³ + estaciones (jerárquico)

### Conclusiones principales

- **El mejor modelo fue NB 2H + T³** entre todas las variantes probadas.
- Al incluir estaciones:
  - Los modelos **con dummies** y **jerárquico** fueron **indistinguibles por LOO**  
    (∆elpd_loo < error estándar).
  - Se seleccionó el modelo **con dummies** por simplicidad e interpretabilidad.

### Resultados destacados
- **Sobredispersión confirmada:** α ≈ 2.6  
- **Patrón estacional (Primavera como base):**
  - **Otoño:** mayor demanda  
  - **Verano:** mayor demanda  
  - **Invierno:** menor demanda  
- **Patrón horario:**
  - Pico fuerte alrededor de **10–11 h**  
  - Segundo pico hacia la tarde  
  - Valle nocturno pronunciado

## Créditos

Trabajo realizado en el marco de una entrega grupal junto a Federico Nicolás Llanes.
El modelado bayesiano, la implementación en PyMC, la codificación y los análisis incluidos en este repositorio fueron desarrollados por Miguel Ignacio Rodríguez Puertas.

## Autor
Miguel Ignacio Rodríguez Puertas · [@mirpuertas](https://github.com/mirpuertas)
