# Schemi Elettrici di Sistema e di Banco

## 1. Schema Completo Integrazione Veicolo (Suzuki Swift ZC53S EU)

```text
================================================================================
   SUZUKI SWIFT ZC53S (2017-2019 EU PTS)          STADIO PROTEZIONE + CONTROLLER
================================================================================

  [Scatola Fusibili Abitacolo]
   Morsetto +12V Costante (STANDARD MINI / ATM)
         │
         └──[ Add-a-Circuit MINI + Fusibile 3A ]
                   │
                   ▼
             [ Schottky SS34 ]  (Anodo -> Catodo, blocco inversione polarità)
                   │
                   ├───[ TVS SMBJ18A ]───► GND Telaio (bullone nudo < 0.5 Ω)
                   │
                   ├───► [ Pololu D24V22F5 ] ──► +5.0V ──► LilyGO T-A7670E (5V/VIN)
                   │        (8-36V -> 5V)         GND ──► LilyGO GND
                   │
                   └───► [ 100kΩ 1% ] ──┬──► GPIO 36 (VP) [ADC_CAR_BATT]
                                        ├──[ 22kΩ 1% ]──► GND
                                        ├──[ 100 nF  ]──► GND
                                        └──[ Zener 3.3V ]► GND

  ----------------------------------------------------------------------------
  INTERFACCIA OPTOISOLATA (3.3V <-> 12V) & SENSORE FOLLE FISICO
  ----------------------------------------------------------------------------

  LilyGO GPIO 18 (CMD_START) ──[330Ω]──► Opto #1 ──► StarLine Input 1 (Start)
                                           └─► [Contatto Reed Folle NO] ─► GND
                                               (opz. failsafe HW in serie)

  LilyGO GPIO 19 (CMD_STOP)  ──[330Ω]──► Opto #2 ──► StarLine Input 2 (Stop)

  LilyGO GPIO 34 (10kΩ PU)   ◄────────── Opto #3 ◄── StarLine Out 1 (Engine Run)
  LilyGO GPIO 39 (10kΩ PU)   ◄────────── Opto #4 ◄── StarLine Out 2 (Ready Mode)
  LilyGO GPIO 32 (10kΩ PU)   ◄────────── Opto #5 ◄── StarLine Out 3 (Sec. Alert)

  LilyGO GPIO 23 (10kΩ PU)   ◄──[1kΩ]──┬──► Sensore Reed/Hall Folle ──► GND
                                       └──[100nF]──► GND

  ----------------------------------------------------------------------------
  MODULO AUTOMOTIVE STARLINE E96 v2 BT ECO + RMD-5M + BP-06
  ----------------------------------------------------------------------------
  StarLine E96 v2 (2CAN+4LIN) ◄──► CAN-BUS Swift (BCM / Presa OBD-II)
                              ◄──► Switch Cofano + Freno a mano + Porte
                              ───► Modulo RMD-5M ──► Pulsante PTS / Frizione
                              ───► StarLine BP-06 (contiene 2a chiave SENZA batteria)
                                        └─► Bobina attorno pulsante Engine Start-Stop
```

---

## 2. Schema Rapido Banco di Test (Milestone 2 / 3)

```text
  [Alimentatore Banco Regolabile 10V..15V]
         │ (+12V)             │ (GND)
         ▼                    ▼
  [Multimetro in serie mA]  GND Comune
         │
         ▼
  [Stadio Protezione + Pololu 5V + Partitore ADC]
         │
         ▼
  [LilyGO T-A7670E]
    ├── GPIO 18 ──[330Ω]──► LED Verde (CMD_START) ──► GND
    ├── GPIO 19 ──[330Ω]──► LED Rosso (CMD_STOP)  ──► GND
    ├── GPIO 21 ──[330Ω]──► LED Blu   (STATUS)    ──► GND
    ├── GPIO 39 ──[10kΩ PU a 3.3V]──► Switch 1 (READY_MODE)  ──► GND
    ├── GPIO 23 ──[10kΩ PU a 3.3V]──► Switch 2 (NEUTRAL)     ──► GND
    ├── GPIO 34 ──[10kΩ PU a 3.3V]──► Switch 3 (ENGINE_RUN)  ──► GND
    └── GPIO 32 ──[10kΩ PU a 3.3V]──► Switch 4 (SEC_ALERT)   ──► GND
```
