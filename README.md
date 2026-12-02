# Enciclopedia Total & Biblia Senior de CSS para Ingeniería en Ciencia de Datos

Fuente de consulta completa (sin necesidad de buscar en Google) que cubre la **historia desde el Proto-Indoeuropeo y el Latín**, el **diccionario exhaustivo de todas las piezas granulares y propiedades de CSS**, el **Cookbook completo de bloques reutilizables con HTML5 anotado + CSS**, y **aplicaciones renderizables en el navegador** para todo el espectro de un Ingeniero en Ciencia de Datos Senior.

---

## 1. Enciclopedia en 3 Tomos + Índice Maestro

| Documento | Contenido |
|---|---|
| [`00_ENCICLOPEDIA_CSS.md`](./00_ENCICLOPEDIA_CSS.md) | Resumen maestro y puerta de entrada a la obra completa. |
| [`01_TOMO_HISTORIA_ETIMOLOGIA_Y_LEXICO.md`](./01_TOMO_HISTORIA_ETIMOLOGIA_Y_LEXICO.md) | Etimología PIE → Latín → Imprenta → Web, Critical Rendering Path (DOM/CSSOM/Layout/Paint/GPU), y desglose léxico hasta el último byte (`U+0020`, `\t`, `tab-size`, `\A`, `/* */`, tokens y recuperación de errores). |
| [`02_TOMO_DICCIONARIO_PROPIEDADES_Y_MATEMATICAS.md`](./02_TOMO_DICCIONARIO_PROPIEDADES_Y_MATEMATICAS.md) | Diccionario completo de Cascada, Especificidad $(a,b,c)$, Selectores, Pseudo-clases/elementos, Unidades, Funciones Matemáticas/Trigonométricas, Colorimetría `oklch()`, todas las propiedades CSS por categoría y preguntas clave de nivel Senior. |
| [`03_TOMO_COOKBOOK_BLOQUES_Y_TEMATICAS.md`](./03_TOMO_COOKBOOK_BLOQUES_Y_TEMATICAS.md) | Cookbook con **HTML5 anotado + CSS puro**: Botones, Tarjetas (KPI, `:has()`, Glass, `@property`), 5 Temáticas cambiables sin JS, Navbar, Tabs sin JS, Acordeón `<details>`, Formularios (`:placeholder-shown`, `:user-invalid`, Switches), Tooltips, Modales `:target`, Skeletons y Barra de Progreso Scroll. |

---

## 2. Catálogo Vivo y Aplicaciones Renderizables (`index.html` + `paginas_ciencia_datos/`)

Abre [`index.html`](./index.html) directamente en cualquier navegador moderno para probar en vivo las **5 temáticas en CSS puro**, todos los bloques interactivos y acceder a las 12 páginas de aplicación:

