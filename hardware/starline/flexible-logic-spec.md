# Specifica Configurazione *StarLine Master* (`E96 v2 BT ECO`)

Questo documento definisce la configurazione logica che verrà caricata su **StarLine E96 v2 BT ECO** tramite **StarLine Master** (macOS / Windows) nella Milestone 4, prima del collegamento finale sulla Suzuki Swift ZC53S.

---

## 1. Verifica Preliminare Firmware CAN (`can.starline.ru`)

Prima di cablare l'auto:
1. Collegare l'unità centrale StarLine E96 v2 al Mac via USB-C/Micro-USB ed eseguire **StarLine Master**.
2. Scaricare il profilo ufficiale aggiornato da **`can.starline.ru`** selezionando:
   - Marca: **Suzuki**
   - Modello: **Swift** (2017–2019, generazione ZC53S / ZC83S, **Push-to-Start / Start-Stop**)
   - Mercato: **Europa (LHD - guida a sinistra)**
3. Verificare nella matrice CAN quali segnali sono letti digitalmente (tipicamente: giri motore/RPM, freno a mano, porte, bagagliaio, pedale freno, accensione) e quali richiedono cablaggio analogico (es. **switch cofano**, comando pulsante PTS / bypass frizione tramite **RMD-5M**).

---

## 2. Parametri Obbligatori Avviamento & Cambio Manuale

| Sezione StarLine Master | Parametro | Valore Configurato | Motivazione |
|---|---|---|---|
| **Transmission Type** | Tipo Cambio | **Manuale (MT) — Program Neutral** | Obbligatorio: blocca ogni avvio remoto se la sequenza di messa in folle non è stata completata. |
| **Program Neutral Activation** | Attivazione | Automatica su freno a mano tirato + apertura porta | Rende naturale la procedura quotidiana di discesa. |
| **Remote Start Runtime** | Durata massima motore | **10 minuti** (o 15 min max) | Previene sprechi, surriscaldamento o scarica accidentale. |
| **Immobilizer Bypass** | Tipo Bypass | **Analogico temporizzato (`BP-06`)** | Attiva i 3V alla scheda della 2ª chiave (senza batteria) *solo* durante la fase di avviamento. |
| **Takeover / Door Open** | Apertura porta durante RS | **Spegni motore su sblocco / apertura porta** (*Safe Shutdown*) | Evita conflitti ESCL Keyless Suzuki e garantisce sicurezza antifurto. |
| **Safety Cutoffs** | Blocchi immediati | **Cofano aperto**, freno premuto, rilascio freno a mano, giri fuori soglia | Spegnimento istantaneo dell'auto se un sensore di sicurezza scatta. |

---

## 3. Regole *Flexible Logic* (Interfaccia con LilyGO T-A7670E)

Assegnare 2 ingressi liberi e 3 uscite libere del cablaggio E96 v2 alle seguenti regole *Flexible Logic*:

| Regola | Canale StarLine | Trigger (Event) | Condizioni (Conditions) | Azione (Action) |
|---|---|---|---|---|
| **FL-01 (`CMD_START`)** | Input libero #1 *(da Opto #1 / GPIO 18)* | Fronte attivo (`LOW` per > 200 ms) | Auto armata **AND** `Program Neutral (Ready Mode)` attivo **AND** Cofano chiuso **AND** Motore spento | **Start Engine** (sequenza completa avvio remoto) |
| **FL-02 (`CMD_STOP`)** | Input libero #2 *(da Opto #2 / GPIO 19)* | Fronte attivo (`LOW` per > 200 ms) | Motore acceso da avvio remoto (o in fase di crank) | **Stop Engine** (arresto immediato) |
| **FL-03 (`STAT_ENGINE_RUN`)** | Output libero #1 *(verso Opto #3 / GPIO 34)* | Stato motore acceso (`RPM > 400`) | Sempre | Mantieni uscita a massa (`LOW`) finché il motore è acceso |
| **FL-04 (`STAT_READY_MODE`)** | Output libero #2 *(verso Opto #4 / GPIO 39)* | `Program Neutral` armato **AND** sistema armato | Nessuna violazione porte/cofano | Mantieni uscita a massa (`LOW`) mentre lo stato `READY_MODE` è valido |
| **FL-05 (`STAT_SECURITY_ALERT`)** | Output libero #3 *(verso Opto #5 / GPIO 32)* | Apertura porta/cofano oppure scatto allarme | Sistema armato o durante Remote Start | Porta uscita a massa (`LOW`) per notifica istantanea su ESP32 + App |
