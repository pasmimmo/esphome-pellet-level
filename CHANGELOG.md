# Changelog

All notable changes to **D1 Pellet Level Monitor** (`Wemos D1 Mini ESP8266 + VL53L0X ToF`) are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.1.0] - 2026-12-17

### Added
- **Event-Driven Status Evaluation & Hysteresis (`packages/pellet_sensor.yaml`)**:
  - Added `script: update_pellet_status` (`mode: restart`) to update both `Low Pellet Reserve` (`pellet_low_reserve`) and `Hopper Status` (`pellet_hopper_status`) exclusively on value/calibration/fault changes, publishing only when states actually change.
  - Added configurable `reserve_hysteresis_pct: "2.0"` substitution (`%`) to prevent alert flapping near the low-reserve threshold.
- **Pre-Filter Optical Fault Detection (`packages/pellet_sensor.yaml`)**:
  - Added `globals: tof_nan_streak` and `on_raw_value` trigger on `pellet_distance` to count consecutive pre-filter `NaN` samples.
  - Added diagnostic `binary_sensor: optical_sensor_fault` (`Optical Sensor Fault`) triggered after `tof_fault_threshold: "10"` consecutive `NaN` readings (~5 minutes at 30 s polling).
  - Added explicit `"Sensor Fault"` and `"Calibration Error"` states to `Hopper Status`.
- **Post-Refill Burst Sampling (`packages/pellet_sensor.yaml`)**:
  - Added `script: burst_measure_pellet` (`mode: single`, 8 readings spaced by `200ms`, ~1.6 s total) triggered by `Measure Pellet Level Now` so `median(5)` + `SMA(6)` converge immediately after refilling.
- **One-Click Live Calibration Buttons (`packages/pellet_sensor.yaml`)**:
  - Added `Set Current as Full (100%)` (`calibrate_full_button`) and `Set Current as Empty (0%)` (`calibrate_empty_button`) with distance range and `min < max` validation.
- **Safe Mode Remote Recovery (`packages/core.yaml`, `packages/diagnostics.yaml`)**:
  - Added explicit `safe_mode:` configuration (`num_attempts: 10`, `reboot_timeout: 5min`).
  - Added `Restart (Safe Mode)` diagnostic button (`safe_mode_button`) for remote OTA recovery inside the sealed IP55 enclosure.
- **Automated Dual-File Sync & CI Firmware Compilation (`scripts/sync_standalone.py`, `.github/workflows/ci.yml`)**:
  - Added `scripts/sync_standalone.py` (`--check` supported) to deterministically generate and verify `d1-livello-pellet_standalone.yaml` from `d1-livello-pellet.yaml` and `packages/*.yaml`.
  - Added semantic `esphome config` diffing and a `compile` job (`esphome compile d1-livello-pellet.yaml` with PlatformIO cache) in GitHub Actions CI.
- **Architecture Decision Records (`docs/ARCHITECTURE_DECISIONS.md`)**:
  - Added **ADR-05** (Event-Driven Status, Hysteresis & Pre-Filter Optical Fault Detection) and **ADR-06** (Automated Dual-File Synchronization & Safe Mode Recovery).

### Changed
- **Firmware Metadata & ESPHome 2026.12+ Baseline (`packages/core.yaml`)**:
  - Raised `esphome.min_version` to `2026.12.0` (gaining native ESP8266 `.rodata` RAM savings, leaner builds, heapless built-in I²C register writes, and improved ESP8266 I²C bus recovery) and added `esphome.project` (`name: "pasmimmo.d1-pellet-level"`, `version: "1.1.0"`), while keeping `api:` unencrypted and `ota: - platform: esphome` passwordless.
- **I²C Bus & VL53L0X Optimization (`packages/pellet_sensor.yaml`)**:
  - Assigned explicit `id: i2c_bus`, bounded bus `timeout: 100ms` (overriding ESP8266's `1s` default to avoid main-loop stalls on stove EMI glitches), and bound `pellet_distance` explicitly with `i2c_id: i2c_bus`, `address: 0x29`, and `timeout: 200ms`.
- **Package Decoupling (`packages/diagnostics.yaml`, `packages/pellet_sensor.yaml`)**:
  - Moved `force_measure_button` (`Measure Pellet Level Now`) from `packages/diagnostics.yaml` into `packages/pellet_sensor.yaml` to eliminate cross-package coupling to `pellet_distance`.
  - Removed unused `friendly_name` substitution from `packages/pellet_sensor.yaml`.
- **Home Assistant Automations (`examples/home-assistant/automations.yaml`)**:
  - Migrated all automations to modern Home Assistant 2026.12+ syntax (`triggers:`, `conditions:`, `actions:`, `mode: single`).
- **CI Tooling (`requirements-ci.txt`, `.github/workflows/ci.yml`)**:
  - Upgraded CI Python runtime to `3.12` and `esphome>=2026.12.0`.

### Fixed
- Eliminated unnecessary ~16 ms `loop()` polling on `binary_sensor: pellet_low_reserve` by switching from a `lambda:` expression to event-driven `publish_state()`.
- Fixed `Measure Pellet Level Now` only triggering a single sample, which left `median(5)` + `SMA(6)` slow to reflect refills.
- Fixed `- filter_out: nan` silently hiding prolonged lens dust buildup or I2C timeouts.
- Fixed `examples/home-assistant/dashboard_card.yaml` invalid `text_sensor.*` domain (`sensor.hopper_status_d1_livello_pellet`) and updated all entity IDs across `dashboard_card.yaml`, `automations.yaml`, and `wiki/Home-Assistant-Integration.md` to `<entity>_d1_livello_pellet`.
- Fixed `pellet_refill_detected` condition failing on SMA-smoothed refill steps (added valid numeric `from_state` check + 2-hour `last_triggered` cooldown), fixed night-time push notifications being blocked by the daytime TTS time condition, and switched TTS entity to `tts.google_translate_it`.
- Removed duplicated sections in `TODO.md` and fixed the broken uppercase `#adr-03-i2c-...` anchor in `docs/ARCHITECTURE_DECISIONS.md`.

---

## [1.0.0] - 2026-10-25

### Added
- Initial release of **D1 Pellet Level Monitor** for Wemos D1 Mini (`ESP8266`) + `VL53L0X` ToF sensor.
- Dual-file architecture: modular `d1-livello-pellet.yaml` + `packages/*.yaml` and monolithic `d1-livello-pellet_standalone.yaml`.
- Dual-stage anti-dust filter pipeline (`filter_out: nan` → `median(5)` → `sliding_window_moving_average(6)`).
- Flash-persisted live Home Assistant calibration (`Full Tank Distance`, `Empty Tank Distance`, `Tank Capacity`, `Low Pellet Alert Threshold`).
- Remaining weight estimation (`kg`), `Low Pellet Reserve` binary sensor, `Hopper Status` text sensor, diagnostics, Home Assistant examples, hardware guide, ADRs (`ADR-01` to `ADR-04`), wiki, and CI validation.
