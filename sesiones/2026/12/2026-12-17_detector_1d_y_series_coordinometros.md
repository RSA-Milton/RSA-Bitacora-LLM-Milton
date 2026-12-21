---
fecha: 2026-12-17
temas: [coordinometro, vision-artificial, opencv, plotly, series-temporales, windows]
entorno: [coordinometro]
autor: Milton
---

# Actividad del 2026-12-17

**Hitos de la jornada:**
Se retomó el contexto completo de los proyectos de coordinómetros (`RSA-Coordinometro-Optico`, `RSA-Concentrador-Presas` y `RSA-Analisis-Datos`) y se revisó el trabajo de titulación de Ronny Tene (2025), el script legado `src/vision/imageDetected2.py` y los notebooks históricos en `E:\Datos Presa Chanlud\Coordinometros\Fotos\Data Analytics`. Se descartó el enfoque 2D de Canny/Hough y las CNN por parches de la tesis, definiendo una arquitectura determinista 1D para medir el desplazamiento horizontal del cable de 2 mm.

A continuación se inspeccionaron visualmente las **51 peores fotografías** de los coordinómetros en `Data Analytics\Muestras`, descubriendo la causa física de las bandas horizontales negras: artefactos de *rolling shutter* inducidos por `GPIO.PWM(12, 100)` en el LED del pin 12. También se catalogaron protuberancias de óxido, ligera inclinación del cable, reflejos metálicos internos, encuadres uniborde (`SOLO_IZQ` / `SOLO_DER`), fotos subexpuestas recuperables y fallos irrecuperables (0 bytes, LED apagado, condensación total y *blooming*).

**Decisiones y Cambios:**
- Diseño del pipeline 1D por mini-franjas horizontales + mesetas de fondo + recta robusta proyectada a $y = 150$.
- Identificación de la corrección futura en hardware/firmware (`RSA-Coordinometro-Optico`): sustituir `GPIO.PWM(12, 100)` por `GPIO.output(12, GPIO.HIGH)`.

---

# Actividad del 2026-12-18

**Hitos de la jornada:**
Se amplió el entorno virtual `rsa_coordinometro` (`envs/coordinometro/environment.yml`) con `numpy` (`conda-forge`) y `opencv-python-headless`, implementando el núcleo `src/coordinometros/detector_cable_1d.py`, la prueba visual `test/coordinometros/test_detector_1d_muestras.py` y su launcher `bin/run_test_detector_1d.bat`. Tras auditar visualmente los paneles generados sobre las 51 muestras (~24 ms/foto), se incorporaron tres refinamientos críticos verificados con diff exacto fila por fila: consenso RANSAC 1D acotado (`|m| <= 0.06`), condición de máximo local estricto separado por valle (corrigiendo el desenfoque en `IZQ-N1-X` julio 2022) y detección de joroba especular (corrigiendo `IZQ-N1-X_20241202_160010` sin alterar las otras 50 muestras).

Seguidamente se implementaron el generador visual compartido `diagnostico_visual.py`, el analizador por lotes paralelo e incremental `analizar_series_coordinometros.py` (con lectura dual `.jpg`/`.zip`, salida en `E:\Datos Presa Chanlud\Coordinometros\Resultados`, calibración de $W_0$ por mediana móvil y Mecanismo 2 de alerta/rescate de ancho) y el limpiador seguro `limpiar_tmp_diagnostico.py`. Al ejecutar el lote completo sobre las **112.024 fotografías** de las 10 estaciones se obtuvo **92.2 % de recuperación global** (**103.338** mediciones válidas: `95.346 AMBOS`, `7.992 UNIBORDE`) con $W_0$ autocalibrado entre `207.9` y `234.1 px`. Finalmente se instaló `plotly` y se implementó el visualizador interactivo 100 % offline `visualizar_series_coordinometros.py` (Opción 5 en `main.py`), generando el tablero maestro `Resultados\Graficas\index_coordinometros.html` en 4 s, y se realizó el análisis de brechas temporales sobre las 8.686 fotos inválidas (`resumen_brechas_invalidas.csv` e `invalidas_priorizadas_revision.csv`), determinando que solo 5 episodios concentraban las brechas largas (`≥ 7 días`).

