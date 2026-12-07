# 01 — Architettura del Sistema End-to-End

## 1. Veicolo Target e Vincoli di Progetto

| Parametro | Specifica Verificata |
|---|---|
| **Modello** | Suzuki Swift (generazione **ZC53S / ZC83S**, MY 2017–2019, mercato Italia/EU) |
| **Allestimento** | TOP — sistema **Keyless / Push-to-Start (PTS)** + immobilizer elettronico + ESCL |
| **Motorizzazione** | **K12C** 1.2L DualJet, 4 cilindri aspirato, 90 CV, **Mild Hybrid 12V (SHVS)** |
| **Trasmissione** | **Manuale a 5 marce** (vincolo critico di sicurezza anti-avviamento in marcia) |
| **Batteria Servizi 12V** | Capacità ridotta tipica SHVS (**36–45 Ah**) → gestione energetica conservativa |

---

## 2. Diagramma Architetturale

```mermaid
flowchart TD
    APP["App Android Nativa (Kotlin + Compose)<br/>BiometricPrompt • Keystore • Slide-to-Start"]
    BROKER["HiveMQ Cloud Serverless<br/>MQTTS (TLS 1.3, porta 8883)<br/>ACL separate + LWT"]
    LTE["LilyGO T-A7670E<br/>ESP32 + SIMCom A7670E (LTE Cat-1 EU B3/B20)<br/>SIM IoT Privata (ThingsMobile / CoopVoce)"]
    PWR["Stadio Protezione Automotive<br/>Add-a-Circuit Standard Mini 3A • Schottky<br/>TVS SMBJ18A • Buck Pololu D24V22F5 (5V)"]
    ADC["Monitor Batteria 12V (GPIO 36)<br/>Partitore 100k/22k + Clamp 3.3V<br/>Cutoff < 12.1V (30s) | Ripristino >= 12.5V"]
    OPTO["Interfaccia Optoisolata<br/>4x PC817 / Open-Drain<br/>Isolamento galvanico 12V <-> 3.3V"]
    NEUT["2° Livello Sicurezza Fisica<br/>Sensore Folle Hall/Reed sulla leva cambio<br/>(GPIO 23 + interblocco serie opzionale)"]
    SL["StarLine E96 v2 BT ECO<br/>2CAN+4LIN • RMD-5M • Flexible Logic<br/>Program Neutral (Reservation Mode)"]
    BP["StarLine BP-06<br/>Bypass Smart Key (2a chiave senza batteria,<br/>alimentata a 3V SOLO 3-5s allo start)"]
    CAR["Suzuki Swift ZC53S (EU PTS)<br/>CAN-BUS • Pulsante Start/Stop • Bypass Frizione<br/>Porte / Cofano / Freno a mano"]

    APP <-->|"MQTTS TLS 1.3 + HMAC-SHA256<br/>Hybrid Challenge + req_id + ts"| BROKER
    BROKER <-->|"4G LTE Cat-1 + Wake-on-RI (GPIO 33)"| LTE
    PWR -->|"5V stabilizzati"| LTE
    PWR -->|"Sense +12V protetto"| ADC
    ADC --> LTE
    LTE <-->|"CMD_START / CMD_STOP / STAT_*"| OPTO
    NEUT -->|"Consenso folle fisico"| LTE
    NEUT -.->|"Interblocco HW serie (opz.)"| OPTO
    OPTO <-->|"Flexible Logic I/O"| SL
    SL <-->|"Attivazione temporizzata"| BP
    SL <-->|"2CAN+4LIN + RMD-5M"| CAR
    BP -.->|"Segnale transponder bobina PTS"| CAR
```

---

## 3. Motivazione della Scelta Automotive (Mercato EU)

L'architettura adotta un **approccio ibrido professionale** (centralina automotive certificata + controller IoT custom ESP32 + app Android nativa):

- **Perché StarLine (`E96 v2 BT ECO`) invece di Fortin / Compustar:**
  - La verifica sui database ufficiali mostra che **Fortin (`fortin.ca`)** e i principali marchi nordamericani (Compustar/iDataStart) interrompono la copertura della Suzuki Swift intorno al 2008 (Suzuki ha lasciato il mercato auto USA nel 2013).
  - **StarLine (`can.starline.ru`)** supporta nativamente le vetture EU, inclusa la **Suzuki Swift 2017–2019 Push-to-Start**, integra la lettura di porte, cofano, freno a mano, giri motore (RPM) e stato chiave via **2CAN+4LIN**, implementa l'algoritmo certificato **Program Neutral** per cambi manuali e offre il motore **Flexible Logic** programmabile da Mac/PC tramite *StarLine Master*.
