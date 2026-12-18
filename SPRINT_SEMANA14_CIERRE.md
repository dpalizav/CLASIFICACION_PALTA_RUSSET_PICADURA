# Semana 14 — Últimas mejoras de ResNet50 y avance de tesis profesionalizante

**Proyecto:** Diferenciación de RUSSET y lesiones visualmente compatibles con PICADURA en palta Hass
**Curso:** Proyecto de Investigación II · UNI · Maestría en Inteligencia Artificial
**Entrega:** 18 de diciembre de 2026, 19:10 h (Lima)
**Alcance de la consigna:** últimas mejoras al modelo de IA; avance de plantilla de tesis (opcional).
**Estado:** resultados experimentales de desarrollo ejecutados; documentación de cierre preparada. No corresponde afirmar despliegue ni prueba externa.

## 1. Qué cambia respecto al Sprint anterior

Se incorporaron y consolidaron dos experimentos controlados posteriores a la referencia de dropout 0.35:

- **Sensibilidad a dropout:** tasas 0.20, 0.25, 0.30, 0.35 y 0.40, tres semillas (123, 2026 y 31415) por tasa. Los resultados 0.35 provienen del Sprint 15 y se mantienen como referencia histórica, no como nuevas corridas.
- **Aumento de desenfoque:** comparación pareada de tres controles dropout 0.25 contra tres variantes con desenfoque leve aleatorio durante TRAIN, evaluadas sobre originales, σ=1 y σ=2.

El protocolo de ambas comparaciones conserva ResNet50 `conv5_block3`, resolución 384 × 768, batch 2, balanceo D1 y las mismas 127 imágenes de VALIDATION histórica. El aumento gaussiano se aplica al 35 % de TRAIN, con σ en {0.5, 0.75, 1.0}; la selección del checkpoint permanece basada en `val_loss` sin perturbaciones.

## 2. Datos de desarrollo

| Partición del manifiesto revisado | PICADURA | RUSSET | Total |
|---|---:|---:|---:|
| TRAIN revisado | 474 | 55 | 529 |
| VALIDATION histórica | 106 | 21 | 127 |
| Exploratorio (ya consultado) | 21 | 22 | 43 |
| Total | 601 | 98 | 699 |

El balanceo D1 incluye 55 copias fotométricas adicionales de RUSSET generadas en memoria exclusivamente para TRAIN. No representan frutos adicionales. El TEST histórico de 126 imágenes ya fue examinado y no es una prueba final inédita.

## 3. Resultados de sensibilidad a dropout

| Dropout | BER promedio | DE BER | F1 macro promedio | Recall PICADURA | Recall RUSSET |
|---:|---:|---:|---:|---:|---:|
| 0.20 | 18.09 % | 3.34 pp | 0.8593 | 98.74 % | 65.08 % |
| 0.25 | **14.75 %** | **0.83 pp** | **0.8739** | 97.48 % | 73.02 % |
| 0.30 | 15.86 % | 2.15 pp | 0.8594 | 96.86 % | 71.43 % |
| 0.35 | 16.18 % | 2.19 pp | 0.8661 | 97.80 % | 69.84 % |
| 0.40 | 18.40 % | 4.06 pp | 0.8502 | 98.11 % | 65.08 % |

Dropout 0.25 logró 1.43 puntos porcentuales menos BER promedio que 0.35. Es una selección **provisional de desarrollo**; tres semillas en el mismo conjunto no garantizan generalización.

![BER medio por dropout](8.%20informe/figuras/semana14/ber_cinco_dropout.png)

## 4. Resultados de aumento de desenfoque

Comparación de los controles dropout 0.25 y la variante con aumento, en las mismas imágenes y semillas:

| Condición | BER control | BER con aumento | Variación del BER |
|---|---:|---:|---:|
| Original | 14.75 % | 15.06 % | **+0.31 pp** (peor) |
| Desenfoque σ=1 | 25.37 % | 18.54 % | **−6.84 pp** (mejor) |
| Desenfoque σ=2 | 26.69 % | 21.13 % | **−5.56 pp** (mejor) |

Las tres semillas mejoraron el BER bajo ambas perturbaciones; el comportamiento con imágenes originales no mejoró de forma uniforme.

![BER ante desenfoque](8.%20informe/figuras/semana14/ber_robustez_control_vs_aumento.png)

### 4.1. Sensibilidad por clase

| Condición | PICADURA control | PICADURA aumentado | RUSSET control | RUSSET aumentado |
|---|---:|---:|---:|---:|
| σ=1 | 95.28 % | 93.08 % | 53.97 % | 69.84 % |
| σ=2 | 72.01 % | 70.44 % | 74.60 % | 87.30 % |