**Decisiones y Cambios:**
- Implementación de `detector_cable_1d.py`, `diagnostico_visual.py`, `analizar_series_coordinometros.py`, `limpiar_tmp_diagnostico.py`, `visualizar_series_coordinometros.py`, `test_detector_1d_muestras.py` y `bin/run_test_detector_1d.bat`.
- Definición de salida por defecto fuera de `Fotos` en `E:\Datos Presa Chanlud\Coordinometros\Resultados`.
- Actualización de `bin/run_coordinometros.bat`, `envs/coordinometro/environment.yml` y `src/coordinometros/main.py` (Opciones 3, 4 y 5).

**Scripts/Comandos relevantes:**
```cmd
cd /d C:\Users\miltonrsa\Documents\git\rsa-proyectos\RSA-Analisis-Datos
micromamba run -n rsa_coordinometro python test/coordinometros/test_detector_1d_muestras.py
micromamba run -n rsa_coordinometro python src/coordinometros/visualizar_series_coordinometros.py --no-abrir
```

---

# Actividad del 2026-12-21

**Hitos de la jornada:**
Se copiaron las 6.898 fotografías inválidas de prioridad `ALTA` y `MEDIA` a `Fotos\tmp` para inspección. Al observar los dos modos de degradación (muy oscuras vs. muy opacas de bajo contraste) y revisando las técnicas de `VIA\Actividad_1\Laboratorio_1.ipynb`, se implementó `src/coordinometros/preprocesar_imagenes.py` (Opción 6 en `main.py`) 100 % en `numpy` + `cv2` con Modo Comparativa (mosaicos 2×3 + entropía de Shannon + evaluación 1D) y Modo Lote. La comparativa demostró visualmente que **`CLAHE (clip=2.5)`** es la técnica más confiable (rescata imágenes opacas con señal real sin inventar falsos bordes en condensación pura o LED apagado).

Tras aplicar preprocesamiento y auditar visualmente las 454 fotos de `Fotos\tmp_preprocesadas` mediante `test_detector_1d_muestras.py`, se depuró la selección conservando **29 fotografías verificadas de `DER-N2-X`**. Se añadió el modo `--fusionar-preprocesadas` a `analizar_series_coordinometros.py` para inyectar las mediciones rescatadas en los CSV existentes (con marca `rescatada_preproc`, sin tocar jamás las fotos originales), elevando `DER-N2-X` de `96.0 %` a `96.4 %` válidas (`8.778` puntos), y se regeneró el dashboard HTML completo de las 10 estaciones. Finalmente se completó el cierre documental: contextos técnicos de los 6 módulos nuevos, transición técnica `2026-12-21_contexto-agente.md`, volcado en bitácora y actualización del índice temático federado.

**Decisiones y Cambios:**
- Creación de `src/coordinometros/preprocesar_imagenes.py` e integración como Opción 6 en `src/coordinometros/main.py`.
- Adición de `--fusionar-preprocesadas` en `src/coordinometros/analizar_series_coordinometros.py` y fusión de las 29 fotos rescatadas de `DER-N2-X`.
- Generación de 6 documentos de contexto en `RSA-Analisis-Datos/docs/context/`, transición técnica `docs/progress/2026-12-21_contexto-agente.md` y actualización de `indice_tematico.md`.

**Scripts/Comandos relevantes:**
```cmd
cd /d C:\Users\miltonrsa\Documents\git\rsa-proyectos\RSA-Analisis-Datos
micromamba run -n rsa_coordinometro python src/coordinometros/analizar_series_coordinometros.py --fusionar-preprocesadas "E:\Datos Presa Chanlud\Coordinometros\Fotos\tmp_preprocesadas"
micromamba run -n rsa_coordinometro python src/coordinometros/visualizar_series_coordinometros.py --no-abrir
```
---
