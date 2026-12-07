# 05 — Piano di Test al Banco (Bench Test Plan)

> [!IMPORTANT]
> **REGOLA D'ORO:** Nessun filo tocca la Suzuki Swift finché **tutti i 10 test al banco** di questo documento non risultano **PASS** al 100% con LED, pulsanti e alimentatore variabile sulla scrivania (Milestone 2 e 3).

---

## 1. Allestimento Banco di Simulazione

Sul banco utilizzeremo il `LilyGO T-A7670E` alimentato dal `Pololu D24V22F5` + stadio di protezione (`SS34` + `SMBJ18A`), collegato a una breadboard con:

| Componente sul Banco | Pin ESP32 | Simula nel Veicolo |
|---|---|---|
| **LED Verde + `330 Ω`** | `GPIO 18` (`CMD_START`) | Impulso 500 ms verso StarLine Start Input (si accende solo a comando valido!) |
| **LED Rosso + `330 Ω`** | `GPIO 19` (`CMD_STOP`) | Impulso 500 ms verso StarLine Stop Input (spegnimento) |
| **LED Blu + `330 Ω`** | `GPIO 21` (`LED_STATUS`) | Heartbeat sistema / stato connessione / codice errore |
| **Switch 1 (verso GND)** | `GPIO 39` (`STAT_READY_MODE`) | Stato StarLine *Program Neutral* (`CHIUSO` = Ready, `APERTO` = Non pronto) |
| **Switch 2 (verso GND)** | `GPIO 23` (`SENS_NEUTRAL_PHYS`) | Sensore fisico leva in Folle (`CHIUSO` = Folle, `APERTO` = Marcia inserita) |
| **Switch 3 (verso GND)** | `GPIO 34` (`STAT_ENGINE_RUN`) | Feedback StarLine Motore Acceso (`CHIUSO` = Acceso, `APERTO` = Spento) |
| **Pulsante / Switch 4 (verso GND)** | `GPIO 32` (`STAT_SECURITY_ALERT`) | Allarme / Porta / Cofano aperto (`CHIUSO` = Allarme/Aperto) |
| **Alimentatore Variabile 10–15V** | Ingresso `+12V` Buck & Partitore ADC | Simula batteria 12V auto, carica alternatore (`14.4V`) e scarica (`< 12.1V`) |

---

## 2. Matrice dei 10 Test Obbligatori al Banco

| ID | Scenario di Test | Precondizioni sul Banco | Azione | Risultato Atteso (PASS) |
|---|---|---|---|---|
| **BT-01** | **Avvio Nominale Sicuro** | `V_batt = 12.6V`, `READY_MODE = ON`, `NEUTRAL_PHYS = ON`, `SECURITY_ALERT = OFF`, `ENGINE_RUN = OFF` | Invia `START` valido dall'app (con `challenge` + `HMAC`) | `CMD_START` (`GPIO 18`) genera **un singolo impulso da 500 ms**; alla chiusura manuale di `ENGINE_RUN` l'app mostra *Motore Acceso* e avvia il timer. |
| **BT-02** | **Blocco Senza Reservation Mode** | `V_batt = 12.6V`, `READY_MODE = OFF`, `NEUTRAL_PHYS = ON` | Invia `START` valido | **BLOCCATO:** `CMD_START` resta `LOW` (0 impulsì). Risposta `ack`: `ERR_NOT_READY_MODE`. |
| **BT-03** | **Blocco Senza Folle Fisica (Marcia Inserita)** | `V_batt = 12.6V`, `READY_MODE = ON`, `NEUTRAL_PHYS = OFF` | Invia `START` valido | **BLOCCATO:** `CMD_START` resta `LOW` (sia via firmware che via eventuale interblocco Reed serie). Risposta `ack`: `ERR_NOT_IN_NEUTRAL`. |
| **BT-04** | **Interruzione per Porta / Cofano Aperto** | Simula motore acceso (`ENGINE_RUN = ON`) | Attiva `STAT_SECURITY_ALERT` | L'ESP32 attiva `CMD_STOP` per sicurezza e invia alert immediato `SECURITY_ABORT` all'app Android. |
| **BT-05** | **Emergency STOP senza Challenge** | `ENGINE_RUN = ON`, telefono con `challenge` vecchio/assente ma orologio valido (`ts ±60s`) | Premi **Emergency STOP** in app | `CMD_STOP` (`GPIO 19`) genera impulso `500 ms` immediatamente: lo spegnimento **non deve mai fallire**. |
| **BT-06** | **Protezione Anti-Replay (Pacchetto Duplicato)** | Cattura un payload `START` valido già eseguito | Reinoltra identico JSON su MQTT (`mosquitto_pub`) | Scartato silenziosamente / rifiutato (`ERR_REPLAY_OR_CHALLENGE`); `CMD_START` **non** si attiva. |
| **BT-07** | **Protezione Firma & Timestamp Scaduto** | Modifica 1 bit del payload o invia `ts` vecchio di 5 minuti | Pubblica su topic `cmd` | Scartato (`ERR_INVALID_HMAC` / `ERR_STALE_TIMESTAMP`). Nessun effetto su GPIO. |
| **BT-08** | **Cutoff Batteria `< 12.10V` + Isteresi `>= 12.50V`** | Sistema in standby a `12.6V` | Abbassa alimentatore a `11.95V` per > 30 s, poi riporta a `12.25V`, infine a `12.60V` | A `< 12.1V` (30s): invia `LOW_BATT_CUTOFF`, spegne modem (`GPIO 12 = LOW`), entra in Deep Sleep. A `12.25V` **resta** in cutoff (isteresi). A `>= 12.50V` ripristina il normale standby. |
| **BT-09** | **Wake-on-RI (`GPIO 33`) & Latenza Comando** | ESP32 in sleep con modem in `AT+CSCLK=1` | Invia `STATUS` / `START` dall'app via 4G | `RI` risveglia l'ESP32 entro **1–4 secondi**; comando eseguito regolarmente senza perdita di pacchetti. |
| **BT-10** | **Misura Assorbimento Reale in Standby** | Multimetro in serie sul cavo `+12V` in ingresso al Buck (scala `mA` / `10A`) | Registra corrente di picco TX LTE e corrente media in standby sleep dopo 2 minuti di inattività | Documenta i valori reali misurati (`mA` standby + `mA` deep sleep cutoff) nel report di Milestone 2 e calcola l'autonomia reale su batteria da 36 Ah. |