El aumento favoreció el recall de RUSSET, pero redujo en promedio el recall de PICADURA. Por eso, **menor BER no equivale automáticamente a cumplimiento de límites operativos de omisión**.

![Recall por clase ante desenfoque](8.%20informe/figuras/semana14/recall_por_clase_desenfoque.png)

## 5. Evidencia y reproducibilidad

| Evidencia | Ruta local en el proyecto | Estado |
|---|---|---|
| Entrenamiento y comparación de dropout | `6. entrenamiento/15_Experimentos_Dropout_ResNet50.ipynb` | Ejecutado |
| Prueba inicial de robustez | `6. entrenamiento/17_Prueba_Robustez_ResNet50.ipynb` | Ejecutado |
| Entrenamiento con aumento de desenfoque | `6. entrenamiento/18_Mejora_Robustez_DataAugmentation.ipynb` | Ejecutado |
| Resumen de doce corridas de dropout (0.20, 0.25, 0.30 y 0.40) | `7. resultados/sprint_final_dropout/00_resumen_dropout.csv` | Archivo local fuente |
| Referencias de dropout 0.35 | `7. resultados/sprint15_entrenamiento/05_metricas_s15_recalculadas.csv` | Archivo local fuente |
| Comparación control vs. aumento | `7. resultados/sprint_final_blur/00_metricas_comparacion.csv` | Archivo local fuente |
| Diferencias pareadas de BER | `7. resultados/sprint_final_blur/01_diferencias_pareadas.csv` | Archivo local fuente |
| Tablas consolidadas publicables | `8. informe/tablas/semana14/` | Tres CSV ligeros anexos |
| Figuras de la entrega | `8. informe/figuras/semana14/` | Tres PNG anexos |
| Presentación | `8. informe/Presentacion_Semana14_Ultimo_Sprint.pptx` | Generada para la entrega |
| Avance profesionalizante opcional | `2. informe/Avance_Tesis_Profesionalizante_Semana14.docx` | Documento de trabajo |

No se duplican pesos `.h5`, TIFF o registros sensibles. Los CSV consolidados publicados proceden exclusivamente de los archivos fuente y conservan valores numéricos sin redondeo.

## 6. Relación con la plantilla profesionalizante

La plantilla de la UNI organiza la tesis en cuatro capítulos: I Planteamiento del problema; II Marco teórico; III Propuesta y desarrollo de la solución; IV Conclusiones y recomendaciones. El avance redactado incorpora los capítulos con el grado de desarrollo realmente disponible y separa claramente *estimación de impacto pendiente* de los resultados experimentales medidos.

La matriz actual de trabajo adopta un objetivo general y tres específicos centrados en: (OE1) sensibilidad del BER a dropout; (OE2) contraste de TIFF compuesto y fusión multivista explícita; y (OE3) cobertura automática bajo límite de omisiones de PICADURA. El notebook de semana 12 definió una formulación anterior centrada en F1 y fusión multivista; se debe armonizar con la versión práctica antes del informe definitivo. En la versión profesionalizante la sección de hipótesis no aparece como un capítulo obligatorio, pero los objetivos deben seguir siendo medibles.

## 7. Limitaciones y pendientes

- **Fecha-clase:** las 21 RUSSET de VALIDATION y las 106 PICADURA se concentran en fechas nominales diferentes. No demuestra uso de fecha por el modelo, pero sí limita la inferencia causal y la generalización.
- **Reutilización del holdout:** los 127 TIFF han sido usados para seleccionar configuraciones. No constituyen prueba independiente.
- **Identidad de fruto:** por confirmar la agrupación y ausencia de fuga entre vistas, frutos y sesiones.
- **Etiquetas:** nueve casos recurrentes tienen revisión visual preliminar; falta verificación experta.
- **OE2 y OE3:** no se ha ejecutado una arquitectura de fusión multivista equivalente ni se han acordado los límites `C_min`/`O_max` de decisión automática.
- **Latencia:** p50, p95, p99, tiempo de lectura, throughput, errores e impacto operativo no medidos todavía. El notebook 19 es una actividad futura, no un resultado de esta entrega.
- **Impacto económico y usuario final:** no hay prueba de stakeholders ni cálculo de costos reales; no se simula retroalimentación.

## 8. Decisión de cierre de semana 14

Se conserva **dropout 0.25 como configuración candidata de trabajo**, no como modelo aprobado de producción. El entrenamiento con aumento muestra un beneficio consistente de BER bajo perturbaciones sintéticas, pero no reemplaza controles ni puede seleccionarse de forma concluyente sin considerar las omisiones de PICADURA. Se congelan los resultados actuales para documentarlos, preparar la medición de latencia y diseñar la validación independiente.

**Material de la semana:** presentación de últimas mejoras + registro Markdown de Sprint + avance Word/Markdown de tesis profesionalizante (opcional).