- **Perché StarLine `BP-06` per l'immobilizer:**
  - Sulle Suzuki Swift 2017–2019 EU StarLine non dispone del bypass puramente digitale *iKey/CopyKey*.
  - Lo **StarLine BP-06** è progettato specificamente per chiavi Keyless (Smart Key): ospita la scheda elettronica della 2ª chiave **senza la batteria a bottone CR2032** e la alimenta a 3V **esclusivamente per i 3–5 secondi** della sequenza di avviamento. A riposo la chiave è elettricamente morta: se un ladro entra nell'auto, il veicolo non rileva alcuna chiave a bordo.

---

## 4. Sicurezza Cambio Manuale e Strategia *Takeover*

### 4.1 Doppia Barriera Anti-Avviamento in Marcia
1. **Livello 1 — StarLine Program Neutral (*Reservation Mode*):**
   - Procedura obbligatoria alla discesa dal veicolo:
     1. Auto in **folle**, motore ancora acceso, piede tolto dal freno, **freno a mano tirato**.
     2. Spegnimento tramite pulsante Start-Stop (o uscita programmata) → StarLine mantiene temporaneamente il motore acceso mentre scendi e chiudi tutte le portiere.
     3. Chiusura porte dal telecomando / chiave → StarLine spegne il motore, blocca le serrature e arma il flag **`READY_MODE`**.
   - **Annullamento istantaneo:** l'apertura di qualsiasi portiera, del bagagliaio, del cofano o il rilascio del freno a mano azzera immediatamente `READY_MODE`.
2. **Livello 2 — Sensore Fisico di Folle (`SENS_NEUTRAL_PHYS`):**
   - Un sensore magnetico impermeabile (Hall o Reed) installato sotto la cuffia della leva del cambio rileva la posizione fisica di folle.
   - Il firmware ESP32 rifiuta qualsiasi comando `START` se **`STAT_READY_MODE == false` OPPURE `SENS_NEUTRAL_PHYS == false`**.
   - Opzionalmente, il contatto pulito del Reed/relè folle può essere posto **in serie alla linea di ritorno GND dell'uscita `CMD_START`**, fornendo un interblocco fisico indipendente perfino da un eventuale bug software dell'ESP32.

### 4.2 Strategia *Takeover* su Keyless PTS (`Safe Shutdown`)
Sulle vetture giapponesi Keyless con bloccasterzo elettronico (ESCL), il *takeover* "a motore acceso" espone a errori CAN o conflitti con il consenso bloccasterzo. Pertanto la configurazione predefinita di sicurezza adotta lo **Safe Shutdown on Unlock / Door Open**:
- L'auto si scalda/raffredda da remoto con tutte le porte bloccate e bloccasterzo inserito (massima protezione antifurto).
- Quando arrivi e sblocchi / apri la portiera, StarLine spegne il motore in modo pulito; una volta salito con la chiave principale in tasca, avvii normalmente premendo frizione + pulsante Start-Stop.
*(Durante la Milestone 4 verificheremo comunque sulla tua specifica centralina ZC53S se il takeover diretto è gestito senza anomalie dal firmware StarLine selezionato).*

---

## 5. Protocollo di Comunicazione Sicuro & Anti-Replay Ibrido

### 5.1 Canale di Trasporto (MQTTS)
- **Broker:** **HiveMQ Cloud Serverless** (piano gratuito, infrastruttura EU, TLS 1.2/1.3 obbligatorio su porta **8883**).
- **Credenziali e ACL separate:**
  - `swift-esp32`: può pubblicare su `remotestart/swift_01/status` e `remotestart/swift_01/ack`, sottoscrivere `remotestart/swift_01/cmd`. Configurato con **LWT (Last Will and Testament)** su `remotestart/swift_01/lwt` (`offline`).
  - `android-app`: può pubblicare su `remotestart/swift_01/cmd` e sottoscrivere `status`, `ack`, `lwt`.
- **Verifica certificato:** l'ESP32 valida il certificato server tramite `HIVEMQ_ROOT_CA_PEM` (nessun `setInsecure()` in produzione).

### 5.2 Formato Messaggio e Firma `HMAC-SHA256`
Ogni comando inviato su `remotestart/swift_01/cmd` è un JSON canonico autenticato tramite `HMAC-SHA256` con chiave simmetrica a 256 bit (`HMAC_PSK_HEX` condivisa solo tra NVS ESP32 e Android Keystore):

```json
{
  "ver": 1,
  "cmd": "START",
  "req_id": "9f8c2a10-4b3e-4d1a-9a22-112233445566",
  "challenge": "a1b2c3d4e5f60718293a4b5c6d7e8f90",
  "ts": 1796671200,
  "hmac": "<hex-sha256-of-canonical-fields>"
}
```

