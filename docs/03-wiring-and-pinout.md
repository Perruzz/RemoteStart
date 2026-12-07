# 03 — Pinout Verificato, Schemi Elettrici e Verifiche al Multimetro

---

## 1. Mappa Pinout Verificata — LilyGO T-A7670E (ESP32 + A7670E)

> [!CAUTION]
> Sulla scheda **LilyGO T-A7670E** diversi GPIO sono **cablati internamente sul PCB** verso il modem cellulare e il circuito di alimentazione. Collegare fili esterni a questi pin causa malfunzionamenti o guasti hardware.

### 1.1 Pin Riservati Internamente (NON cablare esternamente!)

| GPIO ESP32 | Funzione Interna PCB | Note Critiche |
|---|---|---|
| `GPIO 26` | `MODEM_TX` (UART → A7670 RXD) | Riservato comunicazione seriale AT/PPP |
| `GPIO 27` | `MODEM_RX` (UART ← A7670 TXD) | Riservato comunicazione seriale AT/PPP |
| `GPIO 4` | `MODEM_PWRKEY` | Riservato accensione/spegnimento modem |
| `GPIO 5` | `MODEM_RESET` | Riservato reset hardware modem |
| `GPIO 12` | `BOARD_POWERON` | Deve restare **HIGH** a regime; **LOW** in cutoff `< 12.1V` per togliere alimentazione al modem! *(Nota strapping: non forzare HIGH esternamente al boot)* |
| `GPIO 25` | `MODEM_DTR` | Controllo sleep modem (`AT+CSCLK=1`) |
| `GPIO 33` | `MODEM_RI` (Ring Indicator) | **Usato internamente per Wake-on-RI (`ext0`)** al risveglio su traffico dati/SMS |
| `GPIO 35` | `BAT_ADC` (18650 onboard) | Partitore interno verso eventuale cella Li-Ion onboard |
| `GPIO 0, 2, 15` | Strapping pins boot/flash | Evitare per I/O critici automotive |

### 1.2 Pin Assegnati al Progetto RemoteStart (Sicuri e Verificati)

| GPIO ESP32 | Nome Segnale | Direzione | Dominio / Stato | Isolamento / Circuito | Destinazione |
|---|---|---|---|---|---|
| **`GPIO 36` (VP)** | `ADC_CAR_BATT` | `INPUT` (ADC1_CH0) | `0 – 3.24 V` (`0 – 18 V` auto) | Partitore `100 kΩ` / `22 kΩ` (1%) + `100 nF` + clamp Zener `3.3V` | Nodo +12V protetto (dopo fusibile 3A e Schottky) |
| **`GPIO 18`** | `CMD_START` | `OUTPUT` | Active `HIGH` → impulso `500 ms` | Optoisolatore PC817 / Open-Drain pull-to-GND | StarLine **Flexible Logic Input 1** (Avvia Motore) |
| **`GPIO 19`** | `CMD_STOP` | `OUTPUT` | Active `HIGH` → impulso `500 ms` | Optoisolatore PC817 / Open-Drain pull-to-GND | StarLine **Flexible Logic Input 2** (Spegni Motore) |
| **`GPIO 34`** | `STAT_ENGINE_RUN` | `INPUT` (solo input, no pull-up interno!) | Active `LOW` quando opto attivo | Pull-up esterno **`10 kΩ`** a `3.3V` + Optoisolatore PC817 | StarLine **Flexible Logic Output 1** (Motore Acceso) |
| **`GPIO 39` (VN)** | `STAT_READY_MODE` | `INPUT` (solo input, no pull-up interno!) | Active `LOW` quando opto attivo | Pull-up esterno **`10 kΩ`** a `3.3V` + Optoisolatore PC817 | StarLine **Flexible Logic Output 2** (Program Neutral Armato) |
| **`GPIO 32`** | `STAT_SECURITY_ALERT` | `INPUT` (pull-up `10 kΩ` a `3.3V`) | Active `LOW` quando opto attivo | Optoisolatore PC817 | StarLine **Flexible Logic Output 3** (Porta/Cofano/Allarme) |
| **`GPIO 23`** | `SENS_NEUTRAL_PHYS` | `INPUT` (pull-up `10 kΩ` a `3.3V`) | `LOW` = **Leva in Folle** (contatto chiuso verso GND) | Filtro RC anti-rimbalzo (`1 kΩ` + `100 nF`) | Sensore Reed/Hall fisico su leva cambio |
| **`GPIO 21`** | `LED_STATUS` | `OUTPUT` | `3.3V` | Resistenza `330 Ω` in serie | LED diagnostico su box (heartbeat / codici errore) |

