# Hexesoft Inim Bridge

Collega la tua centrale antifurto **Inim Prime** a Home Assistant senza
passare dal cloud. • Connect your **Inim Prime** alarm panel to Home
Assistant without the cloud.

![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]

---

## 🇮🇹 In italiano

### A cosa serve

Fa dialogare la tua centrale **Inim Prime** (modelli PR060, PR120, PR240,
PR500 con firmware 3.x / 4.x) con Home Assistant via MQTT. Dopo averlo
installato e configurato, in Home Assistant trovi **tutte** le entità
della centrale già pronte, senza doverle creare a mano:

- ogni **zona** (sensori di movimento, contatti porta/finestra, antistrappo)
  come sensore binario, con aggiornamento in meno di un secondo
- ogni **area** (Casa, Garage, Esterno, ecc.) come pannello d'allarme da cui
  inserire / disinserire normalmente o in modalità parziale
- ogni **scenario** come comando singolo per attivare o disattivare
  configurazioni predefinite di inserimento
- ogni **uscita** (sirene, luci, moduli domotici) come interruttore
- una cronologia degli **eventi** della centrale pubblicata in tempo reale
  nella sidebar **Attività** di Home Assistant: chi ha inserito/disinserito
  cosa, da quale tastiera e quando, in linguaggio comprensibile
- un pannello **diagnostica** completo con tensioni (rete, batteria, bus),
  guasti, sabotaggi, batteria radio, jamming, mancanza rete, stato GSM
  e internet
- tre pulsanti globali: **Ferma allarmi**, **Cancella telefonate**,
  **Cancella memoria allarme**

### Sicurezza

- Tutto il traffico resta sulla tua **rete locale**: nessun cloud Inim,
  nessun servizio esterno
- La comunicazione con la centrale è **cifrata** nativamente
- **Ogni azione** che modifica lo stato (inserimento, disinserimento,
  scenari, stop allarmi) richiede il **PIN dell'utente** digitato di
  volta in volta nel popup di Home Assistant: il PIN non viene mai
  memorizzato dall'add-on

### Cosa ti serve

1. Una centrale Inim Prime raggiungibile via LAN (interfaccia SmartLAN
   attiva, porta TCP 6004 aperta sul tuo router interno)
2. Un broker MQTT installato in Home Assistant (va bene il popolare
   add-on **Mosquitto broker**)
3. 5 minuti per la configurazione

### Come si installa

I passaggi dettagliati — che PIN usare, che permessi dare all'utente
"HA Bridge" nel software Prime/STUDIO, come aggiungere il repository
in Home Assistant, come configurare l'add-on — sono tutti in
**[DOCS.it.md](https://github.com/hexesoft-stefano-rossi/Hexesoft-Inim/blob/master/DOCS.it.md)**.

---

## 🇬🇧 In English

### What it does

Connects your **Inim Prime** alarm panel (models PR060, PR120, PR240,
PR500 with firmware 3.x / 4.x) to Home Assistant via MQTT. Once installed
and configured, Home Assistant automatically shows **all** panel entities
— no manual YAML editing needed:

- every **zone** (motion sensors, door/window contacts, tamper) as a
  binary sensor, with sub-second refresh
- every **area** (Home, Garage, Perimeter, etc.) as an alarm control
  panel for Away / Home / Disarm
- every **scenario** as a one-tap control to activate predefined arming
  configurations
- every **output** (sirens, lights, home-automation modules) as a switch
- an **event history** of the panel published in real time in the Home
  Assistant **Activity** sidebar: who armed/disarmed what, from which keypad
  and when, in human-readable form
- a full **diagnostics** panel with mains/battery/bus voltages, tamper
  flags, radio jamming, mains loss, GSM and internet status
- three global buttons: **Stop Sirens**, **Cancel Phone Calls**,
  **Reset Alarm Memory**

### Security

- All traffic stays on your **local network**: no Inim cloud, no
  external service
- Communication with the panel uses the panel's **native encryption**
- **Every state-changing action** (arm, disarm, scenarios, stop alarms)
  requires the **user PIN** typed in the Home Assistant popup each time:
  the add-on never stores a user PIN

### Requirements

1. An Inim Prime panel reachable on your LAN (SmartLAN interface
   enabled, TCP port 6004 open on your internal network)
2. An MQTT broker installed in Home Assistant (the popular
   **Mosquitto broker** add-on works fine)
3. 5 minutes for setup

### Installation

Step-by-step instructions — which PIN to use, what permissions to give
the "HA Bridge" user in the Prime/STUDIO software, how to add the
repository to Home Assistant, how to configure the add-on — are all in
**[DOCS.en.md](https://github.com/hexesoft-stefano-rossi/Hexesoft-Inim/blob/master/DOCS.en.md)**.

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