### 5.3 Anti-Replay Ibrido (Risolve il problema della sincronizzazione oraria post-riavvio)
Un controllo basato esclusivamente su `ts ±30s` rischia falsi rifiuti subito dopo un riavvio o in assenza di NTP. Per questo il sistema usa un meccanismo **ibrido a doppio binario**:

1. **Sincronizzazione Oraria Multi-Sorgente al Boot:**
   - L'ESP32 abilita l'ora di rete cellulare NITZ (`AT+CTZU=1`, letta via `AT+CCLK?`) e, in fallback, interroga NTP tramite modem (`AT+CNTP`).
2. **Regola per `CMD_START` (Massima Sicurezza):**
   - L'ESP32 genera un **`challenge` casuale a 128 bit** (`esp_fill_random`) e lo pubblica nel payload `status` (retained/on-demand).
   - Un comando `START` è accettato **solo se**:
     1. Firma `HMAC-SHA256` valida (confronto constant-time).
     2. `challenge` corrisponde esattamente al challenge corrente attivo sull'ESP32 (**ruotato immediatamente dopo la verifica**, rendendo il replay matematicamente impossibile anche se l'orologio ESP32 non è ancora sincronizzato!).
     3. `req_id` (UUIDv4) non è presente nel ring-buffer degli ultimi 32 comandi elaborati.
     4. Se l'orologio locale è sincronizzato (`time_synced == true`), verifica aggiuntiva `|now - ts| <= 60s`.
3. **Regola per `CMD_STOP` (Arresto di Emergenza — Alta Disponibilità):**
   - Lo spegnimento d'emergenza non deve mai restare bloccato se il telefono non ha ancora ricevuto l'ultimo `challenge`.
   - Un comando `STOP` valido richiede comunque `HMAC-SHA256` integro e `req_id` mai visto nel ring-buffer, ed è accettato se soddisfa **almeno una** delle due condizioni: `challenge` valido **OPPURE** `|now - ts| <= 60s` (con orologio sincronizzato).

---

## 6. Gestione Energetica Conservativa Batteria 12V (Swift SHVS)

La Swift Mild Hybrid utilizza una batteria servizi 12V da **36–45 Ah**: un assorbimento continuo non controllato di 60–80 mA la scaricherebbe in 2–3 settimane.

### 6.1 Soglie di Tensione e Cutoff Automatico
La tensione è campionata su `GPIO 36` (media mobile di 32 campioni ADC calibrati):

| Stato Batteria (`V_batt` a motore spento) | Comportamento Sistema |
|---|---|
| **`>= 12.40 V`** | **Normale:** standby reattivo, avvio remoto consentito. |
| **`12.10 V – 12.39 V`** | **Avviso (Warning):** notifica in app Android ("Batteria 12V in calo"); avvio ancora consentito. |
| **`< 12.10 V` (per 30 s continui)** | **CUTOFF CRITICO:** invia alert `LOW_BATT_CUTOFF`, blocca ogni `START` futuro, spegne il rail del modem A7670E (`GPIO 12 = LOW`) e manda l'ESP32 in **Ultra-Deep Sleep** (`< 0.5 mA`). |
| **Risveglio periodico in Cutoff** | Ogni **6 ore** l'ESP32 si sveglia per < 50 ms e misura `V_batt`. Esce dal cutoff **solo con isteresi `>= 12.50 V`** (es. dopo ricarica/uso auto). |

### 6.2 Standby Reattivo con Wake-on-RI e Modalità Notturna
- **Sleep del Modem (`AT+CSCLK=1` + `DTR GPIO 25`):** a riposo il modulo A7670E entra in sleep mantenendo la sessione LTE registrata (consumo drasticamente ridotto rispetto alla modalità attiva continua).
- **Wake-on-RI (`GPIO 33`):** il pin Ring Indicator del modem è collegato internamente su PCB a `GPIO 33` (RTC GPIO). Quando arriva un pacchetto MQTT downlink (o un SMS), l'A7670E genera un impulso su `RI` che risveglia istantaneamente l'ESP32 dal Light/Deep Sleep tramite `ext0` in ~1–2 secondi.
- **Profilo Eco Notturno (opzionale configurabile in M2):** fascia oraria impostabile (es. `00:00–06:00`) in cui il sistema spegne il modem o allunga gli intervalli di keep-alive, risparmiando ulteriore energia quando l'auto è parcheggiata di notte.
- **Obbligo di Misura Reale (M2/M5):** nessun numero da datasheet verrà assunto come definitivo; il bilancio reale (`StarLine + Pololu Buck + LilyGO T-A7670E`) verrà misurato con **multimetro in serie** prima e dopo l'installazione in auto.
