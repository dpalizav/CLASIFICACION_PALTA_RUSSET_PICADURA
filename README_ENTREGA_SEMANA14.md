# Entrega semana 14 — instrucciones para integrar al repositorio

**Fecha límite indicada en el aula:** 18/12/2026, 19:10 h (Lima).
**Obligatorio:** últimas mejoras del modelo de IA.
**Opcional:** avance en plantilla de tesis de maestría profesionalizante.

Este paquete **no sustituye** el proyecto `PROYECTO_TI_2`. Conserva la estructura de carpetas del repositorio y aporta únicamente documentación, figuras y tablas ligeras. No contiene TIFF originales, checkpoints ni nuevas corridas de entrenamiento. Los resultados numéricos se calcularon a partir de `00_resumen_dropout.csv`, `05_metricas_s15_recalculadas.csv`, `00_metricas_comparacion.csv` y `01_diferencias_pareadas.csv` enviados anteriormente.

## Archivos principales

- `SPRINT_SEMANA14_CIERRE.md`: historia técnica, protocolo, resultados, limitaciones y pendientes.
- `8. informe/Presentacion_Semana14_Ultimo_Sprint.pptx`: diapositivas editables, con notas para exponer.
- `8. informe/Presentacion_Semana14_Ultimo_Sprint.pdf`: copia para abrir sin PowerPoint.
- `2. informe/Avance_Tesis_Profesionalizante_Semana14.docx`: documento Word en estructura de tesis profesionalizante.
- `2. informe/Avance_Tesis_Profesionalizante_Semana14.md`: versión Markdown editable en VS Code.
- `8. informe/figuras/semana14/`: figuras del experimento.
- `8. informe/tablas/semana14/`: CSV consolidados, tres semillas por condición.

## Integración en GitHub (sin borrar ni duplicar notebooks)

1. Copiar el contenido de esta carpeta a la raíz de `PROYECTO_TI_2`, respetando las rutas; aceptar **solo** archivos nuevos o revisados que se deseen integrar.
2. Desde terminal de VS Code, ejecutar `git status -sb` y comprobar la rama actual.
3. Si se desea una rama separada y el trabajo previo ya está guardado, ejecutar: `git switch -c sprint-semana14-cierre`.
4. Agregar selectivamente los nuevos archivos:

```bash
git add -- SPRINT_SEMANA14_CIERRE.md README_ENTREGA_SEMANA14.md
git add -- '2. informe/Avance_Tesis_Profesionalizante_Semana14.docx' '2. informe/Avance_Tesis_Profesionalizante_Semana14.md'
git add -- '8. informe/Presentacion_Semana14_Ultimo_Sprint.pptx' '8. informe/Presentacion_Semana14_Ultimo_Sprint.pdf'
git add -- '8. informe/figuras/semana14/' '8. informe/tablas/semana14/'
git diff --cached --stat
git diff --cached --check
git commit -m 'Semana 14: mejoras de dropout y robustez; avance profesionalizante'
git push -u origin sprint-semana14-cierre
```

El último comando es válido **solo si la rama activa es** `sprint-semana14-cierre`; si se trabaja en una rama existente, utilizar `git push` conforme a su seguimiento remoto. No se ha publicado ni modificado GitHub automáticamente.

**Evitar:** `git add -A` indiscriminado, publicar DATASET_PALTA, archivos de pesos `.h5`, fotos TIFF o resultados que contengan rutas y datos no autorizados.

## Comprobaciones antes de presentar

- Revisar que el PowerPoint abra y que las notas correspondan al tiempo disponible.
- Presentar BER de dropout 0.25 (14.75 %) como promedio de desarrollo, no como prueba de generalización.
- Enfatizar el compromiso de recall PICADURA bajo desenfoque.
- No reportar latencias p50/p95 ni impacto económico como medidos: permanecen pendientes.
- Para la parte opcional, mostrar avance del capítulo III y los límites declarados de implementación.


## Notebook de consolidación del Sprint 14

Se incluye `6. entrenamiento/18B_Consolidacion_Sprint_Semana14.ipynb`. Lee los resultados locales originales de `7. resultados/sprint_final_dropout/` y `7. resultados/sprint_final_blur/`, consolida dropout y robustez, y genera tablas y gráficas `nb_` dentro de `8. informe/`. No vuelve a entrenar. Se requiere además la referencia histórica de dropout 0.35 en `7. resultados/plan_mejora_final/*/05_metricas_s15_recalculadas.csv` o la tabla consolidada incluida en este paquete.

Para GitHub, incluir este notebook y los cinco productos `nb_` de la semana 14. No incluir datos TIFF ni checkpoints.
