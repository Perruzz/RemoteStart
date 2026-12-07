# App Android Nativa — Kotlin + Jetpack Compose (`Milestone 3`)

Questa directory ospiterà l'app Android nativa sviluppata in **Kotlin** con **Jetpack Compose**, **Material 3** e architettura **MVVM / Clean Architecture**.

> **Stato attuale (M1 - `v0.1.0`):** Scheletro e template configurazione predisposti. Lo sviluppo dell'app e la compilazione automatica dell'APK in GitHub Actions fanno parte della **Milestone 3 (`v0.3.0`)**.

## Funzionalità previste in M3

- **Sicurezza & Autenticazione:**
  - Sblocco obbligatorio tramite **`BiometricPrompt`** prima di abilitare i comandi critici.
  - Chiave `HMAC-SHA256` cifrata localmente tramite **Android Keystore**.
  - **Slide-to-Start** anti-avvio accidentale + pulsante immediato **Emergency STOP**.
- **Dashboard in tempo reale:**
  - Stato motore (`Spento`, `Avviamento...`, `Acceso`), timer residuo accensione.
  - Badge espliciti di sicurezza: stato **Reservation Mode (StarLine)** e stato **Folle Fisica**.
  - Telemetria batteria **12V** con avviso giallo (`12.1V–12.39V`) e blocco rosso (`< 12.1V`).
  - Qualità segnale 4G LTE (`CSQ`/`RSSI`), stato porte/cofano e ultimo heartbeat.
- **Comunicazione sicura:**
  - Client **MQTTS (TLS 1.3)** verso HiveMQ Cloud con utente dedicato `android-app`.
  - Protocollo ibrido anti-replay (`challenge` + `req_id` + `ts`).

## Configurazione locale

1. Copia `local.properties.example` in `local.properties` e imposta `sdk.dir`.
2. Le credenziali broker/PSK saranno inseribili direttamente da UI sicura nell'app (salvate in `EncryptedSharedPreferences` / Android Keystore), evitando qualsiasi hardcoding nel codice sorgente pubblico.
