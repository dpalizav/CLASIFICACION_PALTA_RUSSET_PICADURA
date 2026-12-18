# UNIVERSIDAD NACIONAL DE INGENIERÍA

**UNIDAD DE POSGRADO DE LA FACULTAD DE INGENIERÍA INDUSTRIAL Y DE SISTEMAS**

**AVANCE DE TESIS DE MAESTRÍA — MODALIDAD PROFESIONALIZANTE**

**Título de trabajo:** Diferenciación de defectos superficiales RUSSET y lesiones visualmente compatibles con PICADURA en palta Hass mediante visión artificial y aprendizaje profundo.

**Programa:** Maestría en Inteligencia Artificial (denominación oficial y mención por confirmar).

**Tesista:** Luis Daniel Paliza Vilca.

**Asesor de tesis:** Pendiente de consignar según designación oficial.

**Lugar y fecha:** Lima, Perú. Diciembre de 2026.

**Estado del documento:** Avance académico de la semana 14. No es la versión definitiva ni acredita evaluación en condiciones de producción.

---

# Datos generales

| Campo | Información |
|---|---|
| Institución | Universidad Nacional de Ingeniería |
| Unidad de posgrado | Facultad de Ingeniería Industrial y de Sistemas |
| Programa | Maestría en Inteligencia Artificial, sujeto a verificación de mención oficial |
| Modalidad | Profesionalizante |
| Área de aplicación | Inspección visual de defectos superficiales en palta Hass |
| Unidad técnica de análisis | Archivo TIFF RGB compuesto, con tres franjas de cámara de un mismo fruto |
| Estado | Prototipo experimental en entorno de desarrollo |
| Línea de investigación y asesor | Pendientes de confirmación administrativa |

# Resumen provisional

Se estudió una solución de visión artificial basada en ResNet50 para diferenciar dos categorías visuales de defectos superficiales de palta Hass: RUSSET y lesiones compatibles con PICADURA. El desarrollo utilizó archivos TIFF RGB compuestos de tres franjas de adquisición. Se organizó un manifiesto de trabajo con 529 archivos de entrenamiento, 127 de validación histórica y 43 de evaluación exploratoria previamente consultada. Se evaluaron cinco tasas de dropout (0.20, 0.25, 0.30, 0.35 y 0.40) mediante tres semillas, manteniendo fijo el ajuste fino de `conv5_block3`, la resolución de 384 × 768 y un batch de 2. El menor error balanceado promedio (BER) correspondió a dropout 0.25: 14.75 % frente a 16.18 % de la referencia histórica con dropout 0.35. Después se entrenó una variante con desenfoque leve y aleatorio en TRAIN, manteniendo dropout 0.25. Ante desenfoques sintéticos de σ=1 y σ=2, el BER promedio pasó de 25.37 % a 18.54 % y de 26.69 % a 21.13 %, respectivamente. En imágenes originales pasó de 14.75 % a 15.06 %. Se observaron mejoras de BER, pero subsisten omisiones de PICADURA, asociación entre fecha y etiqueta, reutilización de la validación y falta de prueba independiente por fruto. El sistema todavía no se ha integrado a una línea de procesamiento y su viabilidad operativa y económica no ha sido demostrada.

**Palabras clave:** palta Hass; clasificación de defectos; ResNet50; dropout; robustez; error balanceado.

# Abstract (provisional)

