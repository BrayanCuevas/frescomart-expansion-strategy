# Evaluación Técnica: Senior Data Scientist
# Technical Assessment: Senior Data Scientist

---

## Contexto / Context

**ES:** Eres contratado como consultor para FrescoMart, una cadena de tiendas de carnes y abarrotes con presencia en México. El equipo de expansión quiere identificar las características de las tiendas exitosas (>50 toneladas/mes en ventas) y usar ese conocimiento para evaluar 50 ubicaciones candidatas para nuevas tiendas.

Un colega comenzó este análisis pero fue asignado a otro proyecto. Te han pedido revisar su trabajo, completar el análisis y entregar recomendaciones.

**EN:** You've been brought in as a consultant for FrescoMart, a meat and grocery store chain operating across Mexico. The expansion team wants to identify characteristics of successful stores (>50 tons/month in sales) and use that knowledge to evaluate 50 candidate locations for new stores.

A colleague started this analysis but was reassigned to another project. You've been asked to review their work, complete the analysis, and deliver recommendations.

---

## Entregables / Deliverables

1. **Notebook completado / Completed notebook**
   - Revisión del código existente / Review of existing code
   - Análisis exploratorio / Exploratory analysis
   - Modelo predictivo / Predictive model
   - Ranking de ubicaciones candidatas / Ranking of candidate locations

2. **Documentación / Documentation**
   - Supuestos y decisiones tomadas / Assumptions and decisions made
   - Limitaciones identificadas / Limitations identified
   - Recomendaciones claras / Clear recommendations

---

## Archivos Proporcionados / Files Provided

```
├── INSTRUCCIONES.md          <- Este archivo / This file
├── analisis_expansion.ipynb  <- Notebook con trabajo previo / Notebook with previous work
└── data/
    ├── tiendas_frescomart.csv   <- Datos de tiendas y candidatas / Store and candidate data
    └── zonas_inegi.csv          <- Datos demográficos INEGI / INEGI demographic data
```

### Diccionario de Datos / Data Dictionary

**tiendas_frescomart.csv**

| Campo | Descripción / Description |
|-------|---------------------------|
| id_tienda | Identificador único / Unique identifier |
| nombre_tienda | Nombre de la tienda / Store name |
| tipo | 'existente' o 'candidata' / 'existente' or 'candidata' |
| region | Región geográfica / Geographic region |
| estado | Estado / State |
| id_zona | ID de zona INEGI / INEGI zone ID |
| latitud, longitud | Coordenadas / Coordinates |
| fecha_apertura | Fecha de apertura (solo existentes) / Opening date (existing only) |
| venta_tons_mes | Ventas mensuales en toneladas (solo existentes) / Monthly sales in tons (existing only) |
| metros_cuadrados | Tamaño de la tienda / Store size |
| tiene_estacionamiento | 1=Sí, 0=No / 1=Yes, 0=No |
| en_plaza_comercial | 1=Sí, 0=No / 1=Yes, 0=No |
| competidores_cercanos | Número de competidores en radio de 2km / Competitors within 2km |
| dist_cedis_km | Distancia al centro de distribución / Distance to distribution center |
| poblacion_5km | Población en radio de 5km / Population within 5km |
| viviendas_5km | Viviendas en radio de 5km / Households within 5km |
| ingreso_promedio | Ingreso promedio mensual de la zona / Avg monthly income in zone |

**zonas_inegi.csv**

| Campo | Descripción / Description |
|-------|---------------------------|
| id_zona | Identificador de zona / Zone identifier |
| nombre_zona | Nombre de zona / Zone name |
| tipo_zona | urbana, semiurbana, rural |
| densidad_poblacional | Habitantes por km² / Inhabitants per km² |
| nivel_socioeconomico | Nivel socioeconómico (A/B, C+, C, C-, D+, D, E) / Socioeconomic level |

---

## Notas Importantes / Important Notes

- **ES:** El equipo de datos mencionó que hubo algunos problemas con la última extracción de datos. Parte de tu trabajo es evaluar la calidad de los datos.

- **EN:** The data team mentioned there were some issues with the last data extraction. Part of your job is to evaluate data quality.

- **ES:** Puedes usar cualquier librería de Python que consideres apropiada. El uso de herramientas de IA está permitido.

- **EN:** You may use any Python libraries you find appropriate. Use of AI tools is permitted.

- **ES:** No hay una única respuesta correcta. Nos interesa tu proceso de pensamiento y cómo justificas tus decisiones.

- **EN:** There is no single correct answer. We're interested in your thought process and how you justify your decisions.

---

## Tiempo Estimado / Estimated Time

2-3 horas / 2-3 hours

Por favor envía tu notebook completado dentro de 2 días hábiles.  
Please submit your completed notebook within 2 business days.

---

## Preguntas / Questions

Si tienes preguntas sobre el ejercicio, puedes enviarlas por correo. Sin embargo, parte de la evaluación es cómo manejas la ambigüedad y qué supuestos documentas.

If you have questions about the exercise, you may send them via email. However, part of the evaluation is how you handle ambiguity and what assumptions you document.

---

¡Buena suerte! / Good luck!
