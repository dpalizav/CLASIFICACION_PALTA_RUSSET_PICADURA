# Último Sprint: mejoras y validación experimental de ResNet50

Proyecto de Investigación II — Maestría en Inteligencia Artificial
Aplicación: diferenciación de RUSSET y lesiones visualmente compatibles con PICADURA en palta Hass.
Documento de resultados experimentales y plan mínimo de despliegue.

## 1. Propósito y alcance

El último Sprint estudia si la regularización mediante dropout cambia el comportamiento de ResNet50 y en qué condiciones el clasificador comete errores. Se incorpora una evaluación adicional de robustez ante degradaciones controladas de imagen. La utilidad prevista es apoyar la inspección visual por fruto; todavía no se dispone de un sistema integrado a una línea de packing.

El catálogo de experimentos del curso solicita un experimento relevante frente a la mejor configuración estable del Sprint anterior, análisis e interpretación, documentación en Markdown dentro del repositorio y un plan mínimo de despliegue. La presente entrega incluye:

- Experimento principal de sensibilidad: dropout 0.30, 0.35 y 0.40, tres semillas por tasa.
- Análisis de errores: PICADURA, RUSSET, casos persistentes y slicing.
- Experimento complementario de robustez: brillo, contraste y desenfoque, sin reentrenar.
- Propuesta de despliegue mínimo con clasificación por fruto y derivación a revisión.

La comparación de tres tasas de dropout es un experimento de *sensibilidad*, no una ablación estricta con/sin dropout; no se ha ensayado dropout 0.00 en este Sprint.

## 2. Datos y modelo de referencia

La validación histórica contiene 127 registros TIFF: 106 PICADURA y 21 RUSSET. Las clases son desbalanceadas, por lo que la métrica principal es el error balanceado (BER). Se informa también F1 macro, recall por clase y número de errores.

**Configuración de referencia:** `RN50_S15_B3_384x768_s123`; ResNet50, ajuste fino `conv5_block3`, TIFF RGB compuesto, resolución 384 × 768, batch 2 y dropout 0.35.

| Indicador de la referencia | Resultado |
|---|---:|
| BER | 13.79 % |
| F1 macro | 0.8691 |
| Recall PICADURA | 96.23 % |
| Recall RUSSET | 76.19 % |
| Errores PICADURA | 4 / 106 |
| Errores RUSSET | 5 / 21 |

Se calcula `BER = 0.5 × (FN_PICADURA / N_PICADURA + FN_RUSSET / N_RUSSET)`. Menor BER indica menor tasa de error promedio entre las dos clases.

Todos los resultados siguientes corresponden a la misma validación de desarrollo previamente utilizada. La independencia física por fruto y por lote no está verificada; por eso estos valores no acreditan rendimiento de producción ni una prueba externa.

## 3. Experimento principal: variación de dropout

### 3.1. Procedimiento

Se comparan dropout 0.30, 0.35 y 0.40 con semillas 123, 2026 y 31415. Se mantiene ResNet50 `conv5_block3`, tamaño 384 × 768 y batch 2. Los modelos de dropout 0.35 proceden del Sprint 15; las seis corridas de 0.30 y 0.40 se ejecutaron en el Sprint final.

La interpretación causal del cambio de dropout requiere verificar en los archivos de configuración que el preprocesamiento, manifiesto, pesos iniciales y procedimiento de selección sean equivalentes. La auditoría anterior comprobó coincidencia de archivos y etiquetas entre las corridas del Sprint 15, pero esa revisión no sustituye el cotejo completo del protocolo de entrenamiento nuevo con el histórico.

Código: [`15_Experimentos_Dropout_ResNet50.ipynb`](<6. entrenamiento/15_Experimentos_Dropout_ResNet50.ipynb>).

### 3.2. Resultados por tasa (tres semillas)

| Dropout | BER medio | Desv. estándar BER | F1 macro medio | Recall PICADURA | Recall RUSSET |
|---|---:|---:|---:|---:|---:|
| 0.30 | 15.86 % | 2.15 pp | 0.8594 | 96.86 % | 71.43 % |
| 0.35 | 16.18 % | 2.19 pp | 0.8661 | 97.80 % | 69.84 % |
| 0.40 | 18.40 % | 4.06 pp | 0.8502 | 98.11 % | 65.08 % |

La desviación estándar corresponde a la variación entre tres semillas. Los resultados de dropout 0.35 proceden del recálculo de métricas del Sprint 15; las seis corridas nuevas se transcribieron de la tabla final mostrada por el notebook 15. Antes de publicar la evidencia definitiva en GitHub se debe incorporar el archivo original `00_resumen_dropout.csv` producido en el equipo.