A ResNet50-based computer vision solution was investigated to distinguish two visual categories of Hass avocado surface defects: RUSSET and lesions visually compatible with insect-related punctures. The development dataset comprised composite RGB TIFF files containing three camera strips, with 529 training files, 127 historical validation files, and 43 previously explored files. Five dropout rates (0.20, 0.25, 0.30, 0.35, and 0.40) were assessed using three random seeds while keeping the `conv5_block3` fine-tuning scope, the 384 × 768 input size, and batch size 2 fixed. Dropout 0.25 achieved the lowest mean balanced error rate (BER), 14.75 %, compared with 16.18 % for the historical dropout-0.35 reference. A subsequent variant introduced mild randomized blur only during training. Under synthetic Gaussian blur at σ=1 and σ=2, mean BER decreased from 25.37 % to 18.54 % and from 26.69 % to 21.13 %, respectively. On original images, mean BER changed from 14.75 % to 15.06 %. These development results indicate increased robustness under the tested perturbations, but missed PICADURA cases, date-label confounding, repeated use of the same validation set, and the absence of an independent fruit-level evaluation remain unresolved. The prototype has not been deployed on a packing line, and operational or economic viability has not yet been demonstrated.

**Keywords:** Hass avocado; surface defect classification; ResNet50; dropout; robustness; balanced error rate.

# Introducción

La clasificación visual de defectos superficiales es una actividad relevante para los procesos de inspección de palta Hass. En este estudio se consideran las categorías operativas RUSSET y PICADURA; esta última designa lesiones visualmente compatibles con picadura, sin implicar una confirmación entomológica. La cercanía de algunas características visuales, las condiciones de iluminación y la pérdida de nitidez pueden dificultar la identificación automatizada.

El trabajo desarrolla un prototipo experimental de apoyo a la clasificación a partir de imágenes RGB compuestas de tres franjas. La investigación analiza primero el comportamiento del clasificador ResNet50 en condiciones controladas y después una intervención dirigida a una vulnerabilidad observada: el desenfoque. El propósito profesionalizante es avanzar hacia una solución con desempeño verificable, requisitos explícitos y límites de operación identificados. La decisión de aceptación o rechazo comercial no se automatiza en este estado, porque depende de reglas y severidades de calidad que no han sido definidas ni autorizadas.

Se adopta como esquema documental la plantilla de tesis de maestría profesionalizante proporcionada por la UNI. Este avance registra lo que está ejecutado, distingue evidencias de estimaciones y deja señalados los apartados que dependen de experimentos o validaciones futuros.

# CAPÍTULO I. PLANTEAMIENTO DEL PROBLEMA

## 1.1 Diagnóstico

Las imágenes utilizadas representan frutos de palta Hass fotografiados en un sistema de adquisición con tres franjas visibles en cada archivo TIFF RGB compuesto. El inventario histórico fue auditado para identificar registros duplicados y separar los conjuntos de trabajo; el manifiesto revisado usado en la fase actual consta de 699 archivos: 529 de entrenamiento revisado, 127 de validación y 43 de evaluación exploratoria ya examinada. El TEST histórico de 126 imágenes fue consultado en fases anteriores y no constituye una evaluación final inédita.

En el conjunto de entrenamiento revisado se registraron 474 archivos PICADURA y 55 RUSSET. En validación histórica hay 106 PICADURA y 21 RUSSET. Este desbalance exige examinar las tasas de error por clase y no basar las conclusiones únicamente en la exactitud global. La validación presenta además una asociación entre clase y fechas nominales de adquisición: los 21 RUSSET corresponden a una fecha y las 106 PICADURA a sesiones distintas. Se trata de una amenaza de confusión que impide extrapolar directamente el resultado a nuevos lotes.

Los estudios experimentales identificaron una pérdida de rendimiento ante desenfoque gaussiano sobre imágenes de validación. La alteración afectó especialmente la recuperación de RUSSET en el checkpoint histórico de dropout 0.35. Esta observación motivó un nuevo entrenamiento con aumento de desenfoque leve, aplicado exclusivamente a TRAIN, para estudiar si el comportamiento del clasificador podía estabilizarse ante cambios de nitidez.

**Alcance del diagnóstico:** los datos muestran dificultades de clasificación y de robustez del prototipo. No se dispone todavía de una medición de errores humanos de la línea, una tasa de defectos comercial ni un costo de clasificación equivocada atribuible al proceso industrial.

## 1.2 Identificación y descripción del problema de estudio

