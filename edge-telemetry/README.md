# edge-telemetry — codigo del pipeline

Sprint 01+: sensor (sysfs/fallback) -> publisher.py -> Mosquitto (Docker) -> subscriber.py -> logs/telemetry.log.

- `scripts/`  read_sensor.sh, healthcheck.sh (Bash)
- `src/`      sensor.py, publisher.py, subscriber.py (Python, paho-mqtt 2.x)
- `mosquitto/config/`  mosquitto.conf (+ passwd generado, NO se versiona)
- `logs/`     salida en runtime (ignorada por git)

Copia `.env.example` a `.env` antes de ejecutar.
