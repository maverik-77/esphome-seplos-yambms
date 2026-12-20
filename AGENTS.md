# AGENTS.md — YamBMS (`esphome-seplos-yambms`)

## Project Overview
- **Project:** YamBMS (Yet another multi-BMS Merging Solution) — an ESPHome firmware solution that aggregates telemetry from parallel-connected Battery Management Systems (BMS), shunts, and balancers, runs smart cut-off/rebulk charging logic, and sends unified charge/discharge limits to an inverter via CAN bus or RS485 (`PYLON`, `SMA`, `Victron`, `LuxPower/EG4`).
- **Upstream Base:** Forked from `Sleeper85/esphome-yambms` (GPL-3.0).
- **Minimum ESPHome Version:** `2026.10.0`+ (or `2026.11.0`+ depending on branch; note ESPHome `2026.12` requires loading `sha256` for node ID hashing).
- **Recommended Hardware:** ESP32-S3 with ≥8 MB Flash and PSRAM (e.g., LilyGo T-Connect, Waveshare ESP32-S3-RS485-CAN, M5Stack AtomS3R) or RP2040.

## Repository Architecture & Key Files
- `packages/` — Core modular ESPHome YAML packages:
  - `packages/board/` — Hardware pinouts and board definitions (include **only one** board package per node).
  - `packages/bms/`, `packages/shunt/`, `packages/balancer/` — Device-specific RS485, UART, BLE, and CAN sniffer integrations.
  - `packages/yambms/` — Core merging engine (`yambms.yaml`), CAN/RS485 inverter output (`yambms_canbus.yaml`, `yambms_canbus_web_server.yaml`), and custom hooks (`yambms_custom.yaml`).
  - `packages/display/` — 800×480 LVGL UI packages (`*_ha_*.yaml` vs `*_esphome.yaml`).
- **Top-Level Entrypoints:**

  - `YamBMS_RP_*.yaml` — Remote Package configs pulling `packages/` directly from GitHub (`url` + `ref` + `refresh: 0s`).
  - `YamBMS_LP_*.yaml` / `YamBMS_Local_Packages_example.yaml` — Local Package configs using `!include` against local `packages/`.
  - `YamBMS_RP_BMS_SEPLOS_V1_V2_RS485_Modbus.yaml` & `YamBMS_RP_BMS_SEPLOS_V3_RS485_Modbus_sniffer.yaml` — Seplos-specific entrypoints.
  - `YamBMS_TConnect_FogstarECO.yaml` - Fogstar battery with Seplos BMS specific entrypoints.
- **Shared Config & Overrides:**
  - `yambms_config.yaml` — Centralizes shared substitutions across nodes (e.g., `modbus_baud_rate`, `modbus_send_wait_time`, `modbus_turnaround_time`, `modbus_update_interval`).
  - `yambms_custom.yaml` — User overrides and optional switches (e.g., `force float`) without modifying upstream `packages/yambms/yambms.yaml`.
  - `secrets_example.yaml` — Credential template (`!secret`). Never commit real `secrets.yaml`.
- **Supporting Directories:** `examples/` (single-node & multi-node templates), `documents/` (schematics, cut-off charging logic, how-tos), `HomeAssistant_Dashboards/` (Lovelace YAMLs), `firmware/` (`YamBMS_DEMO_ESP32.factory.bin` — generic ESP32 only, incompatible with ESP32-S3).

## Critical Domain & Safety Rules
1. **Parallel Configurations Only:** YamBMS merges **parallel-connected** battery banks only. Never configure it for series-connected BMS packs.
2. **Sequential `bms_id` Numbering:** All BMS units in a node—even across mixed brands—must have `bms_id` numbered sequentially starting at `1` (`1, 2, 3...`).
3. **Cell-Voltage Charging Logic:**
   - YamBMS overrides internal BMS charging logic (e.g., JK-PB) and calculates charge/discharge targets from `min_cell_voltage` and `max_cell_voltage` across all packs.
   - Key substitutions governing state transitions: `yambms_rebulk_v` (e.g., `52.8` V = 3.30 V/cell for 16S LFP), `yambms_eoc_timer` (max cut-off duration in minutes), `yambms_cutoff_timer` (seconds of sustained cut-off + no cell equalization), and `yambms_max_requested_charge_current` / `yambms_max_requested_discharge_current`.
   - `SoC 100%` is transmitted to the inverter only after full charge completion criteria are met.
4. **CAN Bus ACK & Inverter Safety:**
   - `yambms_canbus.yaml` monitors inverter heartbeat/ACK frames (`can_id 0x305`) via `canbus_link_timer` (default `5s`) and pauses CAN frame transmission for `30s` if no ACK arrives. Keep this safeguard intact when editing CAN packages.
   - Multiple CAN buses are supported by instantiating `yambms_canbus.yaml` with unique `canbus_id` and `canbus_name` values.
5. **Hardware, UART & RS485 Bus Limits:**
   - **Single-node:** Max 3× BLE BMS, max 3× UART BMS, or multiple RS485 BMS on a shared bus.
   - **Multi-node:** Max **2 UART** BMS/shunt per ESP32 (reserving the 3rd UART for the RS485 Modbus network) and max **2–3 BLE** devices per ESP32/ESP32-S3. `node1` runs as Modbus client + inverter CAN bridge; secondary nodes act as Modbus servers.
   - **Termination & Level Shifting:** Boards with onboard 120 Ω RS485 resistors (LilyGo T-CAN485, T-Connect, T-Connect Pro) must have the resistor removed if placed mid-bus. TJA1050/TJA1051 5V CAN transceivers require a 4.7 kΩ resistor on `CRX` for 3.3V level shifting.
6. **Display Offloading:** Prefer `YamBMS_RP_HA_Display.yaml` (standalone MCU reading from Home Assistant) over running LVGL directly on the primary YamBMS MCU to prevent CPU/RAM starvation.

## ESPHome YAML Conventions
- **Sub-Device Entity Grouping:** YamBMS relies on ESPHome's sub-device prefixing (`hostname`, `friendly_name`, `yambms_id`, `yambms_name`, `canbus_id`, `canbus_name`) to separate entities cleanly in Home Assistant. Do not alter entity naming templates unless explicitly requested.
- **Keep Changes Surgical:** Place custom switches, sensors, or overrides in `yambms_custom.yaml` or top-level `substitutions:` rather than editing core files inside `packages/yambms/`.
- **Remote vs. Local Package Sync:** When editing local packages under `packages/`, remember that `YamBMS_RP_*.yaml` files fetch from GitHub unless switched to local `!include` paths.
- **Line Endings:** Enforce LF (`\n`) line endings on all `.yaml` files (per `.gitattributes`).

## Agent Workflow & Context Efficiency
- **Targeted File Reads:** Never scan the entire `packages/` tree at once. Read only the user's active top-level YAML (`YamBMS_*.yaml`), `yambms_config.yaml`, `yambms_custom.yaml`, `YamBMS_TConnect_FogstarECO.yaml`,  and the specific referenced package files.
- **Validation Command:** After any YAML edit, run `esphome config <target_file>.yaml` (when `esphome` is available) to validate substitution resolution, `!include` paths, and component schemas.
- **Preserve Existing Structure:** Keep inline documentation comments, `vars:` blocks, and `substitutions:` ordering intact so diffs remain clean and easy to merge.