El problema técnico consiste en que un clasificador de imágenes RGB podría confundir RUSSET con lesiones visualmente compatibles con PICADURA y presentar variaciones de desempeño ante condiciones de adquisición. En una aplicación futura de apoyo a inspección, estas confusiones podrían producir revisiones adicionales o decisiones erróneas si se conectaran directamente con una regla comercial; su impacto real todavía no se ha medido.

El alcance actual está limitado a la clasificación binaria por archivo TIFF de fruto completo. No incluye segmentación de lesiones, medición de severidad comercial, validación del origen biológico de una lesión, conexión con PLC ni integración en una línea de packing. Tampoco se atribuye independencia física entre dos TIFF diferentes sin evidencia de trazabilidad.

## 1.3 Formulación del problema

**Problema general.** ¿En qué medida una configuración mejorada de visión artificial reduce la tasa de error balanceada al diferenciar RUSSET y lesiones compatibles con PICADURA en palta Hass, respecto de ResNet50 de referencia, sobre frutos independientes?

**Problemas específicos.** (1) ¿Cómo varía el BER de ResNet50 ante diferentes tasas de dropout si se mantienen constantes las condiciones principales del entrenamiento? (2) ¿Qué diferencia de BER presenta una representación multivista de las tres franjas frente al procesamiento de la imagen TIFF compuesta? (3) ¿Qué cobertura de clasificación automática podría alcanzarse bajo un límite previamente definido de omisiones automáticas de PICADURA?

La formulación conserva la versión práctica de tres objetivos y BER primario. El notebook de matriz de la semana 12 incluyó una formulación anterior basada en F1 macro y fusión multivista; ambas versiones deben armonizarse con el docente antes de cerrar el documento definitivo.

## 1.4 Objetivos

**Objetivo general.** Cuantificar la reducción de la tasa de error balanceada de un clasificador de visión artificial mejorado respecto de ResNet50 de referencia, en la diferenciación de RUSSET y lesiones compatibles con PICADURA en palta Hass, sobre frutos independientes.

**Objetivos específicos.**

1. Cuantificar la variación de la tasa de error balanceada de ResNet50 según la tasa de dropout, manteniendo constantes el alcance de ajuste fino, la resolución, el batch y las particiones de desarrollo.
2. Medir la diferencia de la tasa de error balanceada entre el procesamiento de la imagen compuesta y la fusión multivista de las tres franjas, sobre las mismas imágenes por fruto.
3. Determinar la cobertura de clasificación automática del prototipo bajo un límite predefinido de omisiones de PICADURA, sobre frutos independientes.

**Estado:** el OE1 tiene resultados de desarrollo; OE2 y OE3 todavía requieren implementación, definición de criterios y evaluación. El experimento de desenfoque es complementario al análisis de robustez; no sustituye el contraste multivista.

## 1.5 Metodología

**Diseño.** Estudio aplicado y experimental de desarrollo de un clasificador supervisado con comparaciones controladas entre configuraciones. En las pruebas documentadas se mantiene ResNet50 con ajuste fino `conv5_block3`, entrada 384 × 768, batch 2 y semillas 123, 2026 y 31415. Se seleccionan checkpoints por pérdida en la validación original; las evaluaciones bajo desenfoque no eligen el checkpoint.

**Datos e instrumentos.** Unidad de análisis operativa: archivo TIFF compuesto por fruto, que representa tres franjas de cámara. Para los entrenamientos recientes se utilizaron 529 TIFF de TRAIN; el balanceo D1 incorporó 55 copias fotométricas de RUSSET generadas en memoria, sin tratarse como frutos adicionales. Se utilizaron 127 TIFF de VALIDATION ya explorada; las etiquetas visuales y la identidad por fruto siguen pendientes de verificación independiente.

