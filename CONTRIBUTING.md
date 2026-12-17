# Contributing to D1 Pellet Level Monitor

Thank you for your interest in contributing to **D1 Pellet Level Monitor**!

---

## 🛠️ Dual-Configuration Architecture Rule

This repository maintains two synchronized configuration formats:
1. **Modular Configuration**: `d1-livello-pellet.yaml` + `packages/*.yaml`
2. **Standalone Monolithic Configuration**: `d1-livello-pellet_standalone.yaml`

> [!IMPORTANT]
> **Single Source of Truth & Parity Requirement:** Edit `d1-livello-pellet.yaml` and `packages/*.yaml` as the source of truth, then regenerate `d1-livello-pellet_standalone.yaml` using `python scripts/sync_standalone.py`. Do **not** edit `d1-livello-pellet_standalone.yaml` by hand.

---

## 🧪 Local Validation Before Submitting a PR

1. Copy `secrets.yaml.example` to `secrets.yaml`.
2. Regenerate and verify standalone parity:
   ```bash
   python scripts/sync_standalone.py
   python scripts/sync_standalone.py --check
   ```
3. Lint all YAML files:
   ```bash
   yamllint -c .yamllint.yml .
   ```
4. Validate and compile both ESPHome configurations:
   ```bash
   esphome config d1-livello-pellet.yaml
   esphome config d1-livello-pellet_standalone.yaml
   esphome compile d1-livello-pellet.yaml
   ```

---

## 📝 Commit Message Conventions

We follow [Conventional Commits](https://www.conventionalcommits.org/):
* `feat:` new sensor, filter, or Home Assistant capability
* `fix:` bug fix in lambda math, I2C config, or automation
* `docs:` documentation or ADR updates
* `ci:` GitHub Actions or linting adjustments