![BER por tasa de dropout](<8. informe/figuras/sprint_final/ber_dropout.png>)

![Recall promedio por dropout](<8. informe/figuras/sprint_final/recall_dropout.png>)

### 3.3. Detalle por semilla

| Dropout | Semilla | BER | F1 macro | Errores PICADURA / 106 | Errores RUSSET / 21 | Checkpoint |
|---|---:|---:|---:|---:|---:|---|
| 0.30 | 123 | 18.08 % | 0.8453 | 3 | 7 | cabeza |
| 0.30 | 2026 | 15.70 % | 0.8637 | 3 | 6 | finetune |
| 0.30 | 31415 | 13.79 % | 0.8691 | 4 | 5 | finetune |
| 0.35 | 123 | 13.79 % | 0.8691 | 4 | 5 | no registrado en este resumen |
| 0.35 | 2026 | 18.08 % | 0.8453 | 3 | 7 | no registrado en este resumen |
| 0.35 | 31415 | 16.67 % | 0.8840 | 0 | 7 | no registrado en este resumen |
| 0.40 | 123 | 13.79 % | 0.8691 | 4 | 5 | finetune |
| 0.40 | 2026 | 19.99 % | 0.8382 | 2 | 8 | cabeza |
| 0.40 | 31415 | 21.43 % | 0.8433 | 0 | 9 | cabeza |

El BER promedio con dropout 0.30 fue 15.86 %, frente a 16.18 % con 0.35: diferencia de -0.32 puntos porcentuales. Esa diferencia es pequeña respecto de la dispersión entre semillas y no permite afirmar una mejora generalizable. Dropout 0.40 elevó el BER promedio a 18.40 % y redujo el recall medio de RUSSET.

La tasa 0.35 mantuvo el mayor F1 macro promedio (0.8661). Se conserva provisionalmente como referencia, sin interpretar la comparación como contraste definitivo de hipótesis.

Varias corridas nuevas seleccionaron el checkpoint de la cabeza clasificadora en lugar del ajuste fino. La elección del checkpoint forma parte del procedimiento registrado y debe explicarse al comparar resultados.

## 4. Análisis de errores y slicing

### 4.1. Error por clase

En la referencia hubo 4 errores entre 106 imágenes PICADURA (3.77 %) y 5 errores entre 21 imágenes RUSSET (23.81 %). El problema más evidente es la menor recuperación de RUSSET.

![Errores por clase en la referencia](<8. informe/figuras/sprint_final/errores_por_clase.png>)

### 4.2. Casos E01 a E09

Se compararon nueve casos históricos contra las tres semillas de referencia a 384 × 768. Esta tabla corresponde solamente a esas tres referencias, no a los nuevos seis modelos de dropout:

| Caso | Etiqueta histórica | Aciertos / 3 | Errores / 3 |
|---|---|---:|---:|
| E01 | PICADURA | 3/3 | 0/3 |
| E02 | PICADURA | 3/3 | 0/3 |
| E03 | RUSSET | 3/3 | 0/3 |
| E04 | RUSSET | 0/3 | 3/3 |
| E05 | RUSSET | 0/3 | 3/3 |
| E06 | RUSSET | 0/3 | 3/3 |
| E07 | RUSSET | 1/3 | 2/3 |
| E08 | RUSSET | 3/3 | 0/3 |
| E09 | RUSSET | 0/3 | 3/3 |

Los casos E04, E06 y E09 permanecieron incorrectos en las tres referencias; E05 también falló en las tres. La inspección de imágenes y sus etiquetas se encuentra en estado `preliminar_no_validada`. Un acierto representa coincidencia con la etiqueta histórica, no una adjudicación experta.

El notebook de slicing incorpora las corridas nuevas y sus respectivas predicciones, pero sus archivos de salida no se adjuntaron a esta consolidación; por ello no se declara aquí un conteo completo de los nueve casos sobre las nueve corridas. El archivo local `02_seguimiento_casos.csv` conserva ese detalle.

### 4.3. Cortes por fecha y condiciones visuales

En la referencia, las 21 imágenes RUSSET corresponden a la fecha nominal `250425`; las 106 PICADURA aparecen en `260520` (65), `260521` (12), `260522` (23) y `260527` (6). Por tanto, fecha y clase están asociadas en esta validación. No es posible aislar un efecto temporal de la clase ni demostrar generalización entre sesiones.

En el slicing exploratorio por intensidad media global de TIFF, la referencia registró los siguientes errores:

| Clase | Intensidad baja | Intensidad media | Intensidad alta |
|---|---:|---:|---:|
| PICADURA | 0/36 | 1/35 | 3/35 |
| RUSSET | 1/7 | 1/7 | 3/7 |

