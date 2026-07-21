# edge-telemetry-lab

Monorepo del proyecto **edge-telemetry-lab** y del roadmap **IoT + IA** de Abraham Cedeño.
Un mini-pipeline de telemetría edge 100% local (sensor -> MQTT -> subscriber) que crece por
fases, con una rama de hardware **FPGA** (DE10-Lite / Intel MAX 10).

## Estructura

- **`docs/`** — decisiones, planificacion y documentos generados.
  - `docs/roadmap/` — sprint activo, seguimiento, recalendarizacion, encaje de microelectronica y track FPGA.
  - `docs/notas/` — notas de estudio.
- **`edge-telemetry/`** — codigo del pipeline (Linux / Bash / Python / MQTT / Docker).
  - `scripts/` (Bash) · `src/` (Python) · `mosquitto/config/` (broker) · `logs/` (ignorada salvo `.gitkeep`).
- **`fpga/`** — codigo FPGA por fases.
  - `rtl/` (Fase A: Verilog, SPI->UART) · `nios_v/` (Fase B: soft-core RISC-V).

## Seguridad

Nunca se versionan secretos: `.env`, `mosquitto/config/passwd` y `logs/` estan en `.gitignore`.
Copia `edge-telemetry/.env.example` a `edge-telemetry/.env` y rellena tus credenciales en local.

## Estado

Sprint 01 en curso (Fundamentos Dual). Ver `docs/roadmap/sprint_01.md`.
