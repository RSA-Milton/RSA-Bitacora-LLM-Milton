---
fecha: 2026-12-16
temas: [diagnostico, deploy, adquisicion, bcm2835]
entorno: [acelerografo]
autor: Milton
---

# Actividad del 2026-12-16

**Hitos de la jornada:**
Se diagnosticó un fallo crítico de inicialización en el despliegue de la nueva estación acelerográfica `STIS` (`ACEL-DEVP-UNIV-01`, modo `offline`), preparada a partir de una tarjeta microSD clonada de la estación de desarrollo (`DEV00`). Al arrancar el servicio `rsa-acelerografo.service`, el ejecutable `registro_continuo` terminaba inmediatamente con señal `SIGSEGV` (~150 ms de CPU) tras registrar únicamente `Sincronizacion NTP: Si` en `registro_continuo.log`, provocando un bucle de reinicios hasta alcanzar `StartLimitBurst=10` en `systemd`.

Mediante la inspección de `journalctl -u rsa-acelerografo.service`, ejecución manual en primer plano y revisión de `scripts/operation/acelerografo/registro_continuo_4.5.0.c` y `scripts/setup/instalar_librerias.sh`, se identificó la causa raíz exacta: el hardware era una **Raspberry Pi 4 Model B Rev 1.5 (BCM2711)** mientras que la librería enlazada estáticamente en `/usr/local/lib/libbcm2835.a` correspondía a **`BCM2835_VERSION 10058` (v1.58, de 2018)**, la cual no soporta BCM2711 y falla en `bcm2835_init()` con `gpio mmap failed: Cannot allocate memory` (tanto en kernel `6.1.21-v8+ aarch64` como en `6.1.21-v7l+ armv7l` tras probar `arm_64bit=0`). Como `main()` en `registro_continuo_4.5.0.c` ignora el valor de retorno de `ConfiguracionPrincipal()`, el programa continuaba hasta `bcm2835_spi_transfer()` con punteros no mapeados, detonando el `SIGSEGV`.

Para restablecer la operación en campo de inmediato, se migró la misma tarjeta microSD a una **Raspberry Pi 3**. El servicio `rsa-acelerografo.service` inició de forma nominal (`active (running)`), creando `STIS_261216-222408.dat` con crecimiento real a ~2,506 bytes/s (`475 KB → 488 KB` en 5 s), timestamps binarios UTC válidos en primera y última trama (`[26, 12, 16, 22, 24, 10]` → `[26, 12, 16, 22, 29, 9]`), `/tmp/my_pipe` activo, los 4 daemons de Supervisor en `RUNNING` y la tarea horaria verificada en `sudo crontab -l`.

**Decisiones y Cambios:**
- Se descartó el kernel de 64 bits (`6.1.21-v8+ aarch64`) como causa única al reproducirse el mismo error `gpio mmap failed: Cannot allocate memory` bajo `6.1.21-v7l+ armv7l` (`arm_64bit=0`).
- Se confirmó incompatibilidad estructural entre `libbcm2835` v1.58 (sin soporte RPi 4) y el SoC BCM2711.
- Se mitigó el despliegue de `STIS` migrando la tarjeta microSD a una Raspberry Pi 3 y se eliminaron los archivos `.dat` vacíos residuales (`STIS_261216-175726.dat` y `STIS_261216-180034.dat`).
- Se identificó como deuda técnica actualizar `main-libraries/` e `instalar_librerias.sh` a `bcm2835-1.75`, recompilar `registro_continuo` y `reset_master` (enlace estático) y validar el retorno de `ConfiguracionPrincipal()` en `registro_continuo_4.5.0.c`.

**Scripts/Comandos relevantes:**
```bash
# Diagnóstico de causa raíz (journald + versión de bcm2835)
journalctl -u rsa-acelerografo.service -n 80 --no-pager
grep BCM2835_VERSION /usr/local/include/bcm2835.h

# Verificación de integridad de timestamps en tramas del .dat activo
python3 -c "
with open('/home/rsa/data/registro-continuo/STIS_261216-222408.dat', 'rb') as f:
    b0 = f.read(2506)
    f.seek(-2506, 2)
    b1 = f.read(2506)
print('Primera trama (AA/MM/DD hh:mm:ss):', list(b0[2500:2506]))
print('Ultima trama  (AA/MM/DD hh:mm:ss):', list(b1[2500:2506]))
"

# Limpieza de .dat vacíos residuales y verificación de cron
sudo rm -f /home/rsa/data/registro-continuo/STIS_261216-175726.dat /home/rsa/data/registro-continuo/STIS_261216-180034.dat
sudo crontab -l
```

---

# Actividad del 2026-12-17

**Hitos de la jornada:**
Se formalizó el diagnóstico técnico completo del incidente en `RSA-Acelerografo` (`montajes/acelerografo-DEV00/docs/analysis/2026-12-17_diagnostico_incompatibilidad_bcm2835_1_58_rpi4_sigsegv.md`) para dejar trazabilidad de la incompatibilidad de `bcm2835-1.58` con Raspberry Pi 4, la amplificación del error a `SIGSEGV` por falta de validación en `ConfiguracionPrincipal()`, el plan de migración a `bcm2835-1.75` y los checkpoints de validación para futuros despliegues sobre RPi 4.

**Decisiones y Cambios:**
- Creado el documento formal de diagnóstico `docs/analysis/2026-12-17_diagnostico_incompatibilidad_bcm2835_1_58_rpi4_sigsegv.md` (estado `pendiente` para implementación de soporte RPi 4).
- Registrada la sesión y el diagnóstico en el índice temático federado (`rsa/RSA-Metodologias/indice/indice_tematico.md`).

**Scripts/Comandos relevantes:**
```bash
# Referencia de actualización futura en Raspberry Pi 4 (bcm2835-1.75 + recompilación estática)
cd /tmp && wget http://www.airspayce.com/mikem/bcm2835/bcm2835-1.75.tar.gz
tar zxvf bcm2835-1.75.tar.gz && cd bcm2835-1.75 && ./configure && make && sudo make check && sudo make install
cd /home/rsa/git/RSA-Acelerografo/scripts/setup
make clean all PROJECT_GIT_ROOT=/home/rsa/git/RSA-Acelerografo PROJECT_LOCAL_ROOT=/home/rsa/projects/acelerografo
```
---