Estos cortes usan estadísticos globales de la imagen, no mediciones directas del tamaño o gravedad de la lesión. Los grupos de RUSSET contienen solo siete registros y no permiten generalizaciones fuertes.

Código: [`16_Analisis_Errores_Slicing.ipynb`](<6. entrenamiento/16_Analisis_Errores_Slicing.ipynb>).

## 5. Experimento complementario: robustez de imagen

### 5.1. Protocolo

Se congeló el modelo de referencia y se evaluaron las mismas 127 imágenes bajo siete condiciones. El notebook verificó previamente la reproducción de las predicciones históricas mediante el checkpoint cargado. Las perturbaciones se aplicaron tras el ajuste de tamaño a la región válida de imagen; el desenfoque se expresa como sigma de un filtro gaussiano en píxeles de la entrada redimensionada.

Código: [`17_Prueba_Robustez_ResNet50.ipynb`](<6. entrenamiento/17_Prueba_Robustez_ResNet50.ipynb>).
Tabla de resultados: [`metricas_robustez.csv`](<8. informe/tablas/sprint_final/metricas_robustez.csv>).

### 5.2. Resultados

| Condición | BER | Variación BER (pp) | IC 95 % de la variación (pp) | F1 macro | Recall PICADURA | Recall RUSSET |
|---|---:|---:|---:|---:|---:|---:|
| Original | 13.79 % | +0.00 | — | 0.8691 | 96.23 % | 76.19 % |
| Brillo -15% | 16.17 % | +2.38 | [-0.94; 7.61] | 0.8516 | 96.23 % | 71.43 % |
| Brillo +15% | 13.79 % | +0.00 | [0.00; 0.00] | 0.8691 | 96.23 % | 76.19 % |
| Contraste -15% | 16.17 % | +2.38 | [-0.94; 7.61] | 0.8516 | 96.23 % | 71.43 % |
| Contraste +15% | 13.79 % | +0.00 | [0.00; 0.00] | 0.8691 | 96.23 % | 76.19 % |
| Desenfoque σ=1 | 30.95 % | +17.16 | [6.69; 29.08] | 0.7470 | 100.00 % | 38.10 % |
| Desenfoque σ=2 | 38.10 % | +24.30 | [13.34; 35.74] | 0.6572 | 100.00 % | 23.81 % |

Los intervalos al 95 % provienen del remuestreo estratificado por etiqueta de las mismas imágenes. No corrigen posible dependencia por fruto, lote o sesión.

![BER por perturbación](<8. informe/figuras/sprint_final/robustez_ber.png>)

![Recall por perturbación](<8. informe/figuras/sprint_final/robustez_recall.png>)

### 5.3. Interpretación

- Reducir brillo o contraste en 15 % aumentó el BER de 13.79 % a 16.17 % (+2.38 pp). Los intervalos de remuestreo incluyen cero.
- Aumentar brillo o contraste en 15 % no cambió las clases predichas en estos 127 registros; esto no implica insensibilidad general a la luz.
- Con desenfoque σ=1, el BER subió a 30.95 % (+17.16 pp) y el recall RUSSET cayó a 38.10 %.
- Con desenfoque σ=2, el BER subió a 38.10 % (+24.30 pp), con 16 errores de RUSSET entre 21 imágenes. El recall PICADURA llegó a 100 %, pero esto se acompañó de una fuerte tendencia a clasificar RUSSET como PICADURA.

El desenfoque controlado revela una limitación más marcada que los cambios fotométricos ensayados. Los resultados no equivalen a una prueba con cámaras industriales desenfocadas ni a una validación externa: describen el comportamiento del modelo ante perturbaciones sintéticas del conjunto de desarrollo.

## 6. Conclusiones del último Sprint

1. El análisis de sensibilidad de dropout produjo diferencias observadas de BER, pero ninguna de las tasas nuevas demostró una ventaja consistente frente a 0.35 en la validación histórica. No se confirma estadísticamente la hipótesis específica solo con estos promedios.
2. RUSSET concentra una proporción de errores superior a PICADURA. El número reducido de RUSSET y la asociación entre clase y fecha limitan la interpretación del slicing.
3. La pérdida de nitidez constituye la principal vulnerabilidad observada en la prueba de robustez. El desempeño disminuyó notablemente ante filtros gaussianos de σ=1 y σ=2.
4. La evidencia disponible describe desarrollo experimental. No se ha comprobado generalización a frutos o lotes nuevos ni desempeño integrado a una línea de packing.

## 7. Relación con los objetivos de la matriz de consistencia

