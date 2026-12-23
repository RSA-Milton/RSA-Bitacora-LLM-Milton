---
fecha: 2026-12-22
temas: [coordinometro, series-temporales, calibracion, embalse, plotly, csv]
entorno: [coordinometro, analisis-datos]
autor: Milton
---
# Actividad del 2026-12-22

**Hitos de la jornada:**
Se realizó el diagnóstico cuantitativo de los saltos abruptos presentes en las 10 series consolidadas (`*_serie_completa.csv`, 103,367 mediciones válidas) de los coordinómetros ópticos de la Presa Chanlud. Se confirmó una precisión base excelente (ruido 2 h de `5–10 µm`) y se identificó que los 85 saltos abruptos `> 0.35 mm` mezclaban dos fenómenos: falsos escalones reversibles por deriva de la mediana móvil `w0_tramo_px` durante degradaciones ópticas prolongadas (ej. `W≈65 px` en `DER-N2-X` con pico artificial de `±7.8 mm` y `W≈172 px` en `IZQ-N1-X`), y saltos físicos reales por mantenimiento/reencuadre de cámara.

Además, se auditó la carpeta histórica `E:\Datos Presa Chanlud\Coordinometros\Calibraciones\` (23 imágenes `600×300`), extrayendo las estampas azules reales al segundo y ejecutando `detector_cable_1d.py` sobre todas ellas. Se confirmó la campaña de calibración del `2023-12-20` (10:22–14:02) y, mediante el cruce con los CSV, se infirió que `IZQ-N2-X/Y` sí fueron recentradas físicamente el `2023-12-20` (12:00–14:00), mientras que sus fotos `_F` del `2024-03-12` fueron capturas remotas de verificación sin intervención mecánica.

**Decisiones y Cambios:**
- Se generaron `registro_calibraciones_detalle.csv`, `referencia_calibracion_estaciones.json`, los 23 paneles visuales en `Calibraciones\diagnostico_bordes\` y el documento `PROTOCOLO_Y_BLUEPRINT_CALIBRACION.md` para estandarizar futuras campañas y guiar el script `procesar_calibracion.py`.
- Se confirmó la disponibilidad de `E:\Datos Presa Chanlud\Niveles embalse\Niveles Chanlud 2019-2026.csv` (datos horarios `2019–2026`) y se definió su uso exclusivo en Capa 2 (modelo HS en brechas largas) y Capa 3 (visualización/validación estructural), manteniendo la Capa 1 puramente óptica.
- Se diseñó la Capa 1 acotando `w0_tramo_px` a `[190, 265] px`, ventana móvil `61`, desempate contra vecinos sanos y modo `--recalibrar-csv`, manteniendo `x = 0` como origen de `posicion_mm`.

**Scripts/Comandos relevantes:**
```bash
# Análisis de saltos abruptos y estampas de calibración
micromamba run -n rsa_coordinometro python analizar_saltos_mantenimiento.py
micromamba run -n rsa_coordinometro python generar_registro_calibraciones.py
```
---

# Actividad del 2026-12-23

**Hitos de la jornada:**
Se implementó y ejecutó la **Capa 1** en `analizar_series_coordinometros.py` (`--recalibrar-csv`, `4.77 s` para las 10 estaciones), logrando reducir los saltos abruptos `> 0.35 mm` de **85 → 31** (63.5 % eliminados automáticamente; `IZQ-N1-X` bajó de 44 a 6 saltos y `DER-N2-X` de `9.68` a `2.08 mm` pico-a-pico).

Posteriormente se implementó y ejecutó la **Capa 2** mediante el nuevo módulo `nivelar_series_coordinometros.py` (Opción 7 en `main.py`, `3.21 s`), integrando `Niveles Chanlud 2019-2026.csv` (`50,639` registros horarios), `referencia_calibracion_estaciones.json`, enmascarado `OPTICA_SEVERA` (`W ∉ [120, 280] px`), catálogo editable `eventos_mantenimiento.csv` (`36` eventos con filtro de estabilidad `MAD <= 0.25 mm`), compensación `MEDIANA_24H` para mantenimientos cortos y regresión conjunta robusta Huber Hidrostática–Estacional (`HS_EMBALSE`) para brechas largas. Se actualizó `visualizar_series_coordinometros.py` con 3 subgráficos sincronizados (desplazamiento nivelado + crudo opcional + marcas, nivel del embalse y ancho vs `W0`).

Finalmente, se creó `exportar_entrega_ingenieria.py` (Opción 8 en `main.py`) para generar la carpeta autocontenida offline `Resultados\Entrega_Ingenieria\` dirigida al ingeniero civil, con 10 CSV diarios (`Original`, `Capa 1`, `Capa 2`, embalse), `consolidado_diario_coordinometros.csv` (`1,286` días), `LEEME_INGENIERIA.md` y el dashboard `index_ingenieria.html` con botones ordenados (`Original → Capa 1 → Capa 2 → Comparar las 3`) y márgenes verticales corregidos para evitar solapamiento del selector `3M | 6M | 1A | Todo`.

**Decisiones y Cambios:**
- `analizar_series_coordinometros.py`: banda física `[190, 265] px`, ventana `61`, desempate contra vecinos `AMBOS` sanos, `desplazamiento_mm` relativo a `x_base_px` y bandera `--recalibrar-csv`.
- `nivelar_series_coordinometros.py`: nuevo módulo con 5 columnas derivadas al final de cada CSV sin alterar mediciones crudas, más `modelo_hs_estaciones.csv`.
- `visualizar_series_coordinometros.py`: actualización a 3 subgráficos sincronizados con embalse y marcas de eventos.
- `exportar_entrega_ingenieria.py`: nuevo exportador diario y dashboard simplificado para Ingeniería Civil (incluye corrección visual del orden de botones y solapamiento de `rangeselector`).

**Scripts/Comandos relevantes:**
```bash
PYTHONPATH=src micromamba run -n rsa_coordinometro python -m coordinometros.analizar_series_coordinometros --recalibrar-csv
PYTHONPATH=src micromamba run -n rsa_coordinometro python -m coordinometros.nivelar_series_coordinometros --regenerar-eventos
PYTHONPATH=src micromamba run -n rsa_coordinometro python -m coordinometros.visualizar_series_coordinometros --no-abrir
PYTHONPATH=src micromamba run -n rsa_coordinometro python -m coordinometros.exportar_entrega_ingenieria --no-abrir
```
---
