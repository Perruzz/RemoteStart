# 02 — Bill of Materials (BOM) Definitiva — Italia / EU

> [!IMPORTANT]
> **CHECKPOINT OBBLIGATORIO (FINE M1):**
> **NON acquistare ancora nessun componente** finché non hai revisionato questa lista della spesa e confermato di voler procedere verso la Milestone 2.

---

## 1. Modulo Automotive & Bypass Immobilizer (Core Sicurezza)

| # | Componente | Specifiche Esatte | Ruolo nel Sistema | Rivenditori Affidabili (IT/EU) | Stima EUR | Criteri Anti-Clone / Note |
|---|---|---|---|---|---|---|
| **1.1** | **StarLine E96 v2 BT ECO** *(con modulo avviamento **RMD-5M** e `2CAN+4LIN`)* | Versione **v2** con Bluetooth Smart + `2CAN+4LIN` + *Flexible Logic*. Verifica che il kit includa il modulo relè **RMD-5M** (nella versione ECO è incluso, chiedere conferma scritta al venditore). | Gestisce CAN-BUS Swift ZC53S, *Program Neutral* cambio manuale, bypass frizione temporizzato, comando pulsante Start/Stop, timeout 10-15 min, cofano/porte/freno. | **StarLine Alarm Italia / SectorCam** (Torino, `starlinealarm.it`)<br>**`starline-sales.eu`** (spedizione EU) | **190 – 220 €** | Richiedi **sigillo olografico originale**, card con PIN/Seriale per verifica su `my.starline.ru` / *StarLine Master*. Evita unità usate o "E96 v1" obsolete senza `2CAN+4LIN`. |
| **1.2** | **StarLine BP-06** | Modulo bypass specifico per **Smart Key / Keyless (Push-to-Start)**. Alimenta la scheda della 2ª chiave a 3V *solo* durante l'avviamento. | Consente l'avvio remoto su Swift Keyless senza tenere la batteria nella 2ª chiave e senza renderla attiva a riposo. | **StarLine Alarm Italia / SectorCam** (`starlinealarm.it`)<br>**`starline-sales.eu`** | **50 – 65 €** | In alternativa economica (~25–35 €) esiste `BP-03` a bobina induttiva, ma per Keyless PTS il `BP-06` è molto più affidabile e stabile alle variazioni termiche. |

---

## 2. Controller IoT 4G LTE & SIM IoT Privati (Senza Partita IVA)

| # | Componente | Specifiche Esatte | Ruolo nel Sistema | Rivenditori Affidabili | Stima EUR | Criteri Anti-Clone / Note |
|---|---|---|---|---|---|---|
| **2.1** | **LilyGO T-A7670E** *(variante **E** Europea!)* | ESP32 + modem LTE Cat-1 **SIMCom A7670E** bande EU **B1 / B3 / B5 / B8 / B20** (inclusa antenna LTE SMA/IPEX e cavo USB-C). | Cervello IoT: client MQTTS TLS 1.3, verifica HMAC-SHA256, monitoraggio batteria 12V, gestione interblocco folle e Wake-on-RI. | **LilyGO Official Store** (AliExpress / `lilygo.cc`) o rivenditori EU (es. BerryBase, Eckstein, Amazon EU venduto da LilyGO). | **38 – 48 €** | **CRITICO:** acquista ESCLUSIVAMENTE la variante **`T-A7670E`** (Europa). NON prendere `T-A7670SA` (Sud America), `T-A7670G` (se non serve, costa di più) né `T-Call SIM800` (solo 2G, in dismissione in Italia!). Verifica che ci sia il chip A7670E serigrafato. |
| **2.2** | **SIM IoT / Dati Privati (Italia, senza P.IVA)** | Formato Nano-SIM (con adattatori), **PIN disabilitato**, piano dati IoT/domotica. | Connettività 4G LTE sempre attiva per comandi e telemetria. | Vedi tabella comparativa dedicata subito sotto. | **3 – 10 €** *(attivazione)* | Vedi analisi dettagliata di costi fissi, scadenze e inattività qui sotto. |

### Confronto Verificato SIM IoT per Privati in Italia (Senza P.IVA)

