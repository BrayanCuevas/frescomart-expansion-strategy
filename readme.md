<div align="center">

#  FrescoMart: Análisis de Expansión Estratégica | Strategic Expansion Analysis


**Evaluación Predictiva de Ubicaciones Candidatas**  
**Predictive Evaluation of Candidate Locations**

[![Status](https://img.shields.io/badge/Status-Completado%20|%20Completed-success)]()
[![Python](https://img.shields.io/badge/Python-3.10-blue)]()
[![Modelo](https://img.shields.io/badge/Model-Linear%20Regression-orange)]()

---

*Análisis realizado por / Analysis by: M.I.E Brayan Cuevas Arteaga*  
*Febrero 2026 / February 2026*

</div>

---

## 📌 Antecedentes | Background

### ES
Este análisis retoma el trabajo iniciado por **Daniel M. (Diciembre 2025)**, quien fue reasignado a otro proyecto. Durante la revisión del notebook original (`analisis_expansion.ipynb`), se identificaron y corrigieron los siguientes problemas críticos:

| Problema Encontrado | Solución Implementada |
|:--------------------|:----------------------|
| `ingreso_per_capita` mal calculado (ingreso × viviendas) | Eliminado, creado `market_potential` como proxy correcto |
| `score_ubicacion` con coeficientes arbitrarios | Eliminado, el modelo aprende los pesos óptimos |
| `densidad_competencia` con riesgo de división por cero | Agregado +1 en denominador |
| `dist_cedis_km` con valores >75,000 (error de unidades) | Corregido: valores en metros convertidos a km (÷1000) |
| Join con INEGI sin validar pérdida de registros | Validación explícita del merge implementada |
| Advertencia del equipo de datos ignorada | Auditoría completa de calidad ejecutada |

### EN
This analysis continues the work started by **Daniel M. (December 2025)**, who was reassigned to another project. During the review of the original notebook (`analisis_expansion.ipynb`), the following critical issues were identified and corrected:

| Issue Found | Solution Implemented |
|:------------|:---------------------|
| `ingreso_per_capita` miscalculated (income × households) | Removed, created `market_potential` as correct proxy |
| `score_ubicacion` with arbitrary coefficients | Removed, model learns optimal weights |
| `densidad_competencia` with division by zero risk | Added +1 to denominator |
| `dist_cedis_km` with values >75,000 (unit error) | Fixed: values in meters converted to km (÷1000) |
| INEGI join without validating record loss | Explicit merge validation implemented |
| Data team warning ignored | Complete quality audit executed |

---

## 📋 Resumen Ejecutivo | Executive Summary

### ES
Se completó la evaluación de **50 ubicaciones candidatas** para la expansión de FrescoMart, identificando **19 ubicaciones de alta prioridad** (Categoría A) listas para implementación inmediata.

### EN
Evaluation of **50 candidate locations** for FrescoMart expansion was completed, identifying **19 high-priority locations** (Category A) ready for immediate implementation.

| Métrica / Metric | Valor / Value |
|:-----------------|:-------------:|
| Candidatas evaluadas / Candidates evaluated | 50 |
| Recomendadas Cat. A+B / Recommended Cat. A+B | 44 (88%) |
| Alta confianza / High confidence | 19 (38%) |
| Ventas promedio predichas / Avg predicted sales | 68.6 tons/mes |

---

## 📄 Reportes Ejecutivos | Executive Reports

**ES:** Los reportes ejecutivos en PDF contienen visualizaciones, interpretaciones de negocio y recomendaciones estratégicas. Ideales para presentar a stakeholders no técnicos.

**EN:** Executive PDF reports contain visualizations, business interpretations, and strategic recommendations. Ideal for presenting to non-technical stakeholders.

| Archivo / File | Descripción / Description |
|:---------------|:--------------------------|
| [`FrescoMart_Reporte_Ejecutivo.pdf`](./FrescoMart_Reporte_Ejecutivo.pdf) | Reporte completo en español con gráficas y recomendaciones |
| [`FrescoMart_Executive_Report_EN.pdf`](./FrescoMart_Executive_Report_EN.pdf) | Full report in English with charts and recommendations |

---

## 🎯 Objetivos del Proyecto | Project Objectives

| # | Objetivo / Objective | Estado / Status |
|:-:|:---------------------|:---------------:|
| 1 | Identificar características de tiendas exitosas (>50 tons/mes) | ✅ |
|   | *Identify characteristics of successful stores (>50 tons/month)* | |
| 2 | Evaluar y rankear 50 ubicaciones candidatas | ✅ |
|   | *Evaluate and rank 50 candidate locations* | |
| 3 | Cuantificar incertidumbre para decisiones informadas | ✅ |
|   | *Quantify uncertainty for informed decisions* | |

---

## 📊 Resultados del Modelo | Model Results

### Modelo Seleccionado / Selected Model: Linear Regression

| Métrica / Metric | Validación Cruzada / CV | Test |
|:-----------------|:-----------------------:|:----:|
| MAE (tons) | 10.06 | 18.48 |
| R² | 0.69 | 0.11 |
| Accuracy (clasif.) | 83.8% | 85.0% |
| Precision | 89.1% | 89.1% |

> ⚠️ **Nota Técnica sobre R² | Technical Note on R²**
> 
> **ES:** El R² de 0.11 en test es bajo debido a la ausencia de variables micro-locales (tráfico peatonal, visibilidad, acceso vehicular) que no estaban disponibles en el dataset. Sin embargo, **la Precisión del 89.1% valida que el modelo clasifica correctamente las tiendas exitosas**, que es el objetivo principal para el ranking de expansión. El modelo es conservador: prefiere no recomendar una buena ubicación a recomendar una mala.
>
> **EN:** The test R² of 0.11 is low due to the absence of micro-local variables (foot traffic, visibility, vehicle access) not available in the dataset. However, **the 89.1% Precision validates that the model correctly classifies successful stores**, which is the main objective for the expansion ranking. The model is conservative: it prefers not recommending a good location over recommending a bad one.

### ¿Por qué Linear Regression? | Why Linear Regression?

| ES | EN |
|:---|:---|
| Mejor MAE en validación cruzada (10.06 tons) | Best MAE in cross-validation (10.06 tons) |
| Parsimonia: Con n=240, modelo simple reduce overfitting | Parsimony: With n=240, simple model reduces overfitting |
| Interpretabilidad directa de coeficientes | Direct coefficient interpretability |
| Diferencia marginal vs RF (+1.34 tons) y XGBoost (+1.20 tons) | Marginal difference vs RF (+1.34 tons) and XGBoost (+1.20 tons) |

---

## 🏆 Distribución de Candidatas | Candidate Distribution

```
    CATEGORÍA A ████████████████████░░░░░░░░░░░░░░░░░░░░  19 (38%)
    CATEGORÍA B █████████████████████████░░░░░░░░░░░░░░░  25 (50%)
    CATEGORÍA C ████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   4 ( 8%)
NO RECOMENDADA  █░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   2 ( 4%)
```

### Lógica de Categorización | Categorization Logic

```mermaid
flowchart TD
    A[Candidata Evaluada<br/>Candidate Evaluated] --> B{Predicción ≥ 50 tons?<br/>Prediction ≥ 50 tons?}
    
    B -->|Sí / Yes| C{Confianza Alta/Media?<br/>High/Medium Confidence?}
    B -->|No| D{Predicción ≥ 40 tons?<br/>Prediction ≥ 40 tons?}
    
    C -->|Sí / Yes| E[🟢 CATEGORÍA A<br/>Implementación Inmediata<br/>Immediate Implementation]
    C -->|No| F[🟡 CATEGORÍA B<br/>Evaluación Estratégica<br/>Strategic Evaluation]
    
    D -->|Sí / Yes| G[🟠 CATEGORÍA C<br/>Análisis Profundo<br/>Deep Analysis]
    D -->|No| H[🔴 NO RECOMENDADA<br/>Not Recommended]
    
    style E fill:#2ecc71,color:#fff
    style F fill:#f39c12,color:#fff
    style G fill:#3498db,color:#fff
    style H fill:#e74c3c,color:#fff
```

| Categoría / Category | Descripción / Description | Acción / Action |
|:---------------------|:--------------------------|:----------------|
| **CATEGORÍA A** | Predicción exitosa + Confianza Alta/Media | Implementación inmediata / Immediate implementation |
| **CATEGORÍA B** | Predicción exitosa + Baja confianza o extrapolación | Evaluación estratégica / Strategic evaluation |
| **CATEGORÍA C** | Cercana al umbral (40-50 tons) | Análisis profundo / Deep analysis |
| **NO RECOMENDADA** | Por debajo del umbral con baja probabilidad | No proceder / Do not proceed |

---

## 🔑 Key Drivers | Variables Clave

**ES:** Variables que más influyen en el éxito de una tienda (basado en coeficientes y SHAP).  
**EN:** Variables with the highest impact on store success (based on coefficients and SHAP).

| # | Variable | Impacto / Impact | Interpretación / Interpretation |
|:-:|:---------|:----------------:|:-------------------------------|
| 1 | **Población 5km** / Population 5km | ⬆️ +17.1 tons | Mayor población = Mayor demanda / Higher population = Higher demand |
| 2 | **En Plaza Comercial** / In Shopping Mall | ⬆️ +4.1 tons | Ubicación en plaza atrae tráfico / Mall location attracts traffic |
| 3 | **Competidores Cercanos** / Nearby Competitors | ⬆️ +3.4 tons | Indica mercado validado / Indicates validated market |
| 4 | **Estacionamiento** / Parking | ⬆️ +3.3 tons | Accesibilidad facilita compras mayores / Accessibility enables larger purchases |
| 5 | **Ingreso Promedio** / Avg Income | ⬆️ +3.1 tons | Mayor ingreso = Mayor ticket / Higher income = Higher ticket |

---

## 📁 Archivos de Salida | Output Files

```
outputs/
├── ranking_candidatas_completo.csv    # 50 registros - Ranking completo / Full ranking
├── ranking_categoria_a.csv            # 19 registros - Implementación inmediata / Immediate
├── ranking_categoria_b.csv            # 25 registros - Evaluación estratégica / Strategic
├── ranking_categoria_c.csv            #  4 registros - Análisis profundo / Deep analysis
└── ranking_no_recomendada.csv         #  2 registros - No recomendadas / Not recommended
```

### Diccionario de Datos | Data Dictionary

| Columna / Column | Descripción / Description |
|:-----------------|:--------------------------|
| `Rank` | Posición en el ranking (1-50) / Ranking position (1-50) |
| `ID` | Identificador único / Unique identifier |
| `Nombre` | Nombre de la ubicación / Location name |
| `Estado` | Estado de la república / State |
| `Region` | Región geográfica / Geographic region |
| `Pred_Ventas` | Ventas predichas (tons/mes) / Predicted sales (tons/month) |
| `IC_Lower` | Límite inferior IC 90% / Lower bound 90% CI |
| `IC_Upper` | Límite superior IC 90% / Upper bound 90% CI |
| `Prob_Exito` | Probabilidad de superar 50 tons / Probability of exceeding 50 tons |
| `Confianza` | Nivel de confianza / Confidence level |
| `Categoria` | Categoría asignada / Assigned category |
| `Extrapola` | Indica extrapolación / Indicates extrapolation |
| `Detalle_Extrapolacion` | Variables fuera de rango / Variables out of range |
| `Score` | Score compuesto / Composite score |

---

## ⚖️ Supuestos y Decisiones | Assumptions and Decisions

### Decisiones de Negocio | Business Decisions

| Decisión / Decision | Justificación / Justification |
|:--------------------|:------------------------------|
| Umbral de éxito: **50 tons/mes** | Definido por negocio. Validado: Cohen's d = 1.70 |
| Success threshold: **50 tons/month** | *Business-defined. Validated: Cohen's d = 1.70* |
| Excluir tiendas < 6 meses | Estándar de industria para estabilización |
| Exclude stores < 6 months | *Industry standard for stabilization* |

### Decisiones de Datos | Data Decisions

| Decisión / Decision | Justificación / Justification |
|:--------------------|:------------------------------|
| Corrección `dist_cedis_km` (÷1000) | Valores >200km = error de unidades. Rango corregido: [5-75km] |
| *Distance correction (÷1000)* | *Values >200km = unit error. Corrected range: [5-75km]* |
| Imputación KNN (k=5) | Preserva estructura local. Apropiado para <5% nulos |
| *KNN Imputation (k=5)* | *Preserves local structure. Appropriate for <5% nulls* |

### Decisiones de Modelo | Model Decisions

| Decisión / Decision | Justificación / Justification |
|:--------------------|:------------------------------|
| Feature `market_potential` = ingreso × población | Proxy de poder adquisitivo total |
| *Feature `market_potential` = income × population* | *Proxy for total purchasing power* |
| Regresión como objetivo principal | Permite ranking granular vs binario |
| *Regression as main objective* | *Enables granular ranking vs binary* |
| Extrapolación (percentiles 10-90) | Alta aversión al riesgo en CAPEX |
| *Extrapolation detection (10-90 percentiles)* | *High risk aversion for CAPEX* |

### Pesos del Ranking | Ranking Weights

| Componente / Component | Peso / Weight |
|:-----------------------|:-------------:|
| Predicción de ventas / Sales prediction | 40% |
| Distancia del umbral / Distance from threshold | 20% |
| Confianza del intervalo / Interval confidence | 20% |
| Probabilidad de éxito / Success probability | 20% |

> **Nota / Note:** Los pesos deben calibrarse mediante A/B testing post-apertura.  
> *Weights should be calibrated via A/B testing post-opening.*

---

## ⚠️ Limitaciones | Limitations

| # | ES | EN |
|:-:|:---|:---|
| 1 | Tamaño de muestra: n=240 tiendas maduras | Sample size: n=240 mature stores |
| 2 | 60% de candidatas con extrapolación en ≥1 variable | 60% of candidates extrapolating on ≥1 variable |
| 3 | R² bajo por falta de variables micro-locales | Low R² due to missing micro-local variables |
| 4 | 14.4% de registros sin match INEGI | 14.4% of records without INEGI match |

---

## 🚀 Recomendaciones | Recommendations

### Corto Plazo  | Short Term

- [ ] Proceder con las **19 ubicaciones Categoría A** / Proceed with **19 Category A locations**
- [ ] Validar en campo las 5 candidatas top / Field validate top 5 candidates

### Mediano Plazo  | Medium Term

- [ ] Análisis detallado de **Categoría B** (25 ubicaciones) / Detailed analysis of **Category B** (25 locations)
- [ ] Investigar variables micro-locales adicionales / Investigate additional micro-local variables

### Largo Plazo  | Long Term

- [ ] Sistema de monitoreo post-apertura / Post-opening monitoring system
- [ ] Recalibrar modelo con datos de nuevas tiendas / Recalibrate model with new store data
- [ ] A/B testing para optimizar pesos del ranking / A/B testing to optimize ranking weights

---

## 📂 Estructura del Proyecto | Project Structure

```
frescomart-expansion/
├── data/
│   ├── tiendas_frescomart.csv          # Datos tiendas / Store data
│   └── zonas_inegi.csv                 # Datos INEGI / INEGI data
├── outputs/
│   ├── ranking_candidatas_completo.csv
│   ├── ranking_categoria_a.csv
│   ├── ranking_categoria_b.csv
│   ├── ranking_categoria_c.csv
│   └── ranking_no_recomendada.csv
├── 01_expansion_predictive_model.ipynb # Notebook principal / Main notebook
├── analisis_expansion.ipynb            # Cuaderno de Daniel M. (Diciembre 2025) / Daniel M.'s Notebook (December 2025)
├── FrescoMart_Reporte_Ejecutivo.pdf    # Reporte ejecutivo en español
├── FrescoMart_Executive_Report_EN.pdf  # Executive report in English
├── requirements.txt                     # Dependencias / Dependencies
├── INSTRUCCIONES.md                     # Instrucciones / Instructions
└── README.md                            # Este archivo / This file
```

---

## 🛠️ Reproducibilidad | Reproducibility

```bash
# Crear ambiente / Create environment
conda create -n frescomart python=3.10
conda activate frescomart

# Instalar dependencias / Install dependencies
pip install -r requirements.txt

# Ejecutar notebook / Run notebook
jupyter notebook 01_expansion_predictive_model.ipynb
```

---

<div align="center">

### Contacto | Contact

**M.I.E Brayan Cuevas Arteaga: ing.brayan.cuevas@gmail.com**  

---


*February 2026*

</div>