**Procedimiento.** Primero se compararon cinco tasas de dropout (0.20–0.40) con tres semillas sobre la misma validación. Después se fijó provisionalmente dropout 0.25. En una comparación pareada, se conservaron los modelos de control y se entrenó una variante adicional que introdujo desenfoque gaussiano leve en el 35 % de las muestras de TRAIN, con σ escogido entre 0.5, 0.75 y 1.0. Las predicciones se contrastaron sobre las mismas imágenes originales y ante desenfoque sintético de σ=1 y σ=2.

**Indicadores.** BER = 0.5 × (1 − recall PICADURA + 1 − recall RUSSET). También se registran F1 macro, recall por clase, errores por clase y variabilidad entre semillas. Una disminución del BER representa menor error promedio por clase, pero no garantiza por sí sola que se cumpla una restricción operativa sobre omisiones de PICADURA.

**Validez y reproducibilidad.** Las tres semillas no representan tres conjuntos independientes. La validación fue reutilizada durante el desarrollo, el TEST histórico ya fue examinado, las clases están ligadas a fechas nominales distintas y la auditoría experta de nueve casos persistentes continúa pendiente. No se afirma una superioridad confirmatoria ni viabilidad industrial. El registro de código, semillas, configuraciones, métricas y checkpoints se mantiene en los notebooks y carpetas de resultados del repositorio local.

# CAPÍTULO II. MARCO TEÓRICO

## 2.1 Antecedentes bibliográficos

Se requiere integrar una revisión crítica, con citas verificables en estilo APA, sobre clasificación visual de defectos en frutos, redes convolucionales, estrategias multivista, robustez ante degradaciones de imagen y evaluación con conjuntos independientes. El criterio de selección deberá considerar el tipo de fruta, condiciones de captura, tamaño y procedencia de datos, particiones, métricas por clase y limitaciones de generalización. Las referencias científicas definitivas **no están consolidadas en este avance**; no se introducen citas bibliográficas que no se hayan comprobado.

## 2.2 Bases teóricas

**Clasificación visual supervisada.** Una red convolucional aprende parámetros para asociar representaciones de imagen con clases etiquetadas. En este proyecto la salida binaria se define por TIFF completo y no por cada franja o recorte considerado como fruta distinta.

**ResNet50 y ajuste fino.** ResNet50 constituye la arquitectura de referencia. En la configuración reciente se ajusta parcialmente `conv5_block3` mientras se conservan constantes la resolución y el batch para comparar variantes.

**Dropout y regularización.** Dropout desactiva temporalmente una fracción de las unidades de una capa durante entrenamiento. La tasa se estudió mediante una comparación controlada entre cinco valores, sin asumir que una tasa inferior sea necesariamente superior.

**Aumento de datos y robustez.** Las perturbaciones artificiales aplicadas solo en TRAIN pueden modificar la sensibilidad frente a cambios de imagen. En este trabajo se evaluó desenfoque gaussiano leve durante entrenamiento y desenfoque σ=1 y σ=2 durante una prueba de estrés sobre VALIDATION.

**Representación multivista.** El TIFF compuesto integra tres franjas procedentes de distintas vistas. Una fusión multivista explícita exige separar vistas conservando el identificador de fruto y entrenar una arquitectura con un mecanismo de combinación; ese experimento todavía no se ejecutó.

## 2.3 Definición de términos

| Término | Definición operacional en este avance |
|---|---|
| PICADURA | Etiqueta visual de lesión compatible con picadura; no confirma causa entomológica. |
| RUSSET | Etiqueta de alteración superficial observada en las imágenes del estudio. |
| BER | Promedio de tasas de error de PICADURA y RUSSET. |
| Recall PICADURA | Proporción de PICADURA reales correctamente identificadas. |
| Omisión automática | Fruto PICADURA real al que el prototipo asigna automáticamente RUSSET. |
| Cobertura automática | Proporción de frutos que reciben decisión automática sin derivación a revisión. |
| Checkpoint | Estado de pesos guardado durante entrenamiento y seleccionado por un criterio definido. |
| VALIDATION histórica | Conjunto de desarrollo de 127 TIFF ya empleado en decisiones experimentales. |