| Operatore / Piano | Acquistabile da Privato (CF) | Costo Attivazione & Canone | Rete in Italia | Scadenze, Costi Nascosti & Inattività (Verificato) | Verdetto |
|---|---|---|---|---|---|
| **ThingsMobile** *(IoT a consumo)* | **Sì** (online con Codice Fiscale) | SIM ~3 € + traffico a consumo (~0,10 €/MB → **< 1 €/mese** per ~2-5 MB MQTT) | Multi-operatore (TIM / Vodafone / WindTre) | Nessuna scadenza mensile fissa, ma: (1) possibile disattivazione dopo **24 mesi di inattività totale**; (2) se la SIM resta in stato "disconnessa" mentre il modem tenta comunque la registrazione, viene addebitato un piccolo **costo di accesso rete (~0,25–0,30 €/mese per operatore)**. | **Consigliata #1** se vuoi costi quasi nulli legati all'uso reale e multi-operatore automatico. |
| **CoopVoce *ConMe Casa*** | **Sì** (piano consumer domotica) | Attivazione ~10 € (spesso con 1° mese incluso), **2,50 €/mese** *(o ~2,00 €/mese con opzione 12 mesi)* | TIM (ottima copertura nazionale) | Include 200–500 MB + 50 min + 200 SMS. Sfrutta *Rinnovo Facile* automatico (serve credito o addebito attivo). Zero addebiti extra a consumo oltre soglia se gestito. | **Consigliata #2** se preferisci canone fisso bassissimo su rete TIM + SMS utili per diagnostica/wake. |
| **Iliad *Domotica*** | **Sì** (se hai *iliadbox Fibra Domotica* a casa, oppure piano dedicato) | **0 €/mese** se inclusa nella fibra *iliadbox Domotica* (oppure storico **1,99 €/mese** stand-alone) | Iliad (4G + ran sharing WindTre) | Include 200 MB + 50 min + 100 SMS con blocco automatico al termine del bundle (zero extra-costi). Quella a 0 € è legata al contratto fibra di casa. | **Ottima a costo zero** se sei già cliente *iliadbox Fibra Domotica*. |

---

## 3. Protezione Alimentazione Automotive, Isolamento & Sicurezza Fisica

| # | Componente | Specifiche Esatte | Ruolo nel Sistema | Stima EUR | Criteri Anti-Clone / Note |
|---|---|---|---|---|---|
| **3.1** | **Convertitore Buck DC-DC Automotive** | **Pololu D24V22F5** (8–36V in → **5V 2.5A** out, bassa corrente di quiescenza) *oppure* **Traco Power TSRN 1-2450** | Alimenta in modo stabile il `LilyGO T-A7670E` anche durante i picchi dell'alternatore/SHVS (~14.8V) e i cali di avviamento. | **12 – 16 €** | **VIETATO** usare schedine LM2596 cinesi da 1€: si bruciano coi transienti auto (load dump) e assorbono 10–15 mA a vuoto! Acquista da distributori elettronica seri (Mouser, DigiKey, TME, Distrelec, Robot-Domotica/Melopero). |
| **3.2** | **Protezione Transienti & Polarità** | **2x Diodo TVS SMBJ18A** (unidirezionale, 600W, breakdown ~20V) + **2x Diodo Schottky SS34 / 1N5822** (3A, 40V) | Protegge Buck e ESP32 da inversione di polarità e picchi induttivi automotive (*load dump*). | **3 – 4 €** | Componenti standard (Mouser / TME / Amazon kit marchiati Vishay/Littelfuse/STMicro). |
| **3.3** | **Modulo Optoisolatori 4 Canali** | Scheda **4x PC817** (o TLP281-4) + **2x Transistor NPN 2N2222 / MOSFET 2N7000** (per uscite Open-Drain) | Separa galvanicamente i segnali 12V di StarLine dai pin 3.3V dell'ESP32 (`CMD_START`, `CMD_STOP`, `STAT_*`). | **6 – 9 €** | Controlla che i PC817 abbiano resistenza in serie adatta al 12V (tipicamente 1 kΩ – 2.2 kΩ). In caso di dubbio aggiungeremo noi resistenze esterne da 2.2 kΩ 1/4W. |
| **3.4** | **Kit Resistenze / Clamp ADC Batteria 12V** | Resistenze a strato metallico 1%: **100 kΩ**, **22 kΩ**, **10 kΩ**, **2.2 kΩ**, **330 Ω** + condensatore ceramico **100 nF** + diodo Zener **3.3V (`BZX55C3V3` o `1N4728A`)** o Schottky clamp `BAT54S` | Realizza il partitore ad alta impedenza (assorbimento ~103 µA) protetto da sovratensioni per leggere `V_batt` su `GPIO 36`. | **4 – 6 €** | Meglio prendere un piccolo kit resistenze 1% E24 + pack Zener 3.3V (torneranno utili anche per il Bench Test). |
| **3.5** | **Sensore Fisico di Folle (2° Livello)** | **Sensore magnetico Reed automotive impermeabile (NO, 2 o 3 fili)** *oppure* **Sensore Hall A3144/SS41F + Magnete Neodimio N52 (10×3 mm)** | Rileva meccanicamente che la leva del cambio sia fisicamente al centro (folle), sotto la cuffia del cambio. | **5 – 8 €** | Il **Reed switch incapsulato IP67** (tipo sensore porte/finestre industriale piccolo) ha **consumo zero a riposo** (contatto passivo) e permette anche il cablaggio hardware in serie su `CMD_START`. |
| **3.6** | **Box & Cablaggio Interno** | Scatola ABS autoestinguente (es. 120×80×45 mm) + basetta millefori 5×7 cm + morsetti a vite passo 5.08 mm / connettori JST-XH | Alloggiamento pulito, isolato da vibrazioni e calore sotto plancia. | **8 – 10 €** | Fissare con fascette su barra metallica interna, lontano da piantone sterzo e pedali. |

