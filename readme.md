<div align="center">

# 🏪 FrescoMart | Análisis de Expansión Estratégica

**Evaluación Predictiva de Ubicaciones Candidatas**

[![Status](https://img.shields.io/badge/Status-Completado-success)]()
[![Python](https://img.shields.io/badge/Python-3.10-blue)]()
[![Modelo](https://img.shields.io/badge/Modelo-Linear%20Regression-orange)]()

---

*Análisis realizado por M.I.E Brayan Cuevas Arteaga*  
*Febrero 2026*

</div>

---

## 📋 Resumen Ejecutivo

Se completó la evaluación de **50 ubicaciones candidatas** para la expansión de FrescoMart, identificando **19 ubicaciones de alta prioridad** (Categoría A) listas para implementación inmediata.

| Métrica | Valor |
|:--------|------:|
| Candidatas evaluadas | 50 |
| Recomendadas (Cat. A+B) | 44 (88%) |
| Alta confianza | 19 (38%) |
| Ventas promedio predichas | 68.6 tons/mes |

---

## 🎯 Objetivos del Proyecto

| # | Objetivo | Estado |
|:-:|:---------|:------:|
| 1 | Identificar características de tiendas exitosas (>50 tons/mes) | ✅ |
| 2 | Evaluar y rankear 50 ubicaciones candidatas | ✅ |
| 3 | Cuantificar incertidumbre para decisiones informadas | ✅ |

---

## 📊 Resultados del Modelo

### Modelo Seleccionado: Linear Regression

```
┌─────────────────────────────────────────────────────────┐
│  Métrica                │  Validación Cruzada  │  Test  │
├─────────────────────────┼──────────────────────┼────────┤
│  MAE (tons)             │       10.06          │  18.48 │
│  R²                     │        0.69          │   0.11 │
│  Accuracy (clasif.)     │       83.8%          │  85.0% │
│  Precision              │       89.1%          │  89.1% │
└─────────────────────────────────────────────────────────┘
```

**¿Por qué Linear Regression?**
- Mejor MAE en validación cruzada (10.06 tons)
- Parsimonia: Con n=240 muestras, un modelo simple reduce riesgo de overfitting
- Interpretabilidad directa de coeficientes
- Diferencia marginal vs modelos complejos (RF: +1.34 tons, XGBoost: +1.20 tons)

---

## 🏆 Distribución de Candidatas por Categoría

```
    CATEGORÍA A ████████████████████░░░░░░░░░░░░░░░░░░░░  19 (38%)
    CATEGORÍA B █████████████████████████░░░░░░░░░░░░░░░  25 (50%)
    CATEGORÍA C ████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   4 ( 8%)
NO RECOMENDADA  █░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   2 ( 4%)
```

| Categoría | Descripción | Acción Recomendada |
|:----------|:------------|:-------------------|
| **CATEGORÍA A** | Predicción exitosa + Confianza Alta/Media | Implementación inmediata |
| **CATEGORÍA B** | Predicción exitosa + Baja confianza o extrapolación | Evaluación estratégica adicional |
| **CATEGORÍA C** | Cercana al umbral (40-50 tons) | Análisis profundo requerido |
| **NO RECOMENDADA** | Por debajo del umbral con baja probabilidad | No proceder |

---

## 🔑 Variables de Mayor Impacto (SHAP)

| # | Variable | Impacto Promedio | Dirección | Interpretación |
|:-:|:---------|:----------------:|:---------:|:---------------|
| 1 | `poblacion_5km` | 17.1 tons | ↑ | Mayor población = Mayor demanda potencial |
| 2 | `en_plaza_comercial` | 4.1 tons | ↑ | Ubicación en plaza atrae más tráfico |
| 3 | `competidores_cercanos` | 3.4 tons | ↑ | Indica mercado validado |
| 4 | `tiene_estacionamiento` | 3.3 tons | ↑ | Accesibilidad facilita compras mayores |
| 5 | `ingreso_promedio` | 3.1 tons | ↑ | Mayor ingreso = Mayor ticket promedio |

---

## 📁 Archivos de Salida

```
outputs/
├── ranking_candidatas_completo.csv    # 50 registros - Ranking completo
├── ranking_categoria_a.csv            # 19 registros - Implementación inmediata
├── ranking_categoria_b.csv            # 25 registros - Evaluación estratégica
├── ranking_categoria_c.csv            #  4 registros - Análisis profundo
└── ranking_no_recomendada.csv         #  2 registros - No recomendadas
```

### Estructura de los archivos CSV

| Columna | Descripción |
|:--------|:------------|
| `Rank` | Posición en el ranking (1-50) |
| `ID` | Identificador único de la tienda |
| `Nombre` | Nombre de la ubicación candidata |
| `Estado` | Estado de la república |
| `Region` | Región geográfica |
| `Pred_Ventas` | Ventas predichas (tons/mes) |
| `IC_Lower` | Límite inferior del intervalo de confianza (90%) |
| `IC_Upper` | Límite superior del intervalo de confianza (90%) |
| `Prob_Exito` | Probabilidad de superar 50 tons/mes |
| `Confianza` | Nivel de confianza (Alta/Media/Baja/Riesgo alto) |
| `Categoria` | Categoría asignada (A/B/C/No recomendada) |
| `Extrapola` | Indica si hay extrapolación (True/False) |
| `Detalle_Extrapolacion` | Variables fuera del rango histórico |
| `Score` | Score compuesto de ranking |

---

## ⚖️ Supuestos y Decisiones Clave

### Decisiones de Negocio

| Decisión | Justificación |
|:---------|:--------------|
| Umbral de éxito: **50 tons/mes** | Definido por negocio. Validado estadísticamente (Cohen's d = 1.70) |
| Excluir tiendas < 6 meses | Estándar de industria para estabilización operativa |

### Decisiones de Datos

| Decisión | Justificación |
|:---------|:--------------|
| Corrección `dist_cedis_km` (÷1000) | Valores >200km indicaban error de unidades (metros vs km). Rango corregido: [5-75km] consistente con logística real |
| Imputación KNN (k=5) | Preserva estructura local de datos. Apropiado para <5% de nulos |

### Decisiones de Modelo

| Decisión | Justificación |
|:---------|:--------------|
| Feature `market_potential` = ingreso × población | Proxy de poder adquisitivo total. Reduce multicolinealidad |
| Regresión como objetivo principal | Permite ranking granular, no solo clasificación binaria |
| Detección de extrapolación (percentiles 10-90) | Alta aversión al riesgo en CAPEX. Preferible penalizar falsos positivos |

### Decisiones de Ranking

| Componente | Peso | Justificación |
|:-----------|:----:|:--------------|
| Predicción de ventas | 40% | Volumen proyectado |
| Distancia del umbral | 20% | Margen de seguridad |
| Confianza del intervalo | 20% | Precisión de la estimación |
| Probabilidad de éxito | 20% | Robustez bootstrap |

> **Nota**: Los pesos deben calibrarse mediante A/B testing tras las primeras aperturas.

---

## ⚠️ Limitaciones Identificadas

1. **Tamaño de muestra**: n=240 tiendas maduras para entrenamiento
2. **Extrapolación**: 60% de candidatas tienen al menos una variable fuera del rango histórico
3. **R² en test (0.11)**: Varianza no explicada significativa - se recomienda capturar variables adicionales
4. **Datos faltantes**: 14.4% de registros sin match con zonas INEGI

---

## 🚀 Recomendaciones

### Corto Plazo (0-3 meses)
- [ ] Proceder con las **19 ubicaciones Categoría A**
- [ ] Validar en campo las 5 candidatas top antes de firmar contratos

### Mediano Plazo (3-6 meses)
- [ ] Análisis detallado de **Categoría B** (25 ubicaciones) con datos adicionales
- [ ] Investigar variables no capturadas que expliquen varianza residual

### Largo Plazo (6-12 meses)
- [ ] Implementar sistema de monitoreo post-apertura
- [ ] Recalibrar modelo con datos de nuevas tiendas
- [ ] A/B testing para optimizar pesos del ranking

---

## 📂 Estructura del Proyecto

```
frescomart-expansion/
├── data/
│   ├── tiendas_frescomart.csv      # Datos de tiendas (existentes + candidatas)
│   └── zonas_inegi.csv             # Datos demográficos INEGI
├── outputs/
│   ├── ranking_candidatas_completo.csv
│   ├── ranking_categoria_a.csv
│   ├── ranking_categoria_b.csv
│   ├── ranking_categoria_c.csv
│   └── ranking_no_recomendada.csv
├── 01_expansion_predictive_model.ipynb   # Notebook principal
├── INSTRUCCIONES.md                       # Instrucciones del ejercicio
└── README.md                              # Este archivo
```

---

## 🛠️ Reproducibilidad

```bash
# Crear ambiente
conda create -n frescomart python=3.10
conda activate frescomart

# Instalar dependencias
pip install pandas numpy matplotlib seaborn scikit-learn xgboost shap tqdm scipy

# Ejecutar notebook
jupyter notebook 01_expansion_predictive_model.ipynb
```

---

<div align="center">

### Contacto

**M.I.E Brayan Cuevas Arteaga**  

---

*Documento generado como parte del análisis de expansión FrescoMart*  
*Febrero 2026*

</div>