# CAPÍTULO III. PROPUESTA Y DESARROLLO DE LA SOLUCIÓN

## 3.1 Presentación de la propuesta de solución

Se propone un prototipo que recibe un TIFF RGB compuesto, verifica y prepara su entrada, aplica ResNet50 y devuelve probabilidades por categoría. Una etapa futura de decisión selectiva podrá derivar a revisión manual las clasificaciones que no satisfagan un criterio de confianza. La solución se diseñará para ser evaluable por fruto y trazable hasta su archivo original. En su estado actual no ejecuta decisiones comerciales ni se conecta a equipos de proceso.

**Flujo conceptual:** TIFF de fruto → lectura y ajuste 384 × 768 → ResNet50 con dropout configurado durante entrenamiento → probabilidades RUSSET/PICADURA → registro de predicción → futura revisión selectiva bajo límites de calidad.

**Criterios de evaluación de desarrollo:** disminución del BER respecto de controles equivalentes; estabilidad entre semillas; registro de recall y omisiones de PICADURA; trazabilidad y reproducibilidad. Los criterios definitivos de aceptación en campo, cobertura mínima (`C_min`) y omisión máxima (`O_max`) aún requieren definición con el área de calidad.

## 3.2 Desarrollo de la propuesta de solución

La implementación se organiza en lectura y auditoría del dataset, preparación de imagen, entrenamiento controlado, elección de checkpoints por `val_loss`, evaluación con BER/F1/recall y pruebas de perturbación. El notebook 15 ejecutó las comparaciones de dropout 0.20, 0.25, 0.30 y 0.40; la referencia 0.35 se recuperó del Sprint 15. El notebook 17 diagnosticó la sensibilidad de un checkpoint anterior ante brillo, contraste y desenfoque. El notebook 18 comparó tres controles con dropout 0.25 y tres variantes entrenadas con desenfoque.

La intervención de robustez se añadió solo a TRAIN: probabilidad 35 % de desenfoque gaussiano, con σ en {0.5, 0.75, 1.0}. En la selección del checkpoint, VALIDATION original quedó sin aumento. Para la comparación posterior se aplicó el mismo tratamiento sintético σ=1 y σ=2 a los modelos emparejados por semilla. Los checkpoints y los TIFF originales permanecieron sin sobrescribirse.

## 3.3 Análisis de datos y resultados

**Tabla 1. Sensibilidad a dropout en VALIDATION histórica (tres semillas por tasa).**

| Dropout | BER medio (%) | Desv. BER (pp) | F1 macro medio | Recall PICADURA (%) | Recall RUSSET (%) |
|---:|---:|---:|---:|---:|---:|
| 0.20 | 18.09 | 3.34 | 0.8593 | 98.74 | 65.08 |
| 0.25 | 14.75 | 0.83 | 0.8739 | 97.48 | 73.02 |
| 0.30 | 15.86 | 2.15 | 0.8594 | 96.86 | 71.43 |
| 0.35 | 16.18 | 2.19 | 0.8661 | 97.80 | 69.84 |
| 0.40 | 18.40 | 4.06 | 0.8502 | 98.11 | 65.08 |

La tasa 0.25 obtuvo el menor BER promedio entre las condiciones de desarrollo, con una diferencia observada de 1.43 puntos porcentuales respecto de 0.35. La diferencia entre tasas no es una mejora confirmada en datos independientes.

**Tabla 2. BER medio de los controles con dropout 0.25 y sus variantes con aumento de desenfoque.**

| Condición de evaluación | Control BER (%) | Con aumento BER (%) | Cambio (pp) |
|---|---:|---:|---:|
| Imágenes originales | 14.75 | 15.06 | +0.31 |
| Desenfoque σ=1 | 25.37 | 18.54 | −6.84 |
| Desenfoque σ=2 | 26.69 | 21.13 | −5.56 |