---

## 4. Cablaggio Automotive, Fusibili & Utensili Mancanti

*(Saldatore a stagno e multimetro digitale sono già in tuo possesso — esclusi dalla spesa).*

| # | Componente | Specifiche Esatte | Ruolo nel Sistema | Stima EUR | Criteri Anti-Clone / Note |
|---|---|---|---|---|---|
| **4.1** | **Rubacorrente *Add-a-Circuit* — STANDARD MINI (ATM)** | **2x Porta-fusibile Add-a-Circuit tipo STANDARD MINI (ATM)** + assortimento fusibili **Standard Mini (3A, 5A, 10A, 15A)** | Prelievo +12V costante dalla scatola fusibili abitacolo Swift senza tagliare fili originali. | **8 – 10 €** | **VERIFICATO PER SWIFT ZC53S (2017–2019):** la scatola fusibili abitacolo usa fusibili **Standard Mini (ATM)**! **NON** comprare *Low-Profile Mini* né *Micro2*, altrimenti non entrano o fanno falso contatto. |
| **4.2** | **Cavi Automotive FLRY-B & Guaine** | Cavo rame automotive parete sottile **FLRY-B**: 5m × **0.5 mm²** (segnali, 2 colori) + 3m × **1.5 mm²** (alimentazione rosso/nero) + guaina termorestringente con colla + nastro telato **Tesa 51608** | Cablaggio resistente a temperature abitacolo (-40°C / +105°C), antisfregamento e silenzioso (anti-vibrazione). | **15 – 20 €** | **Tesa 51608** è il nastro telato OEM usato dai costruttori europei per evitare rumori dietro le plastiche. |
| **4.3** | **Connettori & Capicorda** | Capicorda ad occhiello M6/M8 (massa telaio), faston isolati, connettori **JST-XH** o **Deutsch DT** (2/4/6 pin) o **Wago 221** per test banco | Rende il modulo completamente scollegabile e reversibile in 2 minuti. | **8 – 10 €** | Usa sempre capicorda a crimpare con occhiello serrato su bullone telaio non verniciato per la massa (GND). |
| **4.4** | **Utensili mancanti** | **Pinza crimpatrice a cricchetto** per capicorda isolati/non isolati + **Kit leve in nylon** per smontaggio pannelli interni auto | Crimpatura meccanicamente sicura (obbligatoria in auto, niente nastro isolante volante!) e apertura plancia senza graffiare le plastiche. | **20 – 25 €** | Le leve devono essere in nylon/POM (mai cacciaviti in metallo sulle plastiche Suzuki). |

---

## 5. Kit Test al Banco (Milestone 2 & 3)

| # | Componente | Specifiche Esatte | Ruolo nel Sistema | Stima EUR | Note |
|---|---|---|---|---|---|
| **5.1** | **Kit Simulazione Banco** | Breadboard 400/830 punti, cavetti Dupont M-M/M-F, **5x LED 5mm**, **4x pulsanti/interruttori** (simulano Ready Mode, Engine Run, Porte, Folle), **Alimentatore da banco regolabile (0–15V)** o alimentatore 12V + modulo step-down regolabile per simulare calo sotto `12.1V` | Permette di testare il 100% di hardware, firmware e app Android sulla scrivania prima di toccare la Swift. | **10 – 18 €** | Un piccolo alimentatore variabile (o un buck/boost da banco con display V) è preziosissimo per verificare la soglia esatta di cutoff a `12.1V` e il ripristino a `12.5V`. |

---

## 6. Riepilogo Budget Totale Stimato

| Categoria | Minimo (EUR) | Massimo (EUR) |
|---|---|---|
| 1. StarLine E96 v2 BT ECO + RMD-5M + BP-06 | 240 € | 285 € |
| 2. LilyGO T-A7670E + SIM IoT iniziale | 41 € | 58 € |
| 3. Protezione Power + Opto + ADC + Sensore Folle + Box | 38 € | 53 € |
| 4. Cavi FLRY-B + Tesa 51608 + Add-a-Circuit Mini + Utensili | 51 € | 65 € |
| 5. Kit Bench Test | 10 € | 18 € |
| **TOTALE STIMATO** | **380 €** | **479 €** |

> *Nota:* Se possiedi già un alimentatore 12V o resistenze/LED in casa scendi intorno a **~360–420 €**. In ogni caso, **non risparmiare** su StarLine originale, Pololu Buck, diodi TVS/Schottky e fusibili Standard Mini.