| Objetivo específico | Estado al cierre de este Sprint | Evidencia |
|---|---|---|
| OE1. Efecto del dropout sobre BER | Experimento de desarrollo realizado; contraste confirmatorio pendiente | Nueve corridas descriptivas y comparación entre semillas |
| OE2. Imagen compuesta frente a fusión multivista | Pendiente | La fusión multivista explícita aún no se ha entrenado ni evaluado |
| OE3. Cobertura automática bajo límite de omisiones | Pendiente | Faltan límites operativos `C_min`, `O_max` y una política congelada de derivación |

El experimento de robustez y el slicing son actividades complementarias del Sprint; no se presentan como hipótesis nuevas para mantener la matriz con tres objetivos específicos.

## 8. Plan mínimo de despliegue del prototipo

| Componente | Función | Estado |
|---|---|---|
| Entrada TIFF RGB por fruto | Validar formato, tamaño, lectura y trazabilidad | Flujo definido; validación de campo pendiente |
| Preprocesamiento | Conservar el tratamiento aplicado durante el entrenamiento | Disponible en notebooks; empaquetado pendiente |
| Inferencia ResNet50 | Obtener probabilidades por clase | Evaluado en entorno WSL/GPU de desarrollo |
| Decisión selectiva | Emitir PICADURA, RUSSET o *requiere revisión* | Política y umbrales pendientes |
| Registro de resultado | Guardar fruto, sesión, modelo, predicción, probabilidades, duración y decisión | Pendiente de integrar en prototipo |
| Verificación operativa | Medir latencia p50/p95, memoria y errores de entrada | Pendiente |

El prototipo se orienta a **apoyar** la inspección. La clase RUSSET no equivale a aceptación comercial automática y la clase PICADURA no equivale por sí sola a rechazo: esas decisiones dependen de criterios de calidad y severidad aún no incorporados.

Antes de afirmar aptitud de operación se requiere una prueba independiente con frutos y sesiones trazables, etiquetas verificadas, límites aprobados de omisión y cobertura, así como mediciones de latencia en el hardware de destino.

## 9. Evidencia reproducible y archivos

- Entrenamiento original: [`14_Entrenamiento_Controlado_ResNet50.ipynb`](<6. entrenamiento/14_Entrenamiento_Controlado_ResNet50.ipynb>).
- Dropout: [`15_Experimentos_Dropout_ResNet50.ipynb`](<6. entrenamiento/15_Experimentos_Dropout_ResNet50.ipynb>).
- Slicing: [`16_Analisis_Errores_Slicing.ipynb`](<6. entrenamiento/16_Analisis_Errores_Slicing.ipynb>).
- Robustez: [`17_Prueba_Robustez_ResNet50.ipynb`](<6. entrenamiento/17_Prueba_Robustez_ResNet50.ipynb>).
- Figuras de este resumen: [`8. informe/figuras/sprint_final/`](<8. informe/figuras/sprint_final/>).
- Tablas ligeras del resumen: [`8. informe/tablas/sprint_final/`](<8. informe/tablas/sprint_final/>).
- Historiales, checkpoints y predicciones completos: carpetas locales `7. resultados/sprint15_entrenamiento/`, `7. resultados/sprint_final_dropout/`, `7. resultados/sprint_final_slicing/` y `7. resultados/sprint_final_robustez/`.

El archivo [`comparacion_dropout_consolidada.csv`](<8. informe/tablas/sprint_final/comparacion_dropout_consolidada.csv>) combina métricas recálculadas del Sprint 15 y resultados nuevos transcritos de la captura del notebook 15. Para una entrega plenamente reproducible, anexar o versionar el CSV original `00_resumen_dropout.csv` generado en VS Code y confirmar la equivalencia de protocolos.

No subir TIFF propietarios ni checkpoints voluminosos al GitHub público. Publicar notebooks, configuración, tablas y figuras sin rutas sensibles ni archivos originales de captura.

## 10. Aspectos pendientes antes del cierre de tesis

- Revisión especializada de etiquetas de E01–E09 y trazabilidad por fruto.
- Verificación de equivalencia integral de las corridas históricas y nuevas.
- Nueva evaluación independiente por fruto/lote, con representación de ambas clases en condiciones comparables.
- Entrenamiento y comparación de la propuesta multivista del OE2.
- Definición con calidad de `C_min`, `O_max` y el criterio de revisión del OE3.
- Medición de latencia y preparación del prototipo de clasificación selectiva.

---

*Fuentes de este resumen: salidas del Sprint 15 y los notebooks 15–17, CSV auditados `05_metricas_s15_recalculadas.csv` y `08_seguimiento_casos_persistentes.csv`, captura de resultados nuevos de dropout compartida en la conversación y archivo `02_metricas_robustez.csv` proporcionado para esta entrega.*
