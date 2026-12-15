# Hexesoft Inim Bridge

Add-on per Home Assistant che collega una centrale **Inim Prime**
(PR060 / PR120 / PR240 / PR500) alla tua casa domotica tramite MQTT.

*Home Assistant add-on that connects an **Inim Prime** alarm panel
(PR060 / PR120 / PR240 / PR500) to your smart home via MQTT.*

Scegli la lingua / Choose your language:

- 🇮🇹 [Italiano](#italiano)
- 🇬🇧 [English](#english)

---

<a id="italiano"></a>

# 🇮🇹 Italiano

Add-on per Home Assistant che collega una centrale antifurto **Inim Prime**
(PR060 / PR120 / PR240 / PR500) alla tua casa domotica tramite MQTT.
Non devi creare a mano nessuna entità: zone, aree, scenari, uscite e
diagnostica compaiono da sole nel tuo Home Assistant leggendo direttamente
la programmazione della centrale.

Chi usa l'antifurto da Home Assistant potrà:
- vedere in tempo reale quali zone (sensori di movimento, contatti porta,
  tamper) sono attive;
- inserire e disinserire singole aree digitando il proprio PIN;
- applicare o togliere gli scenari (es. "Notte", "Fuori casa", "Tutto")
  digitando il proprio PIN;
- fermare le sirene, cancellare le telefonate in uscita o cancellare la
  memoria allarmi — sempre digitando il proprio PIN;
- leggere nella plancia **Attività** di Home Assistant lo storico eventi
  della centrale con lo stesso dettaglio del software Inim (evento,
  maschera, agente, locazione, categoria);
- monitorare 23 stati di diagnostica della centrale (alimentazione,
  batterie, GSM, sabotaggi, guasti, jamming radio, ecc.).

---

## Indice

1. [Prerequisiti](#1-prerequisiti)
2. [Configurazione della centrale (**importante, da fare PRIMA**)](#2-configurazione-della-centrale)
3. [Installazione dell'add-on](#3-installazione-delladd-on)
4. [Configurazione dell'add-on](#4-configurazione-delladd-on)
5. [Cosa compare in Home Assistant](#5-cosa-compare-in-home-assistant)
6. [Come funziona il PIN (modello di sicurezza)](#6-come-funziona-il-pin)
7. [Esempio di dashboard](#7-esempio-di-dashboard)
8. [Cosa NON fa questo add-on](#8-cosa-non-fa-questo-add-on)
9. [Risoluzione problemi](#9-risoluzione-problemi)
10. [Note tecniche per curiosi](#10-note-tecniche-per-curiosi)

---

## 1. Prerequisiti

- Una centrale **Inim Prime** (PR060 / PR120 / PR240 / PR500), firmware
  3.x o 4.x, collegata alla LAN di casa tramite la sua **SmartLAN**.
- Home Assistant OS o Supervised (altre installazioni funzionano, ma
  l'installazione dell'add-on è più semplice in queste due).
- Il broker **MQTT** installato in Home Assistant. Il più comune è
  l'add-on ufficiale **Mosquitto broker**: se non ce l'hai, installalo
  prima di questo (Impostazioni → Add-on → aggiungi "Mosquitto broker").
- Il software **Prime/STUDIO** di Inim (il gestionale che usi per
  programmare la centrale). Ti serve per creare l'utente dedicato
  descritto al punto 2.
- Dalla rete di Home Assistant, la centrale deve rispondere sulla porta
  TCP **6004** (porta standard della SmartLAN Inim). Puoi verificarlo
  anche solo con un `ping` dell'indirizzo IP della centrale dal server
  di Home Assistant.

Avere a portata di mano prima di iniziare:
- indirizzo IP della centrale (es. `192.168.1.50`);
- password della **SmartLAN** (NON è un codice utente — è una password
  separata che l'installatore ha configurato nel menu Rete della centrale);
- i PIN degli utenti Inim di casa — quelli reali, che useranno i membri
  della famiglia per inserire/disinserire l'allarme da Home Assistant.

---

## 2. Configurazione della centrale

Questa sezione è la parte **più importante** di tutta l'installazione.
Serve a creare un codice utente dedicato al bridge, con permessi di **sola
lettura** sulla centrale.

### Perché un utente dedicato?

L'add-on ha bisogno di un codice utente per autenticarsi alla centrale e
poter leggere lo stato (quali aree sono armate, se c'è un allarme, cosa
succede nel log eventi, ecc.). Questo PIN deve essere scritto nel file
di configurazione dell'add-on: diventa visibile a chiunque abbia accesso
ai file di Home Assistant (backup compresi).

Per questo motivo, dalla versione 1.2.0 il bridge usa un modello di
sicurezza "a due livelli":
- Il PIN scritto nella configurazione (che chiamiamo **PIN di sistema**)
  ha permessi di **sola lettura** — non può inserire, disinserire, né
  cambiare niente.
- Tutte le azioni che modificano lo stato dell'allarme richiedono il
  **PIN di un utente vero**, che l'utente digita al momento nel popup
  tastierino di Home Assistant (e che non viene mai memorizzato).

In questo modo, anche se il file di configurazione finisce nelle mani
sbagliate, il PIN che contiene non può fare danni.

### Creare il codice "HA Bridge"

Nel software **Prime/STUDIO**, apri il progetto della tua centrale e vai
in **Centrale → Codici**. Crea un nuovo codice e configuralo così:

**Scheda principale**

- **Descrizione**: `HA Bridge` (o qualsiasi nome tu preferisca).
- **Tipo**: `Utente`.
- **Filtro su aree**: non spuntato.
- **Codice a lunghezza fissa**: come preferisci (indifferente ai fini del
  bridge).
- **Aree** (checkbox a sinistra con i nomi delle tue aree): **spuntale
  tutte**. Spuntare un'area dà a questo codice il diritto di *leggerne
  lo stato*, non di armarla o disarmarla. Senza la spunta, la centrale
  rifiuta di dire anche lo stato di quell'area, e il bridge non potrà
  sincronizzarla.

**Scheda "Dettaglio abilitazioni"**

Spunta **solo queste due** voci:
- ✅ **Menu visualizzazione** — fondamentale: senza questa, la centrale
  non lascia leggere il bitmap degli scenari attivi, e gli scenari in
  Home Assistant si "spengono" da soli dopo pochi secondi.
- ✅ **Menu gestione allarmi** — serve per leggere la memoria allarmi
  nelle aree.

**Tutte le altre devono restare NON spuntate**, in particolare:
- ⬜ Menu inserimenti
- ⬜ Menu attivazioni
- ⬜ Menu di controllo uscite
- ⬜ Menu cambio PIN
- ⬜ Menu impostazione tastiera
- ⬜ Menu funzioni vocali
- ⬜ Menu data/ora
- ⬜ Numeri di telefono
- ⬜ Impostazioni
- ⬜ Richiesta straordinario
- ⬜ Termostato ambientale
- ⬜ Codici
- ⬜ Timers

**Scheda "Abilitazione uscite"**

Tutte le uscite devono essere **NON spuntate**. Questo blocca il codice
"HA Bridge" dal poter comandare qualsiasi uscita, incluse le sirene.

**Scheda "Modifica PIN utente"**

Imposta un PIN numerico di 4-6 cifre, diverso dai PIN degli utenti reali.
Scriviti questo valore: è quello che andrà messo in `inim.pin` nella
configurazione dell'add-on (punto 4).

**Scrittura in centrale**

Dopo aver finito, premi `Scrivi` nel software Prime/STUDIO per inviare
la configurazione aggiornata alla centrale.

### Verifica rapida

Dopo aver creato il codice, se vuoi puoi testarlo alla tastiera della
centrale: digitandolo, il menu utente deve aprire la sola voce
"Visualizzazione" (e, se spunti anche Gestione allarmi, "Gestione
allarmi"). Nessun'altra voce. Se vedi altro, ricontrolla le abilitazioni.

---

## 3. Installazione dell'add-on

In Home Assistant:

1. Vai in **Impostazioni → Add-on → Store add-on**.
2. Menu in alto a destra → **Repository**, incolla l'URL del repository
   dell'add-on Hexesoft e salva.
3. Cerca **"Hexesoft Inim"** nell'elenco e clicca su di esso.
4. Premi **Installa**. L'operazione può richiedere qualche minuto.
5. Non avviarlo ancora: prima bisogna configurarlo (punto 4).

---

## 4. Configurazione dell'add-on

Nella scheda **Configurazione** dell'add-on compili questo modulo:

```yaml
inim:
  host: "192.168.1.50"          # IP della tua centrale
  port: 6004                     # Porta SmartLAN, non toccare
  password: "la_tua_password_smartlan"
  pin: "1234"                    # PIN del codice "HA Bridge" creato al punto 2
  connectiontype: 2              # 1 = Scheda LAN a bordo (nativa, piu' veloce)
                                 # 2 = Scheda PrimeLAN add-on (default, piu' lenta)
                                 # Deve coincidere con la scelta fatta in
                                 # Prime/STUDIO → Impostazioni → Porte di comunicazione
  contactpollinterval: 5         # Ogni quanti secondi il bridge rilegge aree/log
  zonepollintervalms: 1000       # Pausa tra un giro di lettura zone e il successivo

mqtt:
  host: "core-mosquitto"         # Lascia così se usi l'add-on Mosquitto broker
  port: 1883
  username: ""                   # Vuoto se MQTT è anonimo
  password: ""                   # Vuoto se MQTT è anonimo
  basetopic: "inim_bridge"       # Prefisso dei topic MQTT, non toccare
  discoveryprefix: "homeassistant"

systemsettings:
  loglevel: "info"               # "debug" solo in caso di problemi
```

**Spiegazione dei campi che contano davvero**:

- `inim.host`: l'IP della centrale sulla LAN. Lo trovi dal menu
  installatore della centrale oppure dalla pagina DHCP del tuo router.
- `inim.password`: la password della SmartLAN, NON un codice utente. È la
  stessa che l'installatore ha impostato nel menu *Configurazione → Rete
  → Password SmartLAN* della centrale.
- `inim.pin`: il PIN del codice "HA Bridge" che hai creato al punto 2.
  **Non** un PIN reale di casa.
- `inim.contactpollinterval`: ogni quanti secondi il bridge aggiorna lo
  stato delle aree, delle uscite, della diagnostica e legge nuovi eventi
  dal log. 5 secondi è un buon compromesso. Puoi mettere `3` se vuoi
  tempi più reattivi, `10` se preferisci alleggerire il carico sulla
  centrale.
- `inim.zonepollintervalms`: millisecondi di pausa fra un giro di lettura
  delle zone (sensori di movimento, contatti) e il successivo. Il default
  `1000` (1 secondo) è il valore consigliato: la reattività dei sensori
  resta comunque sotto il secondo e la centrale non va in sofferenza.
  Non impostarlo a `0` (vecchio comportamento busy-polling): può far
  resettare le tastiere Inim collegate al bus, specialmente quelle
  lontane dalla centrale dove la tensione bus è già più bassa per
  caduta di linea.
- `systemsettings.loglevel`: `info` in condizioni normali. `debug` solo
  quando stai cercando di capire un problema (produce molto log).

Dopo aver salvato, premi **Avvia** nell'intestazione dell'add-on. Nella
scheda **Registro** devi vedere qualcosa tipo:

```
INFO  | HEXE -> INIM | Connesso a 192.168.1.50:6004
INFO  | INIM -> HEXE | PanelInfo: PR500 fw 4.07 serial XXXXXXXXXX
INFO  | INIM -> HEXE | Trovate 152 zone attive ...
INFO  | INIM -> HEXE | Trovate 7 aree configurate ...
INFO  | INIM -> HEXE | Trovati 12 scenari configurati ...
INFO  | MQTT -> HEXE | Connesso al broker con successo.
```

Se vedi errori di autenticazione, ricontrolla `inim.password` (SmartLAN)
e `inim.pin` (codice HA Bridge). Se vedi timeout di rete, controlla
l'IP e che la porta 6004 sia raggiungibile.

---

## 5. Cosa compare in Home Assistant

Dopo l'avvio, nel giro di 10-20 secondi, nelle **Impostazioni → Dispositivi
e Servizi → MQTT** vedrai apparire tanti dispositivi.

### Il device "Hexesoft Inim Bridge"

È il device padre. Al suo interno trovi:

**Comandi globali (tutti richiedono PIN utente)**
- `lock.stop_sirene` — **Ferma allarmi**: clicca il lucchetto, digita il
  tuo PIN, l'azione parte e il lucchetto si "richiude" da solo.
- `lock.cancella_telefonate` — **Cancella telefonate**: svuota la coda
  delle chiamate PSTN/GSM che la centrale sta tentando di fare.
- `lock.reset_memoria_allarmi` — **Cancella memoria allarme**: azzera i
  flag di "memoria allarme" / "memoria sabotaggio" su tutte le aree.

**Scenari (uno per coppia On X / Off X configurata in centrale)**

Gli scenari che l'installatore ha configurato in centrale a coppie "On X"
+ "Off X" (es. "On Notte" / "Off Notte", "On Tutto" / "Off Tutto")
compaiono come entità `lock.hexesoft_inim_bridge_<nome>`:
- Lucchetto **chiuso** = scenario applicato.
- Lucchetto **aperto** = scenario revertito.
- Clic sul lucchetto apre il tastierino PIN; dopo che digiti il tuo PIN
  utente la centrale esegue lo scenario e lo stato cambia di conseguenza.

Esempi di entity id (il nome dipende da come hai chiamato lo scenario in
centrale):
- `lock.hexesoft_inim_bridge_tutto`
- `lock.hexesoft_inim_bridge_notte`
- `lock.hexesoft_inim_bridge_esterno_1`

**Storico eventi della centrale (automatico, in tempo reale)**
- Un'entità `event.inim_evento_log` che pubblica **ogni nuovo evento**
  registrato dalla centrale (allarmi, inserimenti, scenari, codici
  riconosciuti, test periodici, chiamate telefoniche, guasti, ecc.)
  direttamente nella sidebar **Attività** di Home Assistant.
- Ogni riga mostra l'icona scudo, l'orario e una descrizione ricca del
  tipo *"Applicazione scenario: Off Esterno 1"* o *"Codice riconosciuto:
  Stefano - Da remoto"*: lo stesso dettaglio che si vede nel software
  Inim Prime, senza bisogno di aprire il popup.
- Il bridge polla la centrale ogni `contactpollinterval` secondi (default
  5). Il polling è leggero: viene scaricato l'EEPROM eventi solo quando
  ne ci sono di nuovi.
- Al primo avvio del bridge viene memorizzato il puntatore corrente e
  **non vengono pubblicati** eventi storici: solo da quel momento in poi
  tutto il nuovo compare in Attività.

**Diagnostica (23 sensori)**

Sotto il device Bridge trovi i sensori diagnostici organizzati in:
- *Alimentazione*: tensione rete, tensione batteria, tensione bus,
  corrente bus, batteria bassa, batteria wireless bassa, mancanza rete,
  guasto alimentatore.
- *Comunicazioni*: internet connesso, evento scomparsa internet.
  (Lo stato del modulo GSM/4G e della linea telefonica sta nel device
  dedicato "Inim Nexus", non più qui.)
- *Sabotaggi / guasti*: tamper scomparsa, tamper antistrappo, tamper
  antiapertura, sensore wireless scomparso, jamming radio, problema
  tastiere radio, guasto zona, guasto sirena, sensore sporco, ponticello
  di servizio, centrale in programmazione.

**Diagnostica del ponte stesso**
- `sensor.poll_cycle_time` — millisecondi dell'ultimo ciclo di polling
  zone (utile per capire se il ponte sta dialogando reattivamente).
- `sensor.poll_metadata_time` — millisecondi dell'ultimo ciclo di polling
  metadata (aree, uscite, log, diagnostica).

**Pulsante di manutenzione**
- `button.rimuovi_tutto` — pulisce dal broker MQTT tutte le entità
  pubblicate dal bridge. Usalo solo se devi reinstallare da zero o
  rinominare la centrale. Richiede riavvio dell'add-on dopo averlo
  premuto.

### Un device per ogni area

Ogni area che l'installatore ha configurato in centrale (es. "Casa 1",
"Garage", "Esterno 1") diventa un `alarm_control_panel.area_<nome>`:
- Richiede il PIN **sia per inserire** sia per disinserire.
- Mostra come modi disponibili *Fuori casa (ARM_AWAY)* e, solo per le
  aree che la programmazione della centrale mette anche in "Parziale",
  *In casa (ARM_HOME)*. Il rilevamento è automatico leggendo la tabella
  degli scenari di inserimento: non devi configurare niente a mano.
- Lo stato è uno fra *Disattivo*, *Fuori casa* (Totale), *In casa*
  (Parziale), *Allarme in corso*.

### Un device per ogni zona

Ogni zona (sensore di movimento, contatto porta, tamper) diventa un
`binary_sensor` di tipo "motion":
- Stato *ON* quando la zona è "aperta" o rilevata.
- Stato *OFF* quando è a riposo.
- Reattività sotto il secondo perché il bridge ha una connessione TCP
  dedicata al polling delle zone.

Dalla 1.2.10 lo stesso device contiene anche un `lock` **"Esclusione"**
(sotto la sezione Configurazione del device):

- **Lucchetto chiuso (LOCKED) = zona inclusa** (scudo attivo, sorvegliata).
- **Lucchetto aperto (UNLOCKED) = zona esclusa** (ignorata in allarme).

Toccando il lucchetto HA apre il **tastierino PIN**: ogni esclusione e
ogni inclusione richiedono il codice. Il bridge inoltra quel PIN alla
centrale senza mai sostituirlo col PIN di sistema dell'add-on.

**Chi può escludere le zone dipende dai permessi dell'utente in centrale.**
In Inim Prime l'esclusione zone e' un permesso dedicato (nella scheda
dell'utente, fra le abilitazioni / menu accessibili). Tipicamente solo
l'installatore e gli utenti di tipo *master* ce l'hanno, gli utenti base
no. Se digiti un PIN di un utente SENZA quel permesso, la centrale
accetta formalmente la richiesta ma non applica il bypass: in HA il
lucchetto torna subito a LOCKED al ciclo di polling successivo. Nessun
PIN "generico" di HA puo' compromettere il perimetro: e' sempre la
centrale a controllare i permessi del codice usato.

Lo stato del lock lo pubblica il bridge leggendolo dal flag real-time
della centrale (non e' ottimistico), quindi resta allineato anche quando
escludi/includi da tastiera.

### Un device per ogni uscita

Ogni uscita (relè onboard, uscite su bus) diventa un `switch`:
- Puoi accenderla/spegnerla manualmente.
- Lo stato ON/OFF rispecchia quello reale della centrale.

> **Nota**: nel modello di sicurezza 1.2.0+ gli switch uscita NON
> richiedono PIN per essere comandati, perché l'add-on non li protegge
> con tastierino. Se nella tua centrale certe uscite sono sensibili
> (es. sirene, elettroserrature) puoi dichiarare un codice bridge
> addizionale che ne blocca il comando, oppure gestirle con una
> automazione HA che chiede conferma.

---

## 6. Come funziona il PIN

Dalla versione 1.2.0 ogni azione che modifica lo stato della centrale
richiede il PIN di un utente vero, inserito al momento. Il PIN **non
viene mai memorizzato** da Home Assistant né dall'add-on: viene
intercettato dal popup, passato alla centrale che lo valida contro la sua
tabella codici, e poi scartato.

**Chi digita cosa**

- Inserire o disinserire un'area → popup PIN → digita il tuo PIN Inim.
- Applicare o revertire uno scenario → popup PIN → digita il tuo PIN.
- Ferma allarmi / Cancella telefonate / Cancella memoria → popup PIN →
  digita il tuo PIN.

**Chi può fare cosa**

I permessi li controlla la centrale, NON Home Assistant. Se Mario ha un
PIN che può armare Casa 1 ma non Garage, cliccando "Fuori casa" sul
Garage digiterà il suo PIN e la centrale rifiuterà il comando (con
registrazione nel log "codice errato"). Il bridge si limita a passare
il PIN; la centrale decide.

Ogni azione viene tracciata nel log della centrale col **nome dell'utente
vero** (quello del PIN digitato), non genericamente col nome del bridge.

**Popup tastierino in HA**

- Perché il popup compaia, nelle tile delle aree devi usare la feature
  `alarm-modes`. Vedi l'esempio di dashboard al punto 7.
- Per gli scenari e i comandi globali (lock entity), il popup è
  automatico: cliccare il lucchetto apre direttamente il tastierino.

---

## 7. Esempio di dashboard

Esempio minimale di una vista "Antifurto" con aree, scenari e comandi
centrale. Richiede Home Assistant 2024.11 o successivo per il popup
tastierino sulle features.

```yaml
views:
  - title: Antifurto
    path: antifurto
    type: sections
    icon: mdi:shield-home
    sections:
      - type: grid
        cards:
          - type: heading
            heading: Aree
          - type: tile
            entity: alarm_control_panel.area_casa_1
            name: Casa 1
            features:
              - type: alarm-modes
                modes:
                  - armed_away
                  - armed_home
          - type: tile
            entity: alarm_control_panel.area_garage
            name: Garage
            features:
              - type: alarm-modes
                modes:
                  - armed_away

      - type: grid
        cards:
          - type: heading
            heading: Scenari
          - type: tile
            entity: lock.hexesoft_inim_bridge_tutto
            name: Tutto
            icon: mdi:shield-lock
          - type: tile
            entity: lock.hexesoft_inim_bridge_notte
            name: Notte
            icon: mdi:weather-night

      - type: grid
        cards:
          - type: heading
            heading: Comandi centrale
          - type: tile
            entity: lock.stop_sirene
            name: Ferma allarmi
            icon: mdi:volume-off
            color: red
          - type: tile
            entity: lock.cancella_telefonate
            name: Cancella telefonate
            icon: mdi:phone-off
          - type: tile
            entity: lock.reset_memoria_allarmi
            name: Cancella memoria allarme
            icon: mdi:bell-off
```

---

## 8. Cosa NON fa questo add-on

- Non gestisce i termostati Inim (esistono nelle centrali Prime ma sono
  fuori scope antifurto).
- Non gestisce chiavi di prossimità o contatti RFID come entità separate
  — vengono però usate per etichettare i loro eventi nel log storico.
- Non permette di modificare PIN, utenti o programmazione della centrale
  da Home Assistant.
- Non comunica con servizi cloud di terze parti (Inim Cloud o altri).
  Il bridge parla solo con la tua centrale in LAN e con il tuo broker
  MQTT in LAN.
- Non richiede modifiche alla programmazione della centrale oltre alla
  creazione del codice "HA Bridge" descritto al punto 2.

---

## 9. Risoluzione problemi

### L'add-on non si avvia o si scollega

Guarda nella scheda **Registro** dell'add-on. Gli errori più comuni:

- `Autenticazione fallita` → `inim.password` sbagliata. È la password
  SmartLAN, non un PIN.
- `Timeout` / `host unreachable` → l'IP della centrale è sbagliato o
  la centrale non è raggiungibile. Controlla con `ping`.
- `PIN non valido` → il PIN nel `config.yaml` non è stato riconosciuto
  dalla centrale. Verifica che il codice "HA Bridge" esista nella
  centrale e che il PIN coincida.

### Vedo "Entità non trovata" in dashboard

Succede se cambi l'entity_id lato dashboard senza allineare il backend,
o se l'entità è stata rimossa. Controlla in **Impostazioni → Dispositivi
e Servizi → MQTT** quali entità il bridge ha effettivamente registrato,
e correggi il tuo YAML di dashboard di conseguenza.

### Gli scenari si "spengono" da soli dopo pochi secondi

Il codice "HA Bridge" non ha i permessi di **lettura** sugli scenari
attivi. Torna al punto 2 e verifica che nelle *Abilitazioni* del codice
sia spuntato **"Menu visualizzazione"** (voce indispensabile).

### Il popup PIN non compare quando clicco "Fuori casa"

Succede se il tile nella tua dashboard non ha le `features: alarm-modes`
oppure se la tua versione di Home Assistant è anteriore alla 2024.11
(il popup tastierino sui pulsanti feature è stato introdotto in quella
versione). Soluzioni:
- aggiornare HA all'ultima versione;
- oppure, in dashboard, cambiare `type: tile` in `type: alarm-panel`
  (card dedicata, mostra il tastierino sempre visibile, ma occupa più
  spazio).

### Un'azione viene rifiutata ("Codice errato" nel log)

Succede quando il PIN digitato dall'utente non ha i permessi per fare
quella specifica azione (es. Mario tenta di disarmare Casa 3 ma non ha
quell'area tra le sue). Quella politica è decisa in centrale, non dal
bridge: per cambiarla modifica i permessi dell'utente nel software
Prime/STUDIO.

### Voglio reinstallare da zero

Premi il button `Rimuovi Tutto` sotto il device Bridge in Home Assistant
→ attendi 5 secondi → riavvia l'add-on. Tutte le entità vengono
ricreate dalla discovery.

---

## 10. Note tecniche per curiosi

Questa sezione è per chi vuole farsi un'idea di come lavora il bridge.
Non è necessaria per usarlo.

**Due connessioni separate alla centrale**: il bridge dialoga con la
centrale aprendo due canali di rete distinti. Uno è riservato al
controllo continuo dello stato delle zone (sensori di movimento,
contatti), l'altro gestisce tutto il resto (comandi di inserimento /
disinserimento, scenari, lettura degli eventi, diagnostica). Grazie a
questa divisione la reattività dei sensori resta sotto il secondo anche
mentre l'add-on sta facendo operazioni più lunghe sull'altro canale.

**Autenticazione**: ogni azione che modifica lo stato della centrale
(inserimento, disinserimento, applicazione di uno scenario, fermata
delle sirene, cancellazione memoria) viene inviata insieme al PIN
dell'utente che l'ha richiesta — quello che viene digitato nel popup
tastierino di Home Assistant. È la centrale a validare quel PIN e a
decidere se l'utente ha i permessi per fare quella specifica azione.
Il PIN scritto nella configurazione dell'add-on (il PIN del codice
"HA Bridge") viene invece usato solo per le letture periodiche (stato
delle aree, scenari attivi, eventi nel log, diagnostica), e non è in
grado di modificare nulla — per questo si consiglia di crearlo come
service account di sola lettura (vedi punto 2).

**Riconnessione automatica**: tutte le connessioni (verso la centrale
e verso il broker MQTT) hanno riconnessione automatica con tentativi a
cadenza crescente. Se la centrale si rende temporaneamente non
raggiungibile — perché l'installatore ne sta aggiornando la
programmazione, perché sta facendo un riavvio o per un problema di
rete — il bridge aspetta e riprova finché non torna disponibile, senza
che tu debba intervenire. Se cade il broker MQTT, tutte le entità
pubblicate dal bridge compaiono come "non disponibili" in Home
Assistant; tornano disponibili da sole alla riconnessione.

---

## Supporto

Per problemi non risolti dal punto 9: apri una issue nel repository
dell'add-on allegando le righe pertinenti della scheda **Registro**. Se
riporti un bug di comportamento, imposta `systemsettings.loglevel: debug`
per qualche minuto prima di catturare il log — contiene molti più
dettagli diagnostici.

[⬆ Torna all'inizio](#hexesoft-inim-bridge)

---

<a id="english"></a>

# 🇬🇧 English

Home Assistant add-on that connects an **Inim Prime** alarm panel
(PR060 / PR120 / PR240 / PR500) to your smart home via MQTT.
You don't need to create any entity by hand: zones, areas, scenarios,
outputs and diagnostics appear automatically in Home Assistant by reading
the configuration directly from the panel.

From Home Assistant you can:
- see in real time which zones (motion sensors, door contacts, tampers)
  are active;
- arm and disarm individual areas by entering your own PIN;
- apply or revert scenarios (e.g. "Night", "Away", "All") by entering
  your own PIN;
- stop the sirens, cancel outgoing phone calls, clear the alarm memory —
  always by entering your own PIN;
- browse the panel event history in the Home Assistant **Activity**
  sidebar, published in real time with the same level of detail as the
  official Inim software (event, mask, agent, location, category);
- monitor 23 diagnostic states of the panel (power supply, batteries,
  GSM, tampers, faults, radio jamming, etc.).

---

## Index

1. [Prerequisites](#1-prerequisites)
2. [Panel configuration (**important, do this FIRST**)](#2-panel-configuration)
3. [Add-on installation](#3-add-on-installation)
4. [Add-on configuration](#4-add-on-configuration)
5. [What shows up in Home Assistant](#5-what-shows-up-in-home-assistant)
6. [How the PIN works (security model)](#6-how-the-pin-works)
7. [Example dashboard](#7-example-dashboard)
8. [What this add-on does NOT do](#8-what-this-add-on-does-not-do)
9. [Troubleshooting](#9-troubleshooting)
10. [Technical notes for the curious](#10-technical-notes-for-the-curious)

---

## 1. Prerequisites

- An **Inim Prime** panel (PR060 / PR120 / PR240 / PR500), firmware
  3.x or 4.x, connected to your home LAN via its **SmartLAN** board.
- Home Assistant OS or Supervised (other setups work too, but add-on
  installation is simpler on these two).
- The **MQTT** broker installed in Home Assistant. The most common is
  the official **Mosquitto broker** add-on: if you don't have it,
  install it before this one (Settings → Add-ons → add "Mosquitto broker").
- The **Prime/STUDIO** software from Inim (the management tool used to
  program the panel). You need it to create the dedicated user described
  in step 2.
- From the Home Assistant network, the panel must respond on TCP port
  **6004** (Inim SmartLAN standard port). You can verify this with a
  simple `ping` of the panel IP from the Home Assistant host.

Keep these handy before you start:
- IP address of the panel (e.g. `192.168.1.50`);
- **SmartLAN password** (this is NOT a user code — it is a separate
  password that the installer has configured in the Network menu of the
  panel);
- the PINs of the Inim users at home — the real ones that family members
  will use to arm/disarm the alarm from Home Assistant.

---

## 2. Panel configuration

This is the **most important** section of the whole install. The goal
is to create a dedicated user code for the bridge, with **read-only**
permissions on the panel.

### Why a dedicated user?

The add-on needs a user code to authenticate against the panel in order
to read state (which areas are armed, whether there is an alarm, what is
happening in the event log, etc.). This PIN must be written in the
add-on configuration file: it becomes visible to anyone with access to
the Home Assistant files (backups included).

For this reason, since version 1.2.0 the bridge uses a "two-tier"
security model:
- The PIN in the configuration (which we call **system PIN**) has
  **read-only** permissions — it cannot arm, disarm or change anything.
- Every action that changes the alarm state requires the **PIN of a
  real user**, which the user enters at the moment in the Home
  Assistant keypad popup (and which is never stored).

This way, even if the configuration file ends up in the wrong hands,
the PIN inside it cannot do any damage.

### Create the "HA Bridge" code

In the **Prime/STUDIO** software, open your panel project and go to
**Panel → Codes**. Create a new code and configure it like this:

**Main tab**

- **Description**: `HA Bridge` (or any name you prefer).
- **Type**: `User`.
- **Area filter**: unchecked.
- **Fixed-length code**: as you prefer (does not affect the bridge).
- **Areas** (checkboxes on the left with your area names): **check them
  all**. Ticking an area gives this code the right to *read its state*,
  NOT to arm or disarm it. Without the tick, the panel refuses to even
  report that area's state, and the bridge cannot sync it.

**"Permissions detail" tab**

Tick **only these two** entries:
- ✅ **View menu** — essential: without it the panel does not allow
  reading the active scenarios bitmap, and scenarios in Home Assistant
  "turn off" by themselves after a few seconds.
- ✅ **Alarm management menu** — needed to read the alarm memory of
  the areas.

**All the others must remain UNCHECKED**, in particular:
- ⬜ Arm menu
- ⬜ Activations menu
- ⬜ Output control menu
- ⬜ PIN change menu
- ⬜ Keypad setup menu
- ⬜ Voice functions menu
- ⬜ Date/time menu
- ⬜ Phone numbers
- ⬜ Settings
- ⬜ Overtime request
- ⬜ Thermostat
- ⬜ Codes
- ⬜ Timers

**"Output enabling" tab**

All outputs must be **UNCHECKED**. This prevents the "HA Bridge" code
from commanding any output, sirens included.

**"User PIN change" tab**

Set a 4-6 digit numeric PIN, different from the PINs of the real users.
Write this value down: it is what you will put in `inim.pin` in the
add-on configuration (step 4).

**Write to panel**

When done, click `Write` in Prime/STUDIO to push the updated
configuration to the panel.

### Quick check

After creating the code, you can test it on the panel keypad: typing it
should open the user menu with only the "View" entry (and, if you also
ticked Alarm management, "Alarm management"). Nothing else. If you see
more, double-check the permissions.

---

## 3. Add-on installation

In Home Assistant:

1. Go to **Settings → Add-ons → Add-on store**.
2. Top-right menu → **Repositories**, paste the Hexesoft add-on
   repository URL and save.
3. Search for **"Hexesoft Inim"** in the list and click on it.
4. Press **Install**. It may take a few minutes.
5. Do not start it yet: first configure it (step 4).

---

## 4. Add-on configuration

On the **Configuration** tab of the add-on fill in this form:

```yaml
inim:
  host: "192.168.1.50"              # IP of your panel
  port: 6004                         # SmartLAN port, don't change
  password: "your_smartlan_password"
  pin: "1234"                        # PIN of the "HA Bridge" code created in step 2
  connectiontype: "primelan_addon"   # "lan_a_bordo"    = onboard LAN (native, faster)
                                     # "primelan_addon" = PrimeLAN add-on board (default, slower)
                                     # Must match what you chose in
                                     # Prime/STUDIO → Settings → Communication ports
  contactpollinterval: 5             # Seconds between each metadata refresh
  zonepollintervalms: 1000           # Milliseconds between zone polling loops

mqtt:
  host: "core-mosquitto"             # Leave as-is if you use the Mosquitto broker add-on
  port: 1883
  username: ""                       # Empty if MQTT is anonymous
  password: ""                       # Empty if MQTT is anonymous
  basetopic: "inim_bridge"           # MQTT topic prefix, don't change
  discoveryprefix: "homeassistant"

systemsettings:
  loglevel: "info"                   # "debug" only when troubleshooting
```

**Explanation of the fields that actually matter**:

- `inim.host`: the panel IP on the LAN. Find it in the panel installer
  menu or in your router DHCP page.
- `inim.password`: the SmartLAN password, NOT a user code. It is the
  same one the installer set in the panel's *Setup → Network → SmartLAN
  password* menu.
- `inim.pin`: the PIN of the "HA Bridge" code you created in step 2.
  **Not** a real user PIN.
- `inim.contactpollinterval`: seconds between each metadata refresh of
  areas, outputs, diagnostics and new events from the log. 5 seconds
  is a good trade-off. You can use `3` for snappier updates, `10` to
  lighten the load on the panel.
- `inim.zonepollintervalms`: milliseconds of pause between one zone
  polling round (motion sensors, contacts) and the next. The default
  `1000` (1 second) is the recommended value: sensor reactivity stays
  under one second and the panel does not struggle. Do NOT set it to
  `0` (old busy-polling behaviour): it can reset the Inim keypads
  connected to the bus, especially the ones far from the panel where
  the bus voltage is already lower due to line drop.
- `systemsettings.loglevel`: `info` under normal operation. Use `debug`
  only when investigating a problem (produces a lot of log).

After saving, press **Start** in the add-on header. In the **Log** tab
you should see something like:

```
INFO  | HEXE -> INIM | Connected to 192.168.1.50:6004
INFO  | INIM -> HEXE | PanelInfo: PR500 fw 4.07 serial XXXXXXXXXX
INFO  | INIM -> HEXE | Found 152 active zones ...
INFO  | INIM -> HEXE | Found 7 configured areas ...
INFO  | INIM -> HEXE | Found 12 configured scenarios ...
INFO  | MQTT -> HEXE | Connected to broker successfully.
```

If you see authentication errors, double-check `inim.password` (SmartLAN)
and `inim.pin` (HA Bridge code). If you see network timeouts, check the
IP and that port 6004 is reachable.

---

## 5. What shows up in Home Assistant

After the add-on starts, within 10-20 seconds, in **Settings → Devices
& Services → MQTT** you will see several devices appear.

### The "Hexesoft Inim Bridge" device

This is the parent device. Inside you will find:

**Global commands (all require a user PIN)**
- `lock.stop_sirene` — **Stop alarms**: tap the lock, enter your PIN,
  the action runs and the lock "closes" by itself.
- `lock.cancella_telefonate` — **Cancel phone calls**: empties the
  queue of PSTN/GSM calls the panel is trying to make.
- `lock.reset_memoria_allarmi` — **Clear alarm memory**: resets the
  "alarm memory" / "tamper memory" flags on all areas.

**Scenarios (one per On X / Off X pair configured in the panel)**

The scenarios the installer configured in the panel in pairs "On X" +
"Off X" (e.g. "On Night" / "Off Night", "On All" / "Off All") appear
as `lock.hexesoft_inim_bridge_<name>` entities:
- Lock **closed** = scenario applied.
- Lock **open** = scenario reverted.
- Tapping the lock opens the PIN keypad; after you type your user PIN
  the panel runs the scenario and the state updates accordingly.

Example entity ids (the name depends on how you named the scenario in
the panel):
- `lock.hexesoft_inim_bridge_tutto`
- `lock.hexesoft_inim_bridge_notte`
- `lock.hexesoft_inim_bridge_esterno_1`

**Panel event history (automatic, real time)**
- An `event.inim_evento_log` entity that publishes **every new event**
  logged by the panel (alarms, arm/disarm, scenarios, recognised codes,
  periodic tests, phone calls, faults, etc.) straight into the Home
  Assistant **Activity** sidebar.
- Each row shows the shield icon, the time and a rich description such
  as *"Apply scenario: Off Esterno 1"* or *"Recognised code: Stefano - Da
  remoto"*: the same level of detail as the Inim Prime software, with no
  need to open the popup.
- The bridge polls the panel every `contactpollinterval` seconds (default
  5). Polling is lightweight: the events EEPROM is downloaded only when
  there are new entries.
- At first bridge start-up the current log pointer is captured and **no
  historical events are published**: only events that happen from that
  moment on will appear in Activity.

**Diagnostics (23 sensors)**

Under the Bridge device you will find diagnostic sensors organised as:
- *Power supply*: mains voltage, battery voltage, bus voltage, bus
  current, low battery, low wireless battery, mains failure, PSU fault.
- *Communications*: internet connected, internet disappearance event.
  (The GSM/4G module status and the phone line sit on the dedicated
  "Inim Nexus" device, not here anymore.)
- *Tampers / faults*: tamper missing, tamper detach, tamper open,
  wireless sensor missing, radio jamming, radio keypad issue, zone
  fault, siren fault, dusty sensor, service jumper, panel in
  programming mode.

**Bridge-internal diagnostics**
- `sensor.poll_cycle_time` — milliseconds of the last zone polling
  cycle (useful to check that the bridge is responsive).
- `sensor.poll_metadata_time` — milliseconds of the last metadata
  polling cycle (areas, outputs, log, diagnostics).

**Maintenance button**
- `button.rimuovi_tutto` — clears from the MQTT broker every entity
  published by the bridge. Use it only if you need to reinstall from
  scratch or rename the panel. Requires an add-on restart after
  pressing it.

### One device per area

Every area the installer configured in the panel (e.g. "House 1",
"Garage", "Outside 1") becomes an `alarm_control_panel.area_<name>`:
- Requires a PIN **both to arm and to disarm**.
- Shows as available modes *Away (ARM_AWAY)* and, only for the areas
  that the panel programming also marks as "Partial", *Home (ARM_HOME)*.
  Detection is automatic by reading the arming-scenario table: you
  don't need to configure anything by hand.
- The state is one of *Disarmed*, *Away* (Total), *Home* (Partial),
  *Alarm triggered*.

### One device per zone

Every zone (motion sensor, door contact, tamper) becomes a `motion`
`binary_sensor`:
- State *ON* when the zone is "open" or triggered.
- State *OFF* when at rest.
- Sub-second reactivity because the bridge has a dedicated TCP
  connection for zone polling.

Since 1.2.10 the same device also contains a **"Bypass"** `lock`
(under the device Configuration section):

- **Closed lock (LOCKED) = zone included** (shield active, monitored).
- **Open lock (UNLOCKED) = zone bypassed** (ignored in alarm).

Tapping the lock opens the **PIN keypad**: every bypass and every
include requires a code. The bridge forwards that PIN to the panel
without ever substituting the add-on system PIN.

**Who can bypass zones depends on the user permissions in the panel.**
In Inim Prime zone bypassing is a dedicated permission (in the user
card, among the accessible permissions / menus). Typically only the
installer and *master*-type users have it, base users do not. If you
type a PIN of a user WITHOUT that permission, the panel formally
accepts the request but does not apply the bypass: in HA the lock
returns to LOCKED on the next polling cycle. No "generic" HA PIN can
compromise the perimeter: the panel always controls the permissions
of the code used.

The lock state is published by the bridge reading it from the panel's
real-time flag (it is not optimistic), so it stays aligned even when
you bypass/include from the keypad.

### One device per output

Every output (onboard relay, bus outputs) becomes a `switch`:
- You can turn it on/off manually.
- The ON/OFF state mirrors the real panel state.

> **Note**: in the 1.2.0+ security model output switches do NOT require
> a PIN to be commanded, because the add-on does not protect them with
> the keypad. If in your panel some outputs are sensitive (e.g. sirens,
> electric strikes) you can declare an additional bridge code that
> blocks their command, or handle them with a HA automation that asks
> for confirmation.

---

## 6. How the PIN works

Since version 1.2.0 every action that changes the panel state requires
the PIN of a real user, entered at the moment. The PIN **is never
stored** by Home Assistant nor by the add-on: it is intercepted by the
popup, passed to the panel which validates it against its code table,
and then discarded.

**Who types what**

- Arming or disarming an area → PIN popup → type your Inim PIN.
- Applying or reverting a scenario → PIN popup → type your PIN.
- Stop alarms / Cancel phone calls / Clear memory → PIN popup →
  type your PIN.

**Who can do what**

Permissions are controlled by the panel, NOT by Home Assistant. If Mario
has a PIN that can arm House 1 but not the Garage, clicking "Away" on
the Garage will send his PIN and the panel will reject the command
(logged as "wrong code"). The bridge only forwards the PIN; the panel
decides.

Every action is logged in the panel with the **real user's name** (the
owner of the typed PIN), not generically under the bridge name.

**PIN keypad popup in HA**

- For the popup to appear, the area tiles must use the `alarm-modes`
  feature. See the dashboard example in step 7.
- For scenarios and global commands (lock entities) the popup is
  automatic: tapping the lock opens the keypad directly.

---

## 7. Example dashboard

Minimal example of an "Alarm" view with areas, scenarios and panel
commands. Requires Home Assistant 2024.11 or later for the keypad
popup on features.

```yaml
views:
  - title: Alarm
    path: alarm
    type: sections
    icon: mdi:shield-home
    sections:
      - type: grid
        cards:
          - type: heading
            heading: Areas
          - type: tile
            entity: alarm_control_panel.area_casa_1
            name: House 1
            features:
              - type: alarm-modes
                modes:
                  - armed_away
                  - armed_home
          - type: tile
            entity: alarm_control_panel.area_garage
            name: Garage
            features:
              - type: alarm-modes
                modes:
                  - armed_away

      - type: grid
        cards:
          - type: heading
            heading: Scenarios
          - type: tile
            entity: lock.hexesoft_inim_bridge_tutto
            name: All
            icon: mdi:shield-lock
          - type: tile
            entity: lock.hexesoft_inim_bridge_notte
            name: Night
            icon: mdi:weather-night

      - type: grid
        cards:
          - type: heading
            heading: Panel commands
          - type: tile
            entity: lock.stop_sirene
            name: Stop alarms
            icon: mdi:volume-off
            color: red
          - type: tile
            entity: lock.cancella_telefonate
            name: Cancel phone calls
            icon: mdi:phone-off
          - type: tile
            entity: lock.reset_memoria_allarmi
            name: Clear alarm memory
            icon: mdi:bell-off
```

---

## 8. What this add-on does NOT do

- Does not manage Inim thermostats (they exist in Prime panels but are
  outside alarm scope).
- Does not manage proximity keys or RFID contacts as separate entities
  — they are still used to label their events in the history log.
- Does not allow changing PINs, users or panel programming from Home
  Assistant.
- Does not talk to any third-party cloud service (Inim Cloud or others).
  The bridge only talks to your panel on the LAN and to your MQTT
  broker on the LAN.
- Does not require any change to the panel programming beyond creating
  the "HA Bridge" code described in step 2.

---

## 9. Troubleshooting

### The add-on does not start or disconnects

Look at the add-on **Log** tab. The most common errors:

- `Authentication failed` → `inim.password` is wrong. It is the
  SmartLAN password, not a PIN.
- `Timeout` / `host unreachable` → the panel IP is wrong or the panel
  is not reachable. Check with `ping`.
- `Invalid PIN` → the PIN in `config.yaml` is not recognised by the
  panel. Verify that the "HA Bridge" code exists in the panel and that
  the PIN matches.

### I see "Entity not found" in a dashboard

Happens if you changed the entity_id on the dashboard side without
aligning the backend, or if the entity has been removed. Check in
**Settings → Devices & Services → MQTT** which entities the bridge has
actually registered, and update your dashboard YAML accordingly.

### Scenarios "turn off" by themselves after a few seconds

The "HA Bridge" code lacks **read** permissions on active scenarios.
Go back to step 2 and verify that in the code *Permissions* the entry
**"View menu"** is ticked (this entry is mandatory).

### The PIN popup does not appear when I click "Away"

Happens if the tile on your dashboard does not have the `features:
alarm-modes` block or if your Home Assistant version is older than
2024.11 (the keypad popup on feature buttons was introduced in that
version). Fixes:
- update HA to the latest version;
- or, in the dashboard, change `type: tile` to `type: alarm-panel`
  (dedicated card, always visible keypad, but takes more space).

### An action is rejected ("Wrong code" in the log)

Happens when the PIN entered by the user does not have the permissions
for that specific action (e.g. Mario tries to disarm House 3 but that
area is not among his). That policy is decided by the panel, not by
the bridge: to change it, edit the user permissions in Prime/STUDIO.

### I want to reinstall from scratch

Press the `Remove All` button under the Bridge device in Home Assistant
→ wait 5 seconds → restart the add-on. All entities are recreated by
discovery.

---

## 10. Technical notes for the curious

This section is for people who want to get an idea of how the bridge
works. It is not needed to use it.

**Two separate connections to the panel**: the bridge talks to the
panel by opening two distinct network channels. One is reserved for
continuous zone state monitoring (motion sensors, contacts), the other
handles everything else (arm / disarm commands, scenarios, event
reading, diagnostics). Thanks to this split, zone reactivity stays
under one second even while the add-on is doing longer operations on
the other channel.

**Authentication**: every action that changes the panel state (arming,
disarming, applying a scenario, stopping sirens, clearing memory) is
sent together with the PIN of the user that requested it — the one
typed in the Home Assistant keypad popup. The panel is the one that
validates that PIN and decides whether the user has the permission for
that specific action. The PIN in the add-on configuration (the "HA
Bridge" code PIN) is used only for periodic reads (area state, active
scenarios, log events, diagnostics), and cannot change anything — for
this reason we recommend creating it as a read-only service account
(see step 2).

**Automatic reconnection**: all connections (to the panel and to the
MQTT broker) have automatic reconnection with increasing retry
intervals. If the panel becomes temporarily unreachable — because the
installer is updating its programming, because it is rebooting after
an update or for a network issue — the bridge waits and retries until
it comes back, without any intervention on your side. If the MQTT
broker drops, all entities published by the bridge show as
"unavailable" in Home Assistant; they become available again on
reconnection.

---

## Support

For problems not solved by step 9: open an issue in the add-on
repository attaching the relevant lines from the **Log** tab. If you
are reporting a behaviour bug, set `systemsettings.loglevel: debug`
for a few minutes before capturing the log — it contains much more
diagnostic detail.

[⬆ Back to top](#hexesoft-inim-bridge)
