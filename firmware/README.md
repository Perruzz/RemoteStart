# Firmware ESP32 — LilyGO T-A7670E (`Milestone 2`)

Questa directory ospiterà il firmware PlatformIO per la scheda **LilyGO T-A7670E** (ESP32 + modem 4G LTE Cat-1 EU `SIMCom A7670E`).

> **Stato attuale (M1 - `v0.1.0`):** Scheletro e template segreti predisposti. Lo sviluppo completo del firmware e il test al banco fanno parte della **Milestone 2 (`v0.2.0`)**.

## Funzionalità previste in M2

- Connessione **4G LTE Cat-1** e **MQTTS (TLS 1.3, porta 8883)** verso HiveMQ Cloud Serverless.
- Verifica firma **HMAC-SHA256** e protezione anti-replay ibrida (`challenge` one-time + `req_id` UUIDv4 + `ts` NITZ/NTP).
- Gestione energetica conservativa per batteria Suzuki Swift SHVS (36–45 Ah):
  - Sleep modem (`AT+CSCLK=1`, `DTR GPIO 25`) + **Wake-on-RI (`GPIO 33`)**.
  - Soglia di cutoff automatico a **`< 12.1V`** (sostenuta per 30 s) con isteresi di ripristino **`>= 12.5V`**.
- Doppio controllo sicurezza cambio manuale (`STAT_READY_MODE` da StarLine + `SENS_NEUTRAL_PHYS` da sensore Hall/Reed).
- Modalità dedicata **Bench Test** per validare tutte le logiche su breadboard prima dell'installazione in auto.

## Configurazione locale dei segreti

1. Copia il file template:
   ```bash
   cp include/secrets.h.example include/secrets.h
   ```
2. Inserisci APN SIM, credenziali HiveMQ Cloud (`swift-esp32`), chiave `HMAC_PSK_HEX` generata con `openssl rand -hex 32` e certificato Root CA.
3. Verifica con `git status` che `firmware/include/secrets.h` **non** appaia mai tra i file tracciabili.

## Documentazione correlata

- [Architettura End-to-End](../docs/01-architecture.md)
- [Pinout Verificato e Cablaggio](../docs/03-wiring-and-pinout.md)
- [Piano di Test al Banco](../docs/05-bench-test-plan.md)
