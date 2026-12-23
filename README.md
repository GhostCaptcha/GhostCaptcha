# Mirko Stevic & Antonio Tinelli

Security researchers — **Divergence Team**.

- **Mirko Stevic** — [@GhostCaptcha](https://github.com/GhostCaptcha)
- **Antonio Tinelli**
- Team & maintained advisories/CVEs: [GhostCaptcha/DivergenceTeam](https://github.com/GhostCaptcha/DivergenceTeam)

## Advisories & CVEs

See the maintained table in [DivergenceTeam/README.md](https://github.com/GhostCaptcha/DivergenceTeam#advisories--cves).

Current highlights:

- **quickzip** — Zip Slip path traversal in `extract_archive()` — [GHSA-frr4-4vqg-hwf3](https://github.com/GhostCaptcha/quickzip/security/advisories/GHSA-frr4-4vqg-hwf3) (CVE pending)
- **CodaLab Worksheets** — `un_tar_directory()` containment check bypass — [issue #4611](https://github.com/codalab/codalab-worksheets/issues/4611)
- **Memorious** — `extract_tar()` path traversal via nested `..` — [issue #239](https://github.com/alephdata/memorious/issues/239)
- **signac** — tar path traversal in `import_into_project()` on Python < 3.12 — [GHSA-3f4c-crwp-9x84](https://github.com/glotzerlab/signac/security/advisories/GHSA-3f4c-crwp-9x84) (private report, triage)
- **RTKBase** — update archive upload → root code execution / tar path traversal (critical 9.8) — [GHSA-vw73-g34q-r74c](https://github.com/Stefal/rtkbase/security/advisories/GHSA-vw73-g34q-r74c) (private report, triage)
- **nbviewer** — GitHub/Gist provider API path traversal leaking private repos/secret gists (High 7.5) — [GHSA-rpwj-4r77-2q7j](https://github.com/jupyter/nbviewer/security/advisories/GHSA-rpwj-4r77-2q7j) (private report, triage)
- **BunkerWeb** — unauthenticated admin creation via public `/setup` wizard on Quickstart deployments (High 8.1; first-visitor-wins bootstrap) — [GHSA-qr42-q7q4-xg85](https://github.com/bunkerity/bunkerweb/security/advisories/GHSA-qr42-q7q4-xg85) (private report, triage)
- **openwrt/asu** — unauthenticated repository allow-list bypass via dot-segments → build-container code execution (critical 9.8) — [GHSA-8gj7-2xfj-rg89](https://github.com/openwrt/asu/security/advisories/GHSA-8gj7-2xfj-rg89) (private report, triage)
- **BentoML** — unauth SSRF bypass of CVE-2025-54381 fix via CGNAT 100.64.0.0/10 (critical 9.9) — [GHSA-23wp-jcw4-m9qc](https://github.com/bentoml/BentoML/security/advisories/GHSA-23wp-jcw4-m9qc) (private report, triage)

Reported with **Antonio Tinelli** and **Divergence Team**.
