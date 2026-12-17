# Architecture Decision Records (ADR)

This document records the key architectural and engineering decisions implemented in the **D1 Pellet Level Monitor** firmware (`Wemos D1 Mini ESP8266 + VL53L0X ToF`), detailing physical constraints, signal processing mathematics, and hardware reliability trade-offs.

---

## Index of Architecture Decisions

* [ADR-01: Dual-Stage Median + SMA Filter Pipeline for Sawdust Rejection](#adr-01-dual-stage-median--sma-filter-pipeline-for-sawdust-rejection)
* [ADR-02: Optical Time-of-Flight (VL53L0X) vs Ultrasonic Ranging (HC-SR04)](#adr-02-optical-time-of-flight-vl53l0x-vs-ultrasonic-ranging-hc-sr04)
* [ADR-03: I2C Bus Frequency Locked at 100 kHz for Stove EMI Immunity](#adr-03-i2c-bus-frequency-locked-at-100-khz-for-stove-emi-immunity)
* [ADR-04: Flash-Persisted Runtime Calibration vs Hardcoded Lambda Constants](#adr-04-flash-persisted-runtime-calibration-vs-hardcoded-lambda-constants)
* [ADR-05: Event-Driven Status, Hysteresis & Pre-Filter Optical Fault Detection](#adr-05-event-driven-status-hysteresis--pre-filter-optical-fault-detection)
* [ADR-06: Automated Dual-File Synchronization & Safe Mode Recovery](#adr-06-automated-dual-file-synchronization--safe-mode-recovery)

---

## ADR-01: Dual-Stage Median + SMA Filter Pipeline for Sawdust Rejection

### Status
**Accepted** (Implemented in `packages/pellet_sensor.yaml` & `d1-livello-pellet_standalone.yaml`)

### Context
Inside a pellet stove hopper, two distinct physical disturbances affect optical distance measurements:
1. **Impulse Noise (Airborne Sawdust):** Pouring a $15\text{ kg}$ bag of pellets generates a temporary cloud of suspended wood dust particles passing directly in front of the $940\text{ nm}$ laser aperture, causing sudden single-sample short-distance spikes (e.g., $d = 0.035\text{ m}$ instead of $0.180\text{ m}$).
2. **Surface Ripple (Funnel Depletion):** As the auger screw rotates intermittently, pellets slide down the hopper walls in small avalanches, causing $\pm 5\text{ mm}$ surface jitter.

### Mathematical Problem with Single-Stage Moving Average
The original firmware used only a 10-sample `sliding_window_moving_average` ($\text{SMA}_{10}$):
$$\bar{d}_k = \frac{1}{N} \sum_{i=0}^{N-1} d_{k-i}$$
Because the arithmetic mean has an **outlier breakdown point of $0\%$**, a single sawdust reflection spike of $\Delta d = -0.10\text{ m}$ corrupts the output by $10\%$ for the next $10 \times 30\text{s} = 5\text{ minutes}$!

### Decision
Implement a **two-stage cascaded digital filter**:
1. **Stage 1 — Non-Linear Median Filter ($W_m = 5$, breakdown point $50\%$):**
   $$y_k = \text{median}(d_k, d_{k-1}, d_{k-2}, d_{k-3}, d_{k-4})$$
   Any 1 or 2 consecutive dust-cloud outliers within a 5-sample window are **100% discarded** with zero amplitude distortion.
2. **Stage 2 — Linear Sliding Window Moving Average ($W_a = 6$):**
   $$\hat{d}_k = \frac{1}{6} \sum_{i=0}^{5} y_{k-i}$$
   Smooths the legitimate millimeter-scale surface avalanches of the pellet cone.

### Consequences
* **Positive:** Complete immunity to transient dust spikes during hopper refills; rock-steady percentage gauge in Home Assistant.
* **Negative:** Step changes (such as refilling the tank) settle smoothly over $3\text{--}4$ normal cycles ($90\text{--}120\text{ s}$), which is bypassed immediately in $\approx 1.6\text{ s}$ by pressing `Measure Pellet Level Now` (triggers `burst_measure_pellet`, running 8 samples at $200\text{ ms}$ intervals).

---

## ADR-02: Optical Time-of-Flight (VL53L0X) vs Ultrasonic Ranging (HC-SR04)

### Status
**Accepted** (Hardware Architecture Baseline)

### Context
Hopper level sensing inside compact domestic pellet stoves ($20\text{ cm} \times 30\text{ cm}$ cross-section with sloped sheet-metal walls) can be approached using ultrasonic transducers (`HC-SR04` / `JSN-SR04T`) or optical Time-of-Flight (`VL53L0X`).

### Technical Comparison

| Parameter | Ultrasonic (`HC-SR04`) | Optical ToF (`VL53L0X`) - **Selected** |
| :--- | :--- | :--- |
| **Sensing Cone (FoV)** | Wide ($30^\circ\text{--}60^\circ$ acoustic lobe) | Narrow ($25^\circ$ optical cone) |
| **Granular Absorption** | Wood pellets scatter/absorb $40\text{ kHz}$ sound waves | $940\text{ nm}$ photons measure time-of-flight regardless of surface angle |
| **Temperature Drift** | Speed of sound varies by $v \approx 331.3 + 0.606 \cdot T_c$ ($\approx 5\%$ error from $20^\circ\text{C}$ to $50^\circ\text{C}$) | Speed of light $c$ is invariant to stove hopper air temperature |
| **Wall False Echoes** | High risk of side-wall multipathing | Zero side-wall echo when mounted $\ge 5\text{ cm}$ from walls |

### Consequences
* **Positive:** Millimeter-level accuracy across temperature swings ($15^\circ\text{C}\text{--}55^\circ\text{C}$) without needing a temperature compensation thermistor.
* **Negative:** Optical lens must be wiped clean of fine sawdust buildup every $1\text{--}2$ months (monitored by the Home Assistant lens maintenance automation).

---

## ADR-03: I2C Bus Frequency Locked at 100 kHz for Stove EMI Immunity

### Status
**Accepted** (Implemented in `packages/pellet_sensor.yaml`)

### Context
A pellet stove contains inductive $230\text{V AC}$ loads (auger gearmotor, combustion exhaust fan, room convection blower, and $300\text{W}$ resistive igniter). Switching these loads generates common-mode electromagnetic interference (EMI) along internal sensor harnesses.

### Analysis
On the ESP8266 (software bit-banged I2C implementation):
* Running at **Fast Mode ($400\text{ kHz}$)** reduces clock high time ($T_{\text{HIGH}} \approx 0.6\,\mu\text{s}$), making the open-drain `SDA`/`SCL` lines sensitive to capacitive cable loading ($C_{\text{bus}}$) and inductive noise spikes.
* Running at the ESPHome default **$50\text{ kHz}$** doubles software bit-bang CPU blocking duration compared to $100\text{ kHz}$ without adding meaningful noise margin on short ($20\text{--}50\text{ cm}$) internal enclosure harnesses.
* At **Standard Mode ($100\text{ kHz}$)**:
$$T_{\text{HIGH}} \approx 4.0\,\mu\text{s}, \quad T_{\text{LOW}} \approx 4.7\,\mu\text{s}$$
* Additionally, ESPHome's default I2C bus timeout on ESP8266 is **$1\text{ s}$**: setting an explicit **`timeout: 100ms`** (with `id: i2c_bus` bound via `i2c_id: i2c_bus`) prevents main-loop stalls or watchdog pressure if an EMI transient glitches clock stretching, while `scan: false` eliminates 127 unnecessary address probes at boot.
* On **ESPHome 2026.12+**, built-in I2C register writes no longer allocate on the heap and ESP8266 bus recovery stops recovery clock pulses immediately once `SDA` releases, further reducing fragmentation and transient stalls.

### Consequences
* **Positive:** Optimal balance of noise margin and low CPU bit-bang duration over $20\text{--}50\text{ cm}$ stove cables; bounded $100\text{ ms}$ failure recovery without heap fragmentation.
* **Negative:** Negligible ($< 2\text{ ms}$ difference per 30-second measurement cycle).

---

## ADR-04: Flash-Persisted Runtime Calibration vs Hardcoded Lambda Constants

### Status
**Accepted** (Implemented in `packages/core.yaml` & `packages/pellet_sensor.yaml`)

### Context
Previously, `MIN_DIST` ($0.100\text{ m}$) and `MAX_DIST` ($0.202\text{ m}$) were hardcoded as `const float` values inside the C++ lambda expression. Adjusting calibration after moving the sensor or changing the mounting bracket required editing YAML, recompiling the C++ firmware, and flashing OTA.

### Decision
Expose 4 configuration `number` entities (`cal_min_distance`, `cal_max_distance`, `cal_tank_capacity_kg`, `cal_low_threshold_pct`) with `restore_value: true` backed by `esp8266: restore_from_flash: true`.

### Consequences
* **Positive:** Zero-compile live calibration directly from the Home Assistant UI; instant recalculation of both `%` and `kg` via `on_value` triggers; reusable across any pellet stove model without touching code.
* **Negative:** Flash write wear is only incurred when the user manually changes a calibration slider (negligible over device lifetime).

---

## ADR-05: Event-Driven Status, Hysteresis & Pre-Filter Optical Fault Detection

### Status
**Accepted** (Implemented in `packages/pellet_sensor.yaml`)

### Context
Three edge cases existed in the v1.0.0 telemetry pipeline:
1. A template `binary_sensor` with a `lambda:` evaluates on every `loop()` tick ($\approx 16\text{ ms}$) even though the underlying ToF measurement updates every $30\text{ s}$.
2. Evaluating `level <= threshold` without hysteresis can cause reserve alert flapping when pellet surface ripples cross the exact threshold percentage.
3. Applying `- filter_out: nan` before `on_value` silently drops consecutive `NaN` readings when the `VL53L0X` lens becomes coated in sawdust, freezing `pellet_distance` on its last valid value instead of alerting Home Assistant.

### Decision
1. Remove the polling `lambda:` from `pellet_low_reserve` and `pellet_hopper_status`, centralizing updates in `script: update_pellet_status` triggered exclusively on `pellet_level`, `cal_min_distance`, `cal_max_distance`, `cal_low_threshold_pct`, and fault-state changes.
2. Apply a configurable hysteresis band (`reserve_hysteresis_pct: 2.0%`): once in reserve, the alert clears only when `level > threshold + 2.0%`.
3. Inspect pre-filter readings in `on_raw_value` using `globals: tof_nan_streak`; after `tof_fault_threshold` ($10$) consecutive `NaN` readings, raise `binary_sensor: optical_sensor_fault` and set `Hopper Status` to `"Sensor Fault"` (and `"Calibration Error"` when `max_d <= min_d`).

### Consequences
* **Positive:** Eliminates wasted `loop()` evaluations on the ESP8266, prevents reserve notification spam, and reliably detects obscured lenses or I2C bus stalls without triggering false low-pellet alarms.
* **Negative:** None; state transitions remain instantaneous whenever a distance sample or calibration slider changes.

---

## ADR-06: Automated Dual-File Synchronization & Safe Mode Recovery

### Status
**Accepted** (Implemented in `scripts/sync_standalone.py`, `packages/core.yaml`, and `.github/workflows/ci.yml`)

### Context
Maintaining both a modular `packages/` structure and a single-file `d1-livello-pellet_standalone.yaml` manually risks subtle drift between the two files. Additionally, the ESP8266 is sealed inside an IP55 junction box inside the stove hopper, making physical USB reflashing inconvenient if an experimental firmware change fails to connect cleanly.

### Decision
1. Make `d1-livello-pellet.yaml` + `packages/*.yaml` the single source of truth and generate `d1-livello-pellet_standalone.yaml` deterministically via `scripts/sync_standalone.py`, enforced by `--check` and semantic `esphome config` diffing in CI.
2. Enable `safe_mode:` explicitly in `packages/core.yaml` alongside a `Restart (Safe Mode)` diagnostic button in `packages/diagnostics.yaml`, while preserving unencrypted `api:` and passwordless `ota:` for zero-friction upgrades on existing flashed hardware.

### Consequences
* **Positive:** Zero manual parity drift between modular and standalone configurations, full C++ lambda compilation verification in CI, and remote Safe Mode OTA recovery without opening the IP55 enclosure.
* **Negative:** Contributors edit `packages/*.yaml` and run `python scripts/sync_standalone.py` instead of editing `d1-livello-pellet_standalone.yaml` directly.