| # | Página HTML5 Renderizable | Hoja CSS Pura | Dominio en Ciencia de Datos |
|---|---|---|---|
| 01 | [`index.html`](./index.html) | [`01_fundamentos_y_sistema_diseno_ds.css`](./css_paginas_ciencia_datos/01_fundamentos_y_sistema_diseno_ds.css) + [`catalogo_senior_css.css`](./catalogo_senior_css.css) | Portal Maestro, Sistema de Diseño `@layer`, Tokens `oklch()`, 5 Temáticas y Bloques UI. |
| 02 | [`02_eda_dataframes.html`](./paginas_ciencia_datos/02_eda_dataframes.html) | [`02_explorador_eda_y_dataframes.css`](./css_paginas_ciencia_datos/02_explorador_eda_y_dataframes.css) | EDA, DataFrames con encabezados `sticky`, `NaN`/outliers, histogramas, boxplots y matriz de correlación. |
| 03 | [`03_pipeline_etl_sql_nosql.html`](./paginas_ciencia_datos/03_pipeline_etl_sql_nosql.html) | [`03_pipeline_etl_y_bases_datos_sql_nosql.css`](./css_paginas_ciencia_datos/03_pipeline_etl_y_bases_datos_sql_nosql.css) | Pipelines DAG ETL/ELT, editor SQL con `tab-size: 4` y árbol NoSQL. |
| 04 | [`04_computo_paralelo_mlops.html`](./paginas_ciencia_datos/04_computo_paralelo_mlops.html) | [`04_computo_paralelo_nube_y_mlops.css`](./css_paginas_ciencia_datos/04_computo_paralelo_nube_y_mlops.css) | Clústeres GPU/Spark, gauge `conic-gradient` y Model Registry MLOps. |
| 05 | [`05_laboratorio_ml_drift.html`](./paginas_ciencia_datos/05_laboratorio_ml_drift.html) | [`05_laboratorio_ml_evaluacion_y_drift.css`](./css_paginas_ciencia_datos/05_laboratorio_ml_evaluacion_y_drift.css) | Matriz de confusión, SHAP divergente y alertas de Data Drift (PSI). |
| 06 | [`06_deep_learning_nlp.html`](./paginas_ciencia_datos/06_deep_learning_nlp.html) | [`06_deep_learning_redes_neuronales_y_nlp.css`](./css_paginas_ciencia_datos/06_deep_learning_redes_neuronales_y_nlp.css) | Capas neuronales, tokens BPE/NER y mapa de auto-atención Transformer. |
| 07 | [`07_matematicas_vectores_optimizacion.html`](./paginas_ciencia_datos/07_matematicas_vectores_optimizacion.html) | [`07_matematicas_calculo_vectores_y_optimizacion.css`](./css_paginas_ciencia_datos/07_matematicas_calculo_vectores_y_optimizacion.css) | Espacio vectorial 3D (`preserve-3d`), matriz, tableau Simplex y descenso de gradiente. |
| 08 | [`08_iot_telemetria_streaming.html`](./paginas_ciencia_datos/08_iot_telemetria_streaming.html) | [`08_iot_telemetria_tiempo_real_y_streaming.css`](./css_paginas_ciencia_datos/08_iot_telemetria_tiempo_real_y_streaming.css) | Telemetría IoT en tiempo real, sparklines CSS y detección de anomalías. |
| 09 | [`09_sector_salud_bioestadistica.html`](./paginas_ciencia_datos/09_sector_salud_bioestadistica.html) | [`09_sector_salud_genomica_y_bioestadistica.css`](./css_paginas_ciencia_datos/09_sector_salud_genomica_y_bioestadistica.css) | Biomarcadores fisiológicos, Forest Plot (IC 95%) y triaje clínico. |
| 10 | [`10_sector_privado_mercadotecnia.html`](./paginas_ciencia_datos/10_sector_privado_mercadotecnia.html) | [`10_sector_privado_mercadotecnia_y_negocio.css`](./css_paginas_ciencia_datos/10_sector_privado_mercadotecnia_y_negocio.css) | Embudo `clip-path`, cohortes de retención y test A/B bayesiano. |
| 11 | [`11_sector_publico_demografia.html`](./paginas_ciencia_datos/11_sector_publico_demografia.html) | [`11_sector_publico_demografia_y_geoespacial.css`](./css_paginas_ciencia_datos/11_sector_publico_demografia_y_geoespacial.css) | Pirámide poblacional y mapa coroplético SVG de 5 cuantiles. |
| 12 | [`12_seguridad_gobernanza_etica.html`](./paginas_ciencia_datos/12_seguridad_gobernanza_etica.html) | [`12_seguridad_gobernanza_privacidad_y_etica_ia.css`](./css_paginas_ciencia_datos/12_seguridad_gobernanza_privacidad_y_etica_ia.css) | Enmascaramiento PII, clasificación y auditoría de equidad algorítmica. |
| 13 | [`13_notebooks_reportes_print.html`](./paginas_ciencia_datos/13_notebooks_reportes_print.html) | [`13_notebooks_documentacion_y_reportes_ejecutivos.css`](./css_paginas_ciencia_datos/13_notebooks_documentacion_y_reportes_ejecutivos.css) | Notebooks multi-kernel (`Python`/`SQL`/`Julia`) y exportación PDF `@media print`. |