> **Nota importante ESP32:** `GPIO 34`, `GPIO 36 (VP)` e `GPIO 39 (VN)` sono **input-only** e **NON possiedono resistenze di pull-up/pull-down interne**. Pertanto i resistori esterni da `10 kΩ` verso `3.3V` su `GPIO 34` e `GPIO 39` sono **obbligatori**.

---

## 2. Stadio di Alimentazione Protetto e Monitoraggio 12V

```text
Scatola Fusibili Abitacolo Swift ZC53S
(Linea +12V Costante - Morsetto STANDARD MINI / ATM)
  │
  ├──[ Add-a-Circuit MINI + Fusibile 3A ]──┐
  │                                        ▼
  │                              [ Diodo Schottky SS34 ]  (Anti-inversione polarità)
  │                                        │
  │                                        ├──► Nodo +12V_PROT
  │                                        │      │
  │                                        │      ├──[ TVS SMBJ18A ]──► GND Telaio
  │                                        │      │    (Taglia picchi > ~20V / load dump)
  │                                        │      │
  │                                        │      ├──► [ Pololu D24V22F5 Buck ]
  │                                        │      │      IN ──► OUT +5.0V (2.5A) ──► LilyGO 5V/VIN
  │                                        │      │      GND ──────────────────────► GND Comune
  │                                        │      │
  │                                        │      └──► [ Partitore ADC Batteria ]
  │                                        │             ├── R1 = 100 kΩ (1%)
  │                                        │             ├──► Nodo ADC ──► GPIO 36 (VP)
  │                                        │             ├── R2 = 22 kΩ (1%) ──► GND
  │                                        │             ├── C1 = 100 nF ──► GND (filtro RF/alternatore)
  │                                        │             └── Zener 3.3V (catodo su ADC, anodo GND)
```