En las tres semillas, el aumento redujo el BER bajo ambas intensidades de desenfoque. En imágenes sin perturbación el BER promedio aumentó levemente, y no todas las semillas mostraron mejora. Estos resultados describen una prueba de estrés sintética sobre la validación conocida.

**Tabla 3. Recall por clase ante desenfoque (promedios de tres semillas).**

| Condición | Recall PICADURA control (%) | Recall PICADURA aumentado (%) | Recall RUSSET control (%) | Recall RUSSET aumentado (%) |
|---|---:|---:|---:|---:|
| σ=1 | 95.28 | 93.08 | 53.97 | 69.84 |
| σ=2 | 72.01 | 70.44 | 74.60 | 87.30 |

La recuperación de RUSSET aumentó en las pruebas de estrés, pero el recall de PICADURA disminuyó en promedio. Esto impide presentar la nueva variante como solución operativa aprobada, aunque el BER conjunto haya mejorado.

**Comparación de checkpoint de ejemplo (semilla 123).** En el control dropout 0.25, el BER fue 15.23 % con imagen original, 28.08 % ante σ=1 y 27.96 % ante σ=2. Con aumento de desenfoque fue 13.32 %, 17.59 % y 21.79 %, respectivamente. La comparación es descriptiva y no sustituye resultados agregados ni validación independiente.

## 3.4 Discusión e interpretación de los resultados

Las cinco tasas de dropout mostraron diferencias descriptivas. La configuración 0.25 ofreció un equilibrio favorable entre error medio y estabilidad en esta validación. Sin embargo, el mejor BER de una muestra reutilizada no demuestra que la misma tasa minimice el error en otra campaña.

La intervención con desenfoque atacó una debilidad detectada en pruebas anteriores y redujo el BER ante perturbaciones controladas. El resultado no fue uniforme por clase: la ganancia de recall RUSSET fue acompañada de un deterioro del recall PICADURA. Dada la sensibilidad práctica a omisiones de PICADURA, el criterio de selección futuro no podrá basarse solo en BER; tendrá que considerar un máximo de omisiones acordado con calidad.

La fecha de adquisición presenta confusión con la etiqueta dentro de la validación. Los nueve casos con errores persistentes cuentan con revisión visual preliminar, no con adjudicación experta. La independencia por fruto y lote no ha sido comprobada. En consecuencia, no corresponde afirmar reducción de rechazos comerciales, disminución de intervención humana ni despliegue efectivo.

## 3.5 Estimación del impacto de la solución

Este apartado queda **en preparación**. La plantilla profesionalizante solicita distinguir efectos medidos de efectos estimados y sustentar viabilidad y sostenibilidad. Hasta el corte del presente documento se midieron métricas de clasificación sobre datos de desarrollo, no el tiempo de ciclo de packing ni costos de operación reales.

Para avanzar se deberá medir latencia p50/p95/p99, tiempo de lectura y preprocesamiento TIFF, inferencia en GPU y throughput; luego definir criterios operativos con calidad y estimar escenarios de clasificación automática más revisión manual. Cualquier proyección de capacidad o costo-beneficio requerirá tasa real de ingreso de frutos, costos verificables, alcance de intervención y supuestos transparentes. Los indicadores de impacto no deben confundirse con cifras obtenidas en la prueba sintética.

# CAPÍTULO IV. CONCLUSIONES Y RECOMENDACIONES

## 4.1 Conclusiones preliminares

1. En la VALIDATION histórica de 127 TIFF, dropout 0.25 presentó el BER promedio más bajo entre cinco tasas comparadas con tres semillas (14.75 %). El objetivo de cuantificar sensibilidad a dropout cuenta con evidencia de desarrollo, pero todavía no existe confirmación en frutos independientes.
2. El aumento de desenfoque leve durante TRAIN redujo el BER promedio bajo perturbaciones sintéticas σ=1 y σ=2 en 6.84 y 5.56 puntos porcentuales, respectivamente. El pequeño deterioro promedio en originales y la reducción del recall PICADURA delimitan el alcance de la mejora.
3. El prototipo dispone de un flujo reproducible de entrenamiento y evaluación, pero todavía no se han medido su latencia operativa, su impacto económico ni los objetivos de fusión multivista y cobertura bajo límites de omisión. Por ello no puede declararse validada una implementación industrial.

