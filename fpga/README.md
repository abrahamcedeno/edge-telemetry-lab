# fpga — DE10-Lite / Intel MAX 10

Codigo FPGA por fases. Plan y criterios en `../docs/roadmap/fpga_track.md`.

- `rtl/`     Fase A — Verilog: spi_master (ADXL345) + uart_tx -> telemetria real por UART hacia publisher.py.
- `nios_v/`  Fase B — soft-core RISC-V (Nios V) bare-metal en C.