### Calcolo Verifica Partitore Batteria (`100 kΩ` / `22 kΩ`)
- Rapporto di divisione: $V_{\text{ADC}} = V_{\text{batt}} \cdot \frac{22}{100 + 22} = V_{\text{batt}} \cdot 0.18033$
- Con batteria a riposo (`12.60 V`): $V_{\text{ADC}} = 2.272\text{ V}$ (zona ottimale lineare dell'ADC ESP32)
- Con alternatore/SHVS in carica (`14.80 V`): $V_{\text{ADC}} = 2.669\text{ V}$
- Con picco transitorio fino a `18.0 V`: $V_{\text{ADC}} = 3.246\text{ V} < 3.3\text{ V}$ (+ clamp Zener `3.3V` di sicurezza)
- Consumo continuo del partitore a `12.6 V`: $I = \frac{12.6 - 0.3}{122\text{ k}\Omega} \approx \mathbf{101\ \mu\text{A}}$ (trascurabile!).

---

## 3. Interfaccia Optoisolata e Interblocco Fisico Folle

```text
LATO ESP32 (3.3V)                       OPTOISOLAMENTO                  LATO STARLINE (12V)
=================                       ==============                  ===================
GPIO 18 (CMD_START) ──[330Ω]──► (LED +) [ PC817 #1 ] (Collettore) ──────► StarLine Input 1 (Start, active LOW)
GND ESP32 ────────────────────► (LED -)              (Emettitore) ──┬───► GND StarLine / Telaio
                                                                     │
                                            [Opzionale Failsafe HW]: │
                                            Contatto Reed Folle (NO) ─┘ (apre fisicamente il ritorno GND
                                            se la leva NON è in folle!)

GPIO 19 (CMD_STOP)  ──[330Ω]──► (LED +) [ PC817 #2 ] (Collettore) ──────► StarLine Input 2 (Stop, active LOW)
GND ESP32 ────────────────────► (LED -)              (Emettitore) ──────► GND StarLine / Telaio

3.3V ──[10kΩ]──┬──► GPIO 34 (STAT_ENGINE_RUN)
               └──► (Collettore) [ PC817 #3 ] (LED +) ◄──[2.2kΩ]◄─────── +12V_PROT
GND ESP32 ────────► (Emettitore)              (LED -) ◄───────────────── StarLine Output 1 (Active LOW)

3.3V ──[10kΩ]──┬──► GPIO 39 (STAT_READY_MODE)
               └──► (Collettore) [ PC817 #4 ] (LED +) ◄──[2.2kΩ]◄─────── +12V_PROT
GND ESP32 ────────► (Emettitore)              (LED -) ◄───────────────── StarLine Output 2 (Active LOW)

3.3V ──[10kΩ]──┬──► GPIO 32 (STAT_SECURITY_ALERT)
               └──► (Collettore) [ PC817 #5* ] (LED +) ◄──[2.2kΩ]◄────── +12V_PROT
GND ESP32 ────────► (Emettitore)               (LED -) ◄──────────────── StarLine Output 3 (Active LOW)
(* nota: su modulo commerciale 4 canali, usare 1 opto extra PC817 per il 5° segnale su millefori)
```

---

## 4. Tabella Verifiche Obbligatorie al Multimetro (Prima di Collegare Ogni Filo)

Prima di connettere qualsiasi componente sull'auto (in Milestone 4), esegui **tutti** questi controlli col multimetro digitale:

| # | Punto di Misura | Modalità Multimetro | Risultato Atteso | Azione se Diverso |
|---|---|---|---|---|
| **M1** | Alloggiamento fusibile scelto in scatola abitacolo (lato alimentazione vs lato carico) | **DC Volt (20V)** rispetto a bullone GND telaio | Un pin a **+12.2V / +12.8V costante** anche a quadro spento dopo 10 minuti; l'altro pin a `0V` | **STOP:** scegli un fusibile permanente (es. chiusura centralizzata/OBD). Inserisci Add-a-Circuit orientato correttamente affinché la protezione sia in serie. |
| **M2** | Punto di massa scelto sul telaio | **Continuità / Ohm** verso polo negativo batteria | **`< 0.5 Ω`** verso massa batteria/carrozzeria nuda | Gratta leggermente la vernice intorno al bullone o scegli un punto di massa OEM esistente. |
| **M3** | Uscita Buck `Pololu D24V22F5` (a vuoto prima di collegare ESP32) | **DC Volt (20V)** | **`4.95 V – 5.05 V`** stabili, polarità verificata | **STOP:** non collegare il LilyGO finché i 5.0V non sono esatti! |
| **M4** | Nodo `ADC` partitore verso `GND` (con 12.6V in ingresso, ESP32 scollegato) | **DC Volt (20V)** | **`2.20 V – 2.35 V`** (mai oltre `3.30 V`) | Ricontrolla valori `100 kΩ` / `22 kΩ` e verso del diodo Zener `3.3V`. |
| **M5** | Contatto sensore fisico di folle (`SENS_NEUTRAL_PHYS`) | **Continuità (Buzzer) / Ohm** | **Chiuso (`< 2 Ω`) SOLO in folle**; **Aperto (`OL`) in 1ª, 2ª, 3ª, 4ª, 5ª e Retro**, anche muovendo leggermente la leva! | Riposiziona il magnete N52 e il Reed/Hall finché non c'è tolleranza zero su tutte le marce. |
| **M6** | Uscite optoisolate `CMD_START` / `CMD_STOP` verso StarLine (test al banco) | **Ohm / Diodo** tra Collettore ed Emettitore durante impulso | A riposo **`OL`**; durante impulso 500 ms conduce verso GND (`< 100 Ω` in modalità diodo/transistor) | Inverti LED o verifica resistenza base/opto prima di collegare a StarLine. |
