# Changelog

Tutte le modifiche rilevanti del progetto **RemoteStart** sono documentate in questo file secondo il formato [Keep a Changelog](https://keepachangelog.com/it/1.1.0/) e il [Semantic Versioning](https://semver.org/lang/it/).

## [0.1.0] - 2026-12-07

### Added (Milestone 1 — Architettura, BOM, Schemi & Setup Monorepo)
- Inizializzazione monorepo pubblico `Perruzz/RemoteStart` con struttura modulare (`/docs`, `/hardware`, `/firmware`, `/android-app`, `.github/workflows`) e licenza MIT.
- Baseline di sicurezza anti-leak: `.gitignore` blindato per segreti, certificati, IMEI, keystore e file template `firmware/include/secrets.h.example` e `android-app/local.properties.example`.
- **`docs/01-architecture.md`**: architettura completa per Suzuki Swift ZC53S EU (2017–2019, K12C SHVS, Keyless PTS, cambio manuale 5M) con StarLine `E96 v2 BT ECO` + `BP-06`, protocollo MQTTS TLS 1.3 + `HMAC-SHA256` + anti-replay ibrido (`challenge` + `req_id` + `ts`), e gestione batteria conservativa (cutoff `< 12.1V`, isteresi `>= 12.5V`, Wake-on-RI).
- **`docs/02-bom.md`**: BOM verificata per Italia/EU (StarLine Alarm Italia/SectorCam, LilyGO T-A7670E variante EU, Pololu D24V22F5, fusibili Add-a-Circuit Standard Mini ATM verificati per ZC53S, confronto SIM IoT senza P.IVA ThingsMobile vs CoopVoce ConMe vs Iliad Domotica).
- **`docs/03-wiring-and-pinout.md`** & **`hardware/schematics/*`**: mappa pinout verificata `T-A7670E` (inclusi pin riservati PCB), stadio protezione transienti automotive, isolamento opto PC817, sensore fisico folle e tabella verifiche al multimetro.
- **`docs/04-safety-and-legal.md`**: doppia barriera cambio manuale, avvertenza critica Monossido di Carbonio (CO), Art. 157 CdS e nota assicurativa Furto & Incendio relativa alla 2ª chiave nel `BP-06`.
- **`docs/05-bench-test-plan.md`** & **`hardware/starline/flexible-logic-spec.md`**: matrice dei 10 test al banco obbligatori e specifica *Flexible Logic* per *StarLine Master*.
- Workflow GitHub Actions `.github/workflows/ci.yml` (verifica igiene segreti, esistenza docs e validità CSV) e `.github/workflows/release.yml` (rilascio automatico su tag `v*.*.*`).
