# 04 — Sicurezza Critica, Normativa Italiana & Aspetti Assicurativi

> [!CAUTION]
> Questo progetto controlla l'avviamento remoto di un'autovettura con **cambio manuale a 5 marce**. Un errore di cablaggio, di programmazione o di procedura può causare danni materiali gravi, lesioni personali o intossicazione mortale da gas di scarico. Leggi e rispetta **ogni singola regola** di questo documento.

---

## 1. Pericolo Mortale — Monossido di Carbonio (CO) e Parcheggi Chiusi

- **VIETATO ASSOLUTAMENTE avviare il motore da remoto all'interno di un garage chiuso, box privato, seminterrato o locale non ventilato.**
  I gas di scarico contengono monossido di carbonio (CO), inodore e letale in pochi minuti, soprattutto se il box è collegato o adiacente ad abitazioni.
- **Uso consentito solo all'aperto (area privata scoperta):** attiva l'avviamento remoto **esclusivamente** quando hai certezza visiva o diretta che il veicolo sia parcheggiato all'aperto in sicurezza.
- **Spegni immediatamente in caso di dubbio:** l'app Android fornisce sempre un comando prioritario **Emergency STOP** funzionante anche senza attendere un nuovo challenge.

---

## 2. Sicurezza Cambio Manuale (Doppia Barriera Obbligatoria)

Avviare un'auto con la marcia inserita può farla avanzare o arretrare incontrollatamente anche col freno a mano tirato. Per impedire fisicamente questo scenario, il sistema implementa **due barriere indipendenti**:

### Barriera 1 — StarLine *Program Neutral* (Reservation Mode)
Alla fine di ogni viaggio, prima di scendere dall'auto:
1. Ferma l'auto, metti il cambio in **folle**, togli il piede dal pedale del freno e **tira saldamente il freno a mano**.
2. Esegui la sequenza di spegnimento configurata (pulsante Start-Stop secondo profilo *Program Neutral*): **il motore resta acceso** grazie a StarLine.
3. Scendi dall'auto, chiudi tutte le portiere e il bagagliaio.
4. Chiudi l'auto con il telecomando: **il motore si spegne**, le serrature si bloccano e StarLine arma lo stato `READY_MODE`.
- **Decadimento automatico:** l'apertura di *qualsiasi* portiera, cofano o bagagliaio, oppure il rilascio del freno a mano, cancella immediatamente `READY_MODE` rendendo impossibile l'avviamento remoto fino al viaggio successivo.

### Barriera 2 — Sensore Fisico di Folle (`SENS_NEUTRAL_PHYS`)
- Un sensore magnetico Reed/Hall impermeabile posizionato sotto la cuffia del cambio verifica la posizione meccanica della leva in **folle**.
- Il firmware ESP32 rifiuta qualsiasi comando `START` se `SENS_NEUTRAL_PHYS` non è attivo.
- Il contatto Reed può inoltre essere cablato **in serie al ritorno di massa di `CMD_START`**, bloccando elettricamente l'impulso di avvio anche in caso di anomalia software.

### Protezioni Aggiuntive StarLine
- **Switch cofano motore obbligatorio:** se il cofano viene aperto (es. manutenzione in officina), qualsiasi avvio remoto è bloccato e un eventuale motore acceso si spegne all'istante.
- **Timeout motore:** spegnimento automatico garantito dopo **10–15 minuti** massimi di funzionamento al minimo.
- **Pedale freno / movimento:** la pressione del freno o il movimento del veicolo interrompe subito la sessione di avvio remoto.

---

## 3. Strategia *Takeover* Keyless (Suzuki Swift ZC53S PTS)

- Impostazione predefinita di sicurezza: **Safe Shutdown on Unlock / Door Open**.
- Quando sblocchi l'auto o apri la portiera per salire a bordo, il motore viene spento in modo controllato dalla centralina; salito al posto guida, avvii normalmente premendo frizione + pulsante `ENGINE START STOP` con la tua chiave principale in tasca.
- Questo evita qualsiasi conflitto con il bloccasterzo elettronico (ESCL) Suzuki e impedisce che terzi possano partire se la porta fosse forzata durante l'avvio remoto.

---

## 4. Normativa Stradale Italiana (Art. 157 Codice della Strada)

- L'**Art. 157, comma 7-bis del Codice della Strada** italiano vieta di *"tenere il motore acceso, durante la sosta del veicolo, allo scopo di mantenere in funzione l'impianto di condizionamento d'aria nel veicolo stesso"* su **strada / suolo pubblico** (con sanzione amministrativa pecuniaria).
- Questo progetto ha finalità esclusivamente **didattiche, sperimentali e d'uso in area privata scoperta**, nel rispetto delle norme vigenti locali e ambientali. L'autore non si assume alcuna responsabilità per utilizzi impropri o non conformi al Codice della Strada.

---

## 5. Nota Trasparente sulla Polizza Assicurativa (Furto & Incendio — 2ª Chiave nel `BP-06`)

> [!WARNING]
> **LEGGI CON ATTENZIONE PRIMA DI INSERIRE LA 2ª CHIAVE NEL MODULO `BP-06`:**
>
> Molte polizze assicurative **Furto e Incendio** in Italia prevedono, in caso di furto totale del veicolo, la clausola contrattuale di **riconsegna di tutte le chiavi originali in dotazione** (tipicamente entrambe le chiavi Keyless fornite all'acquisto).
>
> Anche se nel modulo **StarLine `BP-06`** la scheda della 2ª chiave è conservata **senza batteria CR2032** ed è quindi **elettricamente spenta e inutilizzabile a riposo** (non facilita in alcun modo il furto dell'auto), la sua permanenza fisica all'interno dell'abitacolo comporterebbe che:
> 1. In caso di furto totale del veicolo, la seconda chiave andrebbe persa insieme all'auto.
> 2. La compagnia assicurativa potrebbe contestare la mancata consegna della seconda chiave originale e rifiutare o ridurre l'indennizzo.

### Soluzioni pratiche consigliate
1. **Verifica le condizioni della tua polizza** (clausola riconsegna chiavi / antifurto satellitare-telematico).
2. **Consulta il tuo assicuratore** per eventuale annotazione o deroga scritta.
3. **Opzione migliore se hai la garanzia Furto & Incendio attiva:** fai programmare da un centro specializzato (o concessionaria Suzuki) una **3ª chiave / transponder compatibile** da inserire nel `BP-06`, conservando **entrambe le chiavi originali** al sicuro fuori dall'auto.

---

## 6. Sicurezza della Repository Pubblica

Per mantenere `Perruzz/RemoteStart` pubblica in totale sicurezza:
- **MAI** committare `firmware/include/secrets.h`, `android-app/local.properties`, keystore Android (`.jks`, `.keystore`), certificati privati (`.key`, `.pem`), file `.env`, numero di targa, telaio **VIN**, **IMEI** del modem A7670E o **ICCID / numero telefono** della SIM IoT.
- Usare **sempre** i file `*.example` come riferimento e inserire i segreti di firma APK esclusivamente in **GitHub Secrets** (a partire dalla Milestone 3).
