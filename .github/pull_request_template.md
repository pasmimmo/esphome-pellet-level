## 📋 Description

Briefly describe the changes introduced by this Pull Request.

---

## ✅ Checklist & Parity Verification

- [ ] Changes in `packages/*.yaml` and `d1-livello-pellet.yaml` were synced via `python scripts/sync_standalone.py`
- [ ] `python scripts/sync_standalone.py --check` exits with code 0
- [ ] `yamllint -c .yamllint.yml .` passes with zero errors
- [ ] `esphome config d1-livello-pellet.yaml` and `esphome config d1-livello-pellet_standalone.yaml` produce identical output
- [ ] `esphome compile d1-livello-pellet.yaml` succeeds cleanly
- [ ] No private credentials (`secrets.yaml`) are included in the commit
- [ ] Documentation (`README.md`, `docs/`) has been updated if applicable

