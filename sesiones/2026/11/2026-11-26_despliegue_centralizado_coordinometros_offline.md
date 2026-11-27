---
fecha: 2026-11-26
temas: [deploy, dependencias, venv]
entorno: [coordinometro]
autor: Milton
---

# Actividad del 2026-11-26

**Hitos de la jornada:**
Se revisó el estado actual de `RSA-Concentrador-Presas` y `RSA-Coordinometro-Optico` y se diseñó la arquitectura de despliegue centralizado por empuje (*push*) desde el Concentrador Principal hacia los 12 coordinómetros ópticos de la presa, evitando mantener clones Git independientes en cada nodo y preparando el terreno para cortar su acceso a internet.

Se formalizó el plan de implementación por fases en `RSA-Coordinometro-Optico/docs/blueprints/2026-11-26_despliegue_centralizado_dependencias_offline.md` cubriendo cuatro frentes: el desplegador `src/deploy/pull_coordinometro.py`, el empaquetado de dependencias offline, la adaptación `--offline` de `update.sh` y la documentación técnica.

**Decisiones y Cambios:**
- Definir `src/deploy/pull_coordinometro.py` dentro de `RSA-Coordinometro-Optico` aceptando host posicional (`DER-N3-X`), `--lado DER|IZQ`, `--all` y bandera explícita `--update` (sin ejecución automática por defecto).
- Excluir `.git/`, `.env` y configuraciones locales en `rsync -avz --delete`, garantizando la preservación total de `coordinometro.json` y `.env` en cada nodo.
- Registrar trazabilidad de versión remota en `.deploy_info` sin ensuciar el clon maestro del concentrador.

---

# Actividad del 2026-11-27

**Hitos de la jornada:**
Se implementaron y validaron en hardware real de laboratorio (`CON01` hacia `DER-N3-X`) las cuatro fases del blueprint de despliegue centralizado y operación offline. Durante las pruebas con `DER-N3-X` (Raspbian 9 Stretch ARMv6l, Python 3.5.3) se comprobó que `python3-opencv` requiere compilación local extensa y ya viene precompilado en la imagen maestra del SO de los 12 coordinómetros, por lo que se delegó la base nativa a la imagen maestra y se versionó un *wheelhouse* liviano (`74 KB` para `paho-mqtt==1.6.1`) directamente dentro de `offline_deps/wheelhouse/` en el repositorio.

Adicionalmente, las pruebas revelaron que `python3 -m venv` en Raspbian Stretch no incluye `venv/bin/pip`. Se actualizó `update.sh --offline` para usar `zipfile` como mecanismo *fallback* automático en `site-packages` cuando falta `pip`, logrando validar `OK_IMPORTS` (`cv2`, `numpy`, `paho.mqtt.client`) y el despliegue por lote `--lado DER --update` con tolerancia a nodos desconectados.

**Decisiones y Cambios:**
- Versionar `offline_deps/wheelhouse/` (únicamente `.whl` Python puros `py3-none-any.whl`) y `offline_deps/manifest.json` dentro de `RSA-Coordinometro-Optico`, excluyendo `offline_deps/deb/` en `.gitignore`.
- Crear `src/deploy/pull_coordinometro.py`, `src/deploy/preparar_deps_offline.sh`, `requirements.offline.txt`, `requirements.apt.txt` y `docs/context/pull_coordinometro_context.md`.
- Adaptar `update.sh` con `--offline`, `--install-deb`, comprobación `venv/bin/python3`, fallback `zipfile` y verificación de *imports* `[5/5]`.

**Scripts/Comandos relevantes:**
```bash
# Actualizar wheelhouse en repositorio (en equipo con internet)
bash ~/git/RSA-Coordinometro-Optico/src/deploy/preparar_deps_offline.sh

# Desplegar código + wheelhouse y ejecutar update.sh --offline en uno o más nodos
python3 ~/git/RSA-Coordinometro-Optico/src/deploy/pull_coordinometro.py DER-N3-X --update -v
python3 ~/git/RSA-Coordinometro-Optico/src/deploy/pull_coordinometro.py --lado DER --update
```
---
