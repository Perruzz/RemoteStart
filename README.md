# RemoteStart — Suzuki Swift ZC53S (EU)

[![CI Hygiene & Docs](https://github.com/Perruzz/RemoteStart/actions/workflows/ci.yml/badge.svg)](https://github.com/Perruzz/RemoteStart/actions/workflows/ci.yml)
[![Latest Release](https://img.shields.io/github/v/release/Perruzz/RemoteStart?include_prereleases)](https://github.com/Perruzz/RemoteStart/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Sistema end-to-end **sicuro, reversibile e controllato da app Android nativa (Kotlin)** per l'**avviamento e spegnimento da remoto** via **4G LTE** di una **Suzuki Swift (ZC53S / ZC83S, 2017–2019, mercato Italia/EU)** con motore **K12C 1.2 DualJet Mild Hybrid (SHVS)**, sistema **Keyless Push-to-Start (PTS)** e **cambio manuale a 5 marce**.

---

> [!CAUTION]
> ## Disclaimer di Sicurezza, Normativa Stradale e Polizza Assicurativa
>
> 1. **Pericolo Mortale — Monossido di Carbonio (CO):** è **SEVERAMENTE VIETATO** avviare il motore da remoto in garage chiusi, box privati, seminterrati o aree non ventilate. Utilizzare esclusivamente su **area privata scoperta** con certezza visiva o diretta dell'ambiente aperto.
> 2. **Cambio Manuale a 5 Marce:** l'avviamento in marcia è estremamente pericoloso. Il sistema adotta una **doppia barriera obbligatoria** (*StarLine Program Neutral / Reservation Mode* + **sensore fisico di folle** sulla leva del cambio). Nessun avviamento è consentito senza entrambi i consensi attivi.
> 3. **Normativa Italiana (Art. 157, comma 7-bis CdS):** è vietato mantenere il motore acceso durante la sosta su **suolo pubblico** per climatizzare l'abitacolo. Progetto destinato esclusivamente ad uso sperimentale/didattico e in area privata.
> 4. **Polizza Furto & Incendio (`BP-06` e 2ª Chiave):** molte polizze italiane richiedono la consegna di **tutte le chiavi originali** in caso di furto. L'inserimento della scheda della 2ª chiave (senza batteria) nel modulo `StarLine BP-06` può comportare contestazioni assicurative in caso di furto del veicolo: consulta il tuo assicuratore oppure fai programmare una **3ª chiave/transponder dedicata**, tenendo al sicuro entrambe le chiavi originali.
>
> Approfondimento completo: [docs/04-safety-and-legal.md](docs/04-safety-and-legal.md).

---

## Panoramica Architetturale

L'architettura adotta un **approccio ibrido professionale**: la gestione sicura di CAN-BUS, immobilizer, frizione, pulsante Start-Stop e *Reservation Mode* è affidata a una centralina automotive europea verificata (**StarLine E96 v2 BT ECO + BP-06**), interfacciata galvanicamente tramite optoisolatori al nostro controller **4G LTE (`LilyGO T-A7670E` ESP32)** e controllata da un'app **Android nativa in Kotlin**.

```mermaid
flowchart LR
    APP["App Android Kotlin<br/>(Jetpack Compose + Biometria)"] <-->|"MQTTS TLS 1.3<br/>HMAC-SHA256 + Hybrid Anti-Replay"| HIVEMQ["HiveMQ Cloud<br/>Serverless"]
    HIVEMQ <-->|"4G LTE Cat-1 (B3/B20)<br/>Wake-on-RI"| ESP["LilyGO T-A7670E<br/>(ESP32 + A7670E)<br/>Cutoff 12.1V"]
    ESP <-->|"Optoisolatori PC817<br/>+ Sensore Folle Fisico"| SL["StarLine E96 v2 BT ECO<br/>+ BP-06 + RMD-5M"]
    SL <-->|"2CAN+4LIN + PTS"| CAR["Suzuki Swift ZC53S<br/>1.2 SHVS Manuale"]
```

---

## Caratteristiche Chiave

- **Sicurezza Cambio Manuale a Doppia Barriera:** *Program Neutral* (StarLine) + sensore magnetico fisico sulla leva del cambio (`SENS_NEUTRAL_PHYS`, con opzione di interblocco hardware in serie su `CMD_START`).
- **Gestione Conservativa Batteria 12V SHVS (36–45 Ah):**
  - Campionamento reale su `GPIO 36` con partitore protetto da diodo Schottky e TVS `SMBJ18A`.
  - Avviso giallo sotto `12.40 V`, **Cutoff Critico automatico sotto `12.10 V`** (spegne rail modem `GPIO 12 = LOW` + Deep Sleep `< 0.5 mA`), ripristino con isteresi solo a **`>= 12.50 V`**.
  - Standby reattivo tramite sleep modem (`AT+CSCLK=1`) + **Wake-on-RI (`GPIO 33`)** + eventuale fascia Eco notturna.
- **Sicurezza End-to-End & Anti-Replay Ibrido:**
  - Broker **HiveMQ Cloud** con TLS 1.3 obbligatorio (porta `8883`) e ACL per client.
  - Firma **HMAC-SHA256** su ogni pacchetto + **challenge one-time a 128 bit** per `START` (zero dipendenza critica dal clock al boot) + **UUIDv4 `req_id`** + sincronizzazione NITZ/NTP per garantire che **Emergency STOP** funzioni sempre.
- **App Android Nativa (`Kotlin` + `Jetpack Compose` + `Material 3`):**
  - Autenticazione `BiometricPrompt`, chiave cifrata in **Android Keystore**, *Slide-to-Start* anti-errore, dashboard stato/volt/segnale in tempo reale ed Emergency STOP immediato.
- **SIM IoT per Privati in Italia (senza P.IVA):** supporto verificato per **ThingsMobile** (< 1 €/mese a consumo), **CoopVoce ConMe Casa** e **Iliad Domotica**.

---

## Struttura del Repository & Documentazione

```text
RemoteStart/
├── .github/workflows/       # CI (igiene segreti, validazione CSV/docs, build M2/M3) & Release automatiche
├── docs/                    # Documentazione ingegneristica completa
│   ├── 01-architecture.md   # Architettura end-to-end, protocollo HMAC/challenge, cutoff 12.1V
│   ├── 02-bom.md            # Lista della spesa (BOM) verificata IT/EU + confronto SIM senza P.IVA
│   ├── 03-wiring-and-pinout.md # Pinout verificato LilyGO T-A7670E, protezioni, verifiche multimetro
│   ├── 04-safety-and-legal.md  # Sicurezza manuale, CO, Art. 157 CdS, nota assicurazione 2a chiave
│   └── 05-bench-test-plan.md   # Piano di test al banco completo (10 casi di test obbligatori)
├── hardware/
│   ├── schematics/
│   │   ├── system-wiring.md # Schemi elettrici veicolo e banco di simulazione
│   │   └── pinout-matrix.csv# Tabella pinout machine-readable
│   └── starline/
│       └── flexible-logic-spec.md # Specifica programmazione StarLine Master (E96 v2 + BP-06)
├── firmware/                # [M2] Firmware PlatformIO ESP32 (con include/secrets.h.example)
├── android-app/             # [M3] App Android Kotlin + Compose (con local.properties.example)
├── CHANGELOG.md
└── LICENSE
```

---

## Roadmap per Milestone

| Milestone | Versione | Stato | Contenuto Principale |
|---|---|---|---|
| **M1** | `v0.1.0` | **Completata** | Architettura EU verificata, BOM Italia/EU, pinout/schemi, safety/legal, monorepo + CI/Release |
| **M2** | `v0.2.0` | *Prossima* | Firmware PlatformIO `T-A7670E` (MQTTS, HMAC, Wake-on-RI, cutoff 12.1V) + Test al banco (10 casi) |
| **M3** | `v0.3.0` | Pianificata | App Android Kotlin (`Compose` + `BiometricPrompt` + Keystore) + APK automatico + test E2E su banco |
| **M4** | `v0.4.0` | Pianificata | Programmazione *StarLine Master*, verifiche al multimetro e installazione reversibile su Swift |
| **M5** | `v1.0.0` | Pianificata | Misura reale assorbimenti 12V, stress test, audit sicurezza repo e release finale |

---

## Sicurezza Configurazione Locale (Per Fork e Contributori)

Questo repository è **pubblico**. Non inserire mai chiavi, token, keystore, IMEI o numeri SIM nei commit:

1. **Firmware:** copia `firmware/include/secrets.h.example` in `firmware/include/secrets.h` (ignorato da `.gitignore`).
2. **Android:** copia `android-app/local.properties.example` in `android-app/local.properties` (ignorato da `.gitignore`).
3. **Firma Release APK (da M3):** usa esclusivamente i **GitHub Secrets** del repository.