## 4.2 Recomendaciones preliminares

1. Mantener dropout 0.25 como configuración de trabajo provisional, conservar los controles anteriores y evaluar cualquier mejora adicional con el mismo conjunto de condiciones, registrando las omisiones por clase.
2. Antes de seleccionar un modelo final, revisar las etiquetas dudosas con un especialista, comprobar la identidad por fruto y preparar una partición verdaderamente independiente de fechas/lotes adecuados; evitar volver a presentar el TEST histórico como prueba inédita.
3. Continuar con una evaluación de latencia y throughput medida, desarrollar la comparación multivista y definir con calidad los umbrales de cobertura y omisión antes de sustentar la viabilidad del prototipo.

# Referencias y base documental de este avance

Universidad Nacional de Ingeniería. (2023). *Guía N.° 2: Guía metodológica para la elaboración y presentación de la tesis de grado (para maestrías y doctorados).* Escuela de Posgrado.

Universidad Nacional de Ingeniería. (s. f.). *Plantilla de tesis de maestría: modalidad profesionalizante* [Plantilla académica proporcionada al curso].

**Evidencia técnica interna:** `Matriz_Consistencia_Semana_12.ipynb`, `Matriz_Consistencia_Practica_3_Objetivos.ipynb`, `01_Evidencias_Informe_Parcial_PI2.ipynb`, `15_Experimentos_Dropout_ResNet50.ipynb`, `17_Prueba_Robustez_ResNet50.ipynb`, `18_Mejora_Robustez_DataAugmentation.ipynb`, `00_resumen_dropout.csv`, `05_metricas_s15_recalculadas.csv`, `00_metricas_comparacion.csv` y `01_diferencias_pareadas.csv`. Los últimos cuatro CSV se emplearon para recalcular los cuadros del presente avance.

**Pendiente bibliográfico:** completar el marco teórico con artículos científicos trazables y referencias APA; la documentación interna no reemplaza la bibliografía científica exigida para la tesis definitiva.

# ANEXOS

## Anexo 1. Estado verificable de objetivos y evidencias

| Objetivo / componente | Estado al cierre de semana 14 | Evidencia principal |
|---|---|---|
| OE1: sensibilidad a dropout | Evaluación de desarrollo realizada | Notebook 15 y resumen de cinco tasas |
| Robustez ante desenfoque | Evaluación de desarrollo realizada; complementaria a OE1 | Notebooks 17–18 y comparaciones pareadas |
| OE2: fusión multivista explícita | Pendiente | No hay entrenamiento/evaluación multivista equivalente |
| OE3: cobertura bajo límite de omisión | Pendiente | `C_min` y `O_max` no definidos/aprobados |
| Latencia y throughput | Pendiente de medición reproducible | Notebook 19 proyectado; no declarar valores |
| Prueba independiente y expertos | Pendiente | Validación histórica reutilizada; nueve casos por revisar |
| Impacto de la solución | Pendiente de estimación sustentada | Requiere mediciones operativas y supuestos verificables |

## Anexo 2. Control de versiones

La documentación de semana 14 debe incorporarse al repositorio sin sobreescribir modelos o resultados originales. Los archivos de TIFF y los checkpoints de entrenamiento se conservan fuera de commits públicos salvo autorización expresa. El registro de Sprint correspondiente especifica rutas y evidencia ligera reproducible.

---

**Nota de elaboración.** Este documento es un avance de tesis y no pretende sustituir la plantilla oficial final, la validación metodológica con el docente ni la evaluación independiente necesaria para sustentar conclusiones generales.
