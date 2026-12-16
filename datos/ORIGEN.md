# Origen de los ficheros de esta carpeta

| Fichero | Contenido | Origen |
| --- | --- | --- |
| `hipotecas.csv` | Hipotecas mensuales sobre viviendas por provincia | SIMULADO |
| `ine_hipotecas_bruto.csv` | Las mismas hipotecas desde 2024, con el formato de descarga del INE | SIMULADO |
| `ine_respuesta_ejemplo.json` | Respuesta de ejemplo de la API del INE (tres meses, cuatro territorios) | SIMULADO |
| `poblacion.csv` | Población anual por provincia | SIMULADO |
| `euribor.csv` | Euríbor a un año, mensual | SIMULADO |
| `renta.csv` | Renta neta media por persona, por provincia y año | SIMULADO |
| `esperanza_vida.csv` | Esperanza de vida al nacer por país | SIMULADO |
| `ecv_hogares.csv` | Hogares con las variables de la Encuesta de Condiciones de Vida | SIMULADO |
| `barometro.sav` | Barómetro con la estructura de los del CIS | SIMULADO |
| `cis-oct2026/` | Barómetro de octubre de 2026 del CIS (estudio 3582): microdatos (`3582.sav`, `3582_num.csv`, `3582_etiq.csv`), cuestionario, libro de códigos y ficha técnica. Se usa en la sesión 6 | Real. Centro de Investigaciones Sociológicas, descargado de cis.es |
| `titanic.csv` | Pasajeros del Titanic (891): características y supervivencia. Conjunto clásico de aprendizaje automático | Real. Material del curso 2025-26 (C. G. Figuerola); es el conjunto de entrenamiento de la competición «Titanic» de Kaggle |
| `elecciones_29n_provincias.csv` | Elecciones generales del 29 de noviembre de 2026 al Congreso, por provincia: censo, votantes, válidos, blancos, nulos, votos a PP, PSOE y Vox, resto y candidatura más votada | **Real, provisional**. Agregado por provincias a partir de los ficheros por municipio de votomunicipal.es (CC BY 4.0), que parten del escrutinio provisional del Ministerio del Interior; consultados el 9 de diciembre de 2026. Sin voto exterior. Los totales nacionales de PP, PSOE y Vox coinciden con los publicados |
| `ecv_ccaa.csv` | Encuesta de Condiciones de Vida 2025 por comunidad autónoma: tasa de riesgo de pobreza (%) y renta neta media por persona (euros), con el nombre de la comunidad tal como lo escribe el INE | REAL. Fuente: INE, tablas 9963 y 9947, descargadas de la API el 16 de diciembre de 2026 |
| `matriculados_grado.csv` | Estudiantes matriculados en grado en España por rama y tipo de universidad, cursos 2015-16 a 2022-23 (separador `;`) | Material del curso 2025-26 (C. G. Figuerola). Fuente original por confirmar |
| `hipotecas_ccaa.csv` | Préstamos hipotecarios formalizados por mes y comunidad autónoma, mayo de 2011 a mayo de 2025: número y cuantía en euros (separador `;`) | Material del curso 2025-26 (C. G. Figuerola), que cita como fuente al Notariado. Fuente original por confirmar |

**SIMULADO** significa que los valores son inventados (con una forma verosímil) para poder
practicar sin conexión y sin redistribuir microdatos con licencia. No describen la realidad
y no deben citarse como datos.
