---
fecha: 2026-12-11
temas: [almacenamiento, empaquetado, micromamba, windows]
entorno: [coordinometro]
autor: Milton
---

# Actividad del 2026-12-11

**Hitos de la jornada:**
Se revisó el historial reciente de `RSA-Concentrador-Presas` y `RSA-Coordinometro-Optico` a través del índice temático federado, confirmando como últimos hitos el pipeline de sincronización/empaquetado ZIP mensual (ADR-029) y el despliegue centralizado offline (ADR-030). A continuación, para organizar el histórico de fotografías descargadas en disco externo en Windows 11 (`E:\Datos Presa Chanlud\Coordinometros\Fotos`) sin mezclar herramientas de escritorio dentro del repositorio de campo, se diseñó e implementó una suite dedicada en `RSA-Analisis-Datos`.

Se portó y desacopló `migrar_nombres_fotos.py` a `src/coordinometros/` eliminando dependencias de Linux (`os.statvfs()`, rutas `/home/pi/...`, importación de `LeerArchivoJSON` y fallback peligroso a `hostname` del PC), incorporando modos `arbol` (lote) y `carpeta` (estación única), operación `Copiar`/`Mover`, detección de duplicados por SHA-256 y la jerarquía del concentrador (`<LADO>/<ESTACION>/<AÑO>/<AÑO-MES>/`). Además, se implementó el empaquetador mensual `empaquetar_fotos.py` con verificación CRC-32 (`zf.testzip()`), el menú extensible `src/coordinometros/main.py`, la receta ligera `envs/coordinometro/environment.yml` y el launcher `bin/run_coordinometros.bat`.

Durante el primer lanzamiento en Windows 11, `micromamba` se congeló al intentar consultar los canales comerciales por defecto (`repo.anaconda.com`, `pkgs/msys2/win-64`). Se resolvió añadiendo `- nodefaults` en `environment.yml` y `--override-channels -c conda-forge` en `run_coordinometros.bat`. Al ejecutar el primer `--dry-run` sobre el disco externo (113.394 archivos), se detectaron 67.219 fotos legacy reconocidas y 45.937 imágenes omitidas con doble extensión `.jpg.jpg`.

**Decisiones y Cambios:**
- Creación de `src/coordinometros/main.py`, `migrar_nombres_fotos.py`, `empaquetar_fotos.py`, `envs/coordinometro/environment.yml` y `bin/run_coordinometros.bat` en `RSA-Analisis-Datos`.
- Forzado exclusivo de `conda-forge` (`nodefaults` + `--override-channels -c conda-forge`) en el launcher y receta de entorno `rsa_coordinometro` para evitar bloqueos en `repo.anaconda.com`.
- Omisión de comprobación de espacio en disco (disco externo de 2 TB) y preservación de sufijos `_N` en colisiones de distinto contenido.

**Scripts/Comandos relevantes:**
```cmd
:: Ejecución de dry-run con salida a archivo en Escritorio
cd /d C:\Users\miltonrsa\Documents\git\rsa-proyectos\RSA-Analisis-Datos
micromamba run -n rsa_coordinometro python src\coordinometros\migrar_nombres_fotos.py --modo arbol --origen "E:\Datos Presa Chanlud\Coordinometros\Fotos" --destino "E:\Datos Presa Chanlud\Coordinometros\Fotos" --dry-run -v > "%USERPROFILE%\Desktop\dry_run_fotos.txt" 2>&1
```
---

# Actividad del 2026-12-13

**Hitos de la jornada:**
Al identificar que los 45.937 archivos `.jpg.jpg` residían dentro de subdirectorios `tmp`, se realizó una auditoría de solo lectura sobre todo el árbol `E:\Datos Presa Chanlud\Coordinometros\Fotos` antes de modificar el migrador. La auditoría sobre las 27 carpetas `tmp` confirmó que **0 fotos eran únicas** y que el 100% (45.938 archivos) coincidía en estación y timestamp con fotos principales pero con distinto tamaño (~30 KB frente a ~110 KB de las originales), comprobando que correspondían a imágenes derivadas de un procesamiento previo de detección de bordes que no debían mezclarse con el histórico original.

**Decisiones y Cambios:**
- Descartar el soporte de doble extensión `.jpg.jpg` para evitar contaminar el histórico con 45.938 archivos procesados (`_1.jpg`).
- Definir la exclusión por defecto de carpetas temporales (`tmp`, `temp`, `.git`, `__pycache__`) durante el escaneo.

---

# Actividad del 2026-12-14

**Hitos de la jornada:**
Se implementó la constante `CARPETAS_EXCLUIDAS_DEFECTO = {"tmp", "temp", ".git", "__pycache__"}` y el flag CLI `--excluir-carpetas` en `migrar_nombres_fotos.py` (heredado automáticamente por `empaquetar_fotos.py`), podando dichas carpetas durante `os.walk` y protegiéndolas en `limpiar_carpetas_vacias()`. Un segundo `--dry-run` validó un conteo limpio de 67.456 archivos analizados: **67.218 fotos legacy** en 10 estaciones (`DER-N2..3-X/Y`, `IZQ-N1..3-X/Y`), **238 archivos de análisis/gráficos** omitidos limpiamente y 0 errores, tras lo cual se ejecutó la migración real del histórico en el disco externo.

**Decisiones y Cambios:**
- Incorporación de exclusión de carpetas temporales en `recolectar_archivos()` y `limpiar_carpetas_vacias()`.
- Adopción de la convención de carpetas `inbox` por estación (`<LADO>/<ESTACION>/inbox/`) para separar futuras descargas desorganizadas de las carpetas `tmp` de detección de bordes.

---

# Actividad del 2026-12-15

**Hitos de la jornada:**
Para optimizar el flujo recurrente de ingesta de fotos recién extraídas de los coordinómetros sin tener que recorrer las >67.000 fotos ya organizadas en disco externo USB, se implementó el modo dedicado `inbox` (`--modo inbox` y Opción 1 por defecto en el asistente de `migrar_nombres_fotos.py`). La función `recolectar_archivos_inbox()` localiza exclusivamente carpetas `inbox` saltando directorios de períodos (`YYYY`, `YYYY-MM`) y carpetas excluidas, mueve las fotos nuevas a `<LADO>/<ESTACION>/<AÑO>/<AÑO-MES>/`, conserva los duplicados idénticos (SHA-256) dentro de `inbox` para revisión manual y preserva la carpeta `inbox` raíz intacta al limpiar subcarpetas internas vacías.

**Decisiones y Cambios:**
- Adición de `recolectar_archivos_inbox()` y `--modo inbox` como modo predeterminado en `migrar_nombres_fotos.py`.
- Preservación de la carpeta `inbox` raíz de cada estación y retención de duplicados idénticos en `inbox` para verificación manual antes de vaciarla.

---

# Actividad del 2026-12-17

**Hitos de la jornada:**
Se consolidó el cierre documental de la sesión: se redactó el documento de transición técnica en `RSA-Analisis-Datos/docs/progress/2026-12-17_contexto-agente.md`, se realizó el volcado cronológico en la bitácora personal y se actualizó el índice temático federado en `RSA-Metodologias`.

**Decisiones y Cambios:**
- Emisión de la transición técnica semántica y actualización del índice maestro del Exocortex RSA.
---
