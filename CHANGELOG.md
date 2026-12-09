# Changelog

Elenco delle novità, migliorie e correzioni introdotte in ogni versione
dell'add-on Hexesoft Inim Bridge, descritte dal punto di vista di chi lo
usa in Home Assistant.

Il numero di versione segue la convenzione MAJOR.MINOR.PATCH:
- **MAJOR**: cambia qualcosa che richiede un intervento di configurazione
  (per esempio modificare il file delle impostazioni dell'add-on o rifare
  la dashboard).
- **MINOR**: nuove funzioni che si aggiungono senza rompere quelle esistenti.
- **PATCH**: correzioni di bug o migliorie che non cambiano il modo di
  usare l'add-on.

---

## 1.4.0

### Novità
- **Modulo Nexus (GSM/4G) esposto come dispositivo separato in Home Assistant.**
  Se la centrale Prime ha un modulo Nexus installato, il bridge lo riconosce al
  bootstrap e crea un nuovo device "Inim Nexus" sotto il bridge padre con queste
  entità pronte da usare in dashboard e automazioni:
  - **Livello Campo** (sensor, %): intensità del segnale mobile (0-100).
  - **Operatore** (sensor): nome dell'operatore SIM (es. "TIM").
  - **RAT** (sensor): tecnologia radio attiva (`2G` / `E` / `3G` / `H` / `4G`),
    con le stesse etichette mostrate da Prime/Studio.
  - **Tensione** (sensor diagnostica, V): tensione di alimentazione del modulo.
  - **Credito** (sensor diagnostica): credito residuo della SIM quando l'operatore
    lo comunica, altrimenti "--".
  - **Servizio Dati** (binary_sensor connectivity): ON se GPRS/LTE è agganciato.
  - **VoLTE** (binary_sensor connectivity): ON se la VoLTE è attiva.
  - **Guasto** (binary_sensor problem): ON se il modulo segnala un guasto hardware.
  - **Linea Telefonica** (binary_sensor problem): ON se la centrale segnala
    guasto sulla linea telefonica (sulla PR500 coincide con la SIM del Nexus).

  *Nota*: IMEI e versione del modulo radio (visibili in Prime/Studio) non sono
  esposti qui perché la centrale non li rende disponibili via PRIMELAN. Prime li
  legge usando una DLL nativa che non passa per il protocollo wire, e il comando
  cloud `READ_GSM_4G_DATA` (opcode 94) risponde con un errore sulla LAN locale.

  Il device viene aggiornato automaticamente ad ogni ciclo di polling metadata:
  le entità refreshano i valori soltanto quando cambiano, quindi nessun traffico
  MQTT inutile sul broker. Se il modulo non è presente / non risponde al bootstrap,
  il device Nexus semplicemente non viene creato (nessuna entità fantasma).

### Note di migrazione
- I sensori **Guasto GSM** e **Guasto Linea Telefonica** sotto la diagnostica
  del device Bridge sono stati rimossi: entrambi riguardano la comunicazione
  cellulare del Nexus e vivono ora nel device dedicato "Inim Nexus" come
  entità **Guasto** e **Linea Telefonica**. Le vecchie entità vengono ripulite
  automaticamente dal registry Home Assistant al primo avvio.

---

## 1.3.1

### Correzioni
- **Entity id MQTT stabili anche per uscite, aree, scenari e scenari On/Off.**
  La 1.2.15 aveva reso stabili gli `unique_id` delle zone (derivandoli dal
  `TerminalIndex * 10 + ZoneSlot`), ma per gli altri cataloghi era rimasto
  il vecchio contatore progressivo (`nextOutputId++`, `nextAreaId++`,
  `nextScenarioId++`, `nextPairId++`). Bastava aggiungere o rimuovere in
  centrale un'uscita in mezzo (o rinominarla "vuota") perche' tutti gli
  Id successivi slittassero: Home Assistant collegava il nuovo friendly_name
  al nuovo `unique_id`, ma teneva l'`entity_id` dell'entity che originariamente
  occupava quello slot. Risultato tipico sotto *Impostazioni entity*:
  nome giusto fuori, ma `entity_id` interno di un'altra uscita (per esempio
  `switch.uscita_sirena_005` per l'uscita "E Sirena Tetto R").

  Dalla 1.3.1:

  | Catalogo      | Formula stabile dell'`Id`                           | Range    |
  |---------------|-----------------------------------------------------|----------|
  | Zone          | `TerminalIndex * 10 + ZoneSlot` (gia' dalla 1.2.15) | 1..~1602 |
  | Aree          | `AreaIndex + 1`                                     | 1..20    |
  | Uscite        | `TerminalNumber` (bus 1..1005 + onboard 1006..1010) | 1..1010  |
  | Scenari       | `ScenarioIndex + 1`                                 | 1..50    |
  | Scenari On/Off| `ScenarioOn.ScenarioNumber`                         | 1..50    |

  Deriva solo dalla topologia hardware della centrale: finche' l'uscita
  fisica, l'area o lo scenario esistono con lo stesso slot, `unique_id`
  e topic MQTT restano identici fra versioni dell'add-on e fra riavvii,
  anche se nel frattempo si aggiungono o rimuovono altri terminali.

- **Pulsante "Rimuovi Tutto": range ampliati e copertura degli scenari
  On/Off.** Il pulsante ora pulisce fino a:
  - zone: `sensor_z1`..`sensor_z2000` (copre topologie PR500 piene);
  - uscite: `output_1`..`output_1020` (copre bus + onboard);
  - scenari: `scenario_1`..`scenario_60`;
  - scenari On/Off: `scenario_pair_1`..`scenario_pair_60` **(nuovo —
    prima erano completamente scoperti dal cleanup, quindi un pair
    rinominato lasciava un'entity orfana nel registro HA)**.

- **"Rimuovi Tutto" oltre 10x piu' veloce + progress log.** Il cleanup
  pubblicava ogni singolo topic con QoS=1 (AtLeastOnce) e aspettava il
  PUBACK del broker prima di passare al successivo: con ~3.400 topic
  retained e `_publishLock` serializzato, l'operazione impiegava 30-60
  secondi senza nessun log intermedio. In pratica la maggior parte
  degli utenti fermava l'add-on prima che finisse, trovandosi lo stato
  HA ancora sporco. Ora:
  - i topic vengono svuotati con QoS=0 fire-and-forget (gia' sufficiente
    per i retained: il broker locale perde pochissimi pacchetti e quello
    che resta lo si vede dal count finale);
  - ogni 500 topic viene stampato un `INFO` con avanzamento e ms trascorsi;
  - a fine ciclo si stampa il totale reale pubblicato + durata in ms;
  - il metodo e' nuovo in `BrokerClient.PublishFireAndForgetAsync`, usato
    solo per cleanup: le pubblicazioni di esercizio (discovery, stati,
    ack comandi) restano a QoS=1 come prima.

- **Riconnessione MQTT: ri-sottoscrizione automatica dei topic di comando.**
  Il client MQTT e' configurato con `WithCleanSession()`: ogni volta che la
  connessione cade e viene ristabilita, il broker scarta le subscribe
  precedenti. La logica di riconnessione in `BrokerClient` dopo un
  `ConnectAsync` riuscito pubblicava "Online" ma **non** rifaceva le
  subscribe → tutti i command topic (Rimuovi Tutto, Ferma allarmi, Cancella
  telefonate, Reset memoria, bypass zone, comandi area, scenari) smettevano
  di funzionare silenziosamente. Il bridge continuava a pubblicare stati e
  discovery, ma i comandi da HA venivano "ingoiati" dal broker (nessun
  subscriber). Caso tipico: dopo un cleanup massivo il broker chiude la
  connessione per rate-limiting (il log mostra `NormalDisconnection`), il
  bridge si riconnette, e da quel momento in poi il pulsante "Rimuovi
  Tutto" non risponde piu'.

  Dalla 1.3.1 il bridge, subito dopo una riconnessione, re-itera i topic
  salvati in `_subscribers` e rifa' le subscribe lato broker (metodo nuovo
  `ResubscribeAllAsync`). Nel log appare:
  `HEXE -> MQTT | Ri-sottoscrizione a N topic dopo riconnessione...`
  `HEXE -> MQTT | Ri-sottoscrizione completata: N/N topic.`
  I callback C# erano gia' in memoria, non si perdeva lo stato interno, ma
  senza le subscribe sul broker il routing dei messaggi era interrotto.

- **Cleanup orfani uscite all'avvio: bug fix.** Il cleanup orfani che gira
  al termine della discovery (per rimuovere switch rimasti in HA da
  configurazioni precedenti) iterava `[Count+1 .. 200]`. Con il nuovo
  schema di Id stabili basato su TerminalNumber, se un impianto ha pochi
  relay sparsi (es. Id 1, 15, 42, 1006) il `Count+1` partiva da 5 e
  avrebbe svuotato gli Id 15, 42 — che sono validi nel nuovo schema.
  Ora il loop itera tutto il range `[1..1020]` e salta solo gli Id
  presenti nel catalogo corrente (`ContainsKey`), analogamente a quanto
  gia' faceva il cleanup degli scenari.

### Azioni richieste per rimettere a posto gli entity id "sfasati"
Se con versioni precedenti hai visto entity_id che non corrispondono al
nome del device (per esempio il device "ER-MareCentroD" con
`binary_sensor.1c_pontecentrod`, oppure "Uscita E Sirena Tetto R" con
`switch.uscita_sirena_005`), questa e' l'occasione per ripartire da zero:

1. In Home Assistant: *Impostazioni → Dispositivi e servizi → MQTT →
   dispositivo "Hexesoft Inim Bridge" → pulsante **Rimuovi Tutto***.
   Attendi che la notifica HA confermi la rimozione delle entity.
2. Riavvia l'add-on dalla pagina Add-on Store (Stop → Start).
3. Al prossimo discovery, tutte le entity verranno ricreate con
   `entity_id` derivato dal nome corrente del device (slugify identico
   a quello interno di HA). I nomi che avevi personalizzato dall'UI HA
   rimangono in `name_by_user` del device finche' non elimini il device
   dalla UI — se vuoi che anche quelli ripartano puliti, prima del
   riavvio elimina anche il device padre dalla UI MQTT.

Dopo questa pulizia non servira' piu' rifarla: dalla 1.3.1 in avanti
gli `unique_id` sono garantiti stabili per tutti i cataloghi.

---

## 1.3.0

### Novita'
- **Supporto alla scheda LAN a bordo (nativa) della centrale Prime, oltre alla
  scheda PrimeLAN gia' supportata.** Il parametro di configurazione
  `inim.connectiontype`, finora letto ma ignorato (hardcoded su PrimeLAN),
  diventa adesso una scelta reale fra i due canali fisici:

  | Valore | Hardware                           | Velocita' | Quando usarla |
  |--------|------------------------------------|-----------|---------------|
  | `1`    | Scheda LAN a bordo (nativa)        | Piu' veloce (frame piu' corti, zero wrapping extra). | Il tuo caso tipico: hai la LAN integrata della centrale collegata al router/switch, non serve nient'altro. |
  | `2`    | Scheda PrimeLAN add-on (opzionale) | Piu' lenta (il microcontrollore della scheda aggiunge un wrapper di 12 byte ad ogni frame). | Solo se hai fisicamente installata la scheda PrimeLAN e la vuoi usare per il bridge. Offre funzioni extra non usate dal bridge (Modbus, ecc.). |

  I numeri coincidono con la scelta "Tipo comunicazione" del software
  Prime/STUDIO (`Impostazioni → Porte di comunicazione`), quindi se in STUDIO
  hai spuntato "Scheda LAN a bordo/Scheda WIFI" metti `1`; se hai spuntato
  "Scheda PrimeLAN" metti `2`.

### Cosa cambia tecnicamente
- `InimProtocol` acquisisce un nuovo parametro `connectionType`
  (`InimConnectionType.NetLocal` o `InimConnectionType.PrimeLan`). In TX il
  wrapper outer PRIMELAN da 12 byte viene emesso **solo** in modalita'
  PrimeLan; in RX lo skip di 12 byte prima della decifratura AES avviene
  **solo** in modalita' PrimeLan. Il payload interno (header standard 10B +
  CRC16 + payload AES-128-CBC) e' identico fra i due canali, cosi' come il
  resto del protocollo (comandi PROT_API, parsing risposte).
- `BridgeService.CreateAndConnectProtocolAsync` mappa il valore `int` del
  config al nuovo enum e lo passa al costruttore. Valori diversi da `1` o `2`
  ricadono in silenzio su `PrimeLan` (default conservativo).
- All'avvio del bridge, nel log INFO appare esplicito quale canale e' stato
  selezionato:
    `HEXE -> INIM | Canale selezionato: LAN a bordo (nativa) (wrapper outer=0 byte).`
  oppure
    `HEXE -> INIM | Canale selezionato: Scheda PrimeLAN (add-on) (wrapper outer=12 byte).`

### Note per chi aggiorna
- **Nessuna azione obbligatoria** se non vuoi cambiare canale. Il default
  resta `2` (PrimeLAN), quindi il bridge si comporta esattamente come nella
  1.2.16 su tutte le installazioni esistenti.
- **Vuoi migrare alla LAN a bordo?** Due passi:
  1. In Prime/STUDIO → `Impostazioni → Porte di comunicazione` seleziona
     "Scheda LAN a bordo/Scheda WIFI", clicca "Scrivi solo le modifiche" per
     attivarla sulla centrale.
  2. Nella configurazione dell'add-on Inim cambia `inim.connectiontype` da
     `2` a `1`, salva e riavvia l'add-on.
  Non devi toccare host, porta, password o PIN: sono condivisi fra i due canali.
- **Se cambi canale su un lato solo**, il bridge va in timeout a ogni comando
  perche' la centrale (col firmware dell'altra scheda) non riconosce i frame.
  Lo vedi nel log con righe tipo
  `TIMEOUT: nessuna risposta dalla centrale dopo 20s. Frame inviato: NN byte.`
  Soluzione: allinea i due lati.

### Perche' la LAN a bordo e' piu' veloce
Guardando i sorgenti dell'SDK ufficiale Inim (`Comm.cs`, enum `commChannel`),
la scheda PrimeLAN e' un modulo con microcontrollore separato che si pone
fra la LAN fisica e la CPU della centrale. Per routing interno aggiunge un
header di 12 byte ad ogni frame TX e lo rimuove in RX (`HEADER_PRIMELAN_TOT_SIZE`).
Su una lettura corta tipica (es. `GET_TERMINAL_STATUS`, 160 byte totali) il
12B extra su TX+RX = 24 byte in piu' per comando, e il MCU della scheda
aggiunge latenza di inoltro. Sulla LAN a bordo la CPU della centrale
risponde direttamente, zero wrapping. In carico (polling 1 giro/s con 8
batch) la differenza aggregata e' percepibile.

### Cosa resta identico
- Cifratura AES-128-CBC con chiave = password padded a 16 byte, IV[i]=i⊕Key[i].
- Porta TCP 6004.
- Opcode PROT_API, formati payload, parsing risposte.
- Tutte le funzioni HA: sensori zona, lock esclusione, aree, scenari, log
  eventi, stato centrale, bypass, bridge status.
- Il polling zone e metadata (ZonePollingLoopAsync, MetadataPollingLoopAsync)
  non vede la differenza: usa gli stessi comandi.

---

## 1.2.16

### Novita'
- **Sensore "Status" del bridge in HA.** Nel riquadro "Hexesoft Inim Bridge"
  compare ora una entity `sensor.hexesoft_inim_bridge_status` che riflette
  lo stato vitale del bridge software: vale "Online" quando il bridge e'
  attivo e diventa **"Non disponibile"** quando il bridge si ferma per
  qualunque motivo (crash, riavvio, add-on stoppato, connessione MQTT
  persa). Riempito dal LWT (Last Will and Testament) del broker, quindi
  non richiede alcun polling e scatta in pochi secondi.

  Allinea il bridge Inim a BTicino, che gia' esponeva lo stesso sensore
  (e a Fluidra 1.3.1 che lo introduce in parallelo).

  **Uso tipico — notifica push "bridge offline":** crea un'automazione in
  HA con trigger

      platform: state
      entity_id: sensor.hexesoft_inim_bridge_status
      to: unavailable
      for: "00:01:00"

  e action `notify.mobile_app_<tuo_telefono>` con un messaggio tipo
  "Bridge Inim offline da 1 minuto". L'attesa di un minuto evita falsi
  positivi durante riavvii brevi del broker o dell'add-on.

---

## 1.2.15

### Correzioni
- **Entity id MQTT stabili per sempre: una zona fisica → sempre lo stesso
  `unique_id` e lo stesso topic.** Fino alla 1.2.14 l'`Id` numerico delle zone
  era un contatore progressivo (`1, 2, 3...`) calcolato durante la discovery.
  Ogni volta che qualcosa influenzava l'ordine della scansione (es. il filtro
  placeholder `Z. Video NN` introdotto in 1.2.14, o un giorno un nuovo sensore
  aggiunto in centrale) **tutti gli ID successivi slittavano**: `sensor_z149`
  passava a `sensor_z126`, ecc. Home Assistant collega il friendly_name al
  nuovo `unique_id`, ma tiene `entity_id` dell'entity che originariamente
  occupava quello slot → dashboard mostrava il nome giusto, ma dentro
  *Impostazioni entity* restava l'id vecchio di un'altra zona.

  Dalla 1.2.15 l'`Id` zona e' calcolato come `TerminalIndex * 10 + ZoneSlot`
  (slot sempre 1 o 2, nessuna collisione). Esempio: term=15 slot=1 → Id=151.
  Deriva esclusivamente dalla topologia hardware della centrale, quindi
  resta identico fra versioni dell'add-on **finche' il terminale fisico
  esiste** — nessun filtro software potra' piu' spostare la mappatura.

- **Slugify dell'`object_id` allineato a quello di Home Assistant.** La
  funzione `CreateSafeObjectId` gestiva solo spazio, trattino e punto;
  caratteri accentati, parentesi, slash e simboli finivano tali e quali
  nell'`object_id` (HA poi lo "ripuliva" alla propria maniera, generando
  potenziali disallineamenti). La nuova implementazione normalizza (NFKD,
  rimuove accenti), riduce a lowercase, sostituisce qualsiasi carattere
  non `[a-z0-9]` con underscore, collassa gli underscore multipli e
  rimuove quelli iniziali/finali — stesso identico criterio del
  `homeassistant.util.slugify` interno di HA.

### Azioni richieste a chi aggiorna da versione precedente
Tutti gli `unique_id` zona e i topic MQTT delle zone cambiano. Serve una
pulizia una tantum:
1. Fermare l'add-on.
2. HA → *Impostazioni → Dispositivi e servizi → MQTT*, eliminare il
   dispositivo `inim_bridge_hexesoft` (rimuove tutte le entity in blocco).
3. *Strumenti sviluppatore → Azioni* → `mqtt.publish` con payload vuoto
   e `retain: true` sui topic `homeassistant/+/inim_bridge_hexesoft/+/config`
   e `inim_bridge/zone/+/#`, per ripulire la cache retained del broker.
4. Riavviare l'add-on: discovery ripubblicato con gli ID stabili e
   `entity_id` generati ex-novo dai nomi delle zone.

Dalla 1.2.15 in avanti nessun aggiornamento del bridge richiedera' piu'
questa pulizia: gli `entity_id` sono garantiti stabili.

---

## 1.2.14

### Correzioni
- **Niente piu' entity "Z. Video NN" fantasma nella dashboard HA.** Sui terminali
  configurati come TERM_DOUBLE (EOL doppio) ma con lo slot secondario mai
  rinominato nel SW PrimeSTUDIO, la centrale PR500 scrive in EEPROM una
  descrizione di default tipo `Z. Video 11`, `Z. Video 158`, ecc. Il bridge
  le leggeva come zone legittime e per ognuna creava un `binary_sensor` + un
  `lock` di esclusione in Home Assistant, sporcando la lista entity con decine
  di dispositivi che non corrispondono a sensori fisici connessi.

  Dalla 1.2.14 il bridge riconosce questi nomi placeholder tramite il nuovo
  helper `IsZonePlaceholderName` (pattern `"Z." [spazi] "Video" [spazi] <cifre>`,
  case-insensitive, tollerante a spazi multipli) e **scarta** la zona
  secondaria senza crearla. La zona primaria del terminale (slot=1) viene
  sempre creata normalmente, e gli eventuali allarmi del loop secondario
  risultano comunque visibili sulla zona primaria grazie alla logica "guarda
  entrambi gli slot" di `IsZoneActive`. In console compare un log DEBUG
  `Zona secondaria term=N scartata (nome placeholder 'Z. Video N')` per ogni
  slot scartato.

  Se hai altri pattern di descrizione placeholder Inim che vorresti filtrare
  (es. altre convenzioni usate da versioni firmware diverse), apri una issue:
  l'helper e' pronto per essere esteso.

---

## 1.2.13

### Correzioni
- **Sui sensori a doppia zona il lucchetto non si aggiorna piu' sulla zona
  sbagliata.** Nella 1.2.12 il comando BYPASS_ZONE era stato corretto e
  agiva sul loop giusto in centrale, ma il polling delle zone leggeva
  ancora il flag "excluded" in modo invertito per i TERM_DOUBLE: quando
  escludevi il radar `ER-...` da HA, dopo qualche istante il lucchetto si
  apriva anche su `EM-...` (la manomissione), e cliccando per riportarlo
  chiuso la centrale rispondeva "era gia' inclusa" — segno che non era
  mai stata esclusa. Si vedeva ripetersi anche al contrario: un
  `IncludePrimary` su ER faceva passare il lucchetto di EM da "aperto" a
  "chiuso" senza che EM fosse mai stata toccata.

  Causa: nel polling del PR500 i byte di flag `excluded` per i TERM_DOUBLE
  sono scambiati rispetto al comando e rispetto alla numerazione delle
  zone EEPROM. Il bit "primary excluded" arriva su `byte[+6]` (dove il
  bridge leggeva lo stato della secondary) e viceversa. Dalla 1.2.13
  `GetZoneExcludedForSlot` inverte la lettura per i soli TERM_DOUBLE:
  per `ZoneSlot=1` legge `Zone2Excluded`, per `ZoneSlot=2` legge
  `Zone1Excluded`. I terminali mono-zona continuano a leggere
  `Zone1Excluded` come prima (niente cambia per loro).

---

## 1.2.12

### Correzioni
- **Il lock "Esclusione" sui sensori a doppia zona (TERM_DOUBLE con EOL)
  adesso esclude davvero il loop giusto.** Nei sensori con EOL doppio, un
  unico terminale fisico espone due loop: tipicamente il loop 1 e' il
  rilevatore principale (es. il radar) e il loop 2 e' la manomissione 24h.
  In HA i due loop appaiono come due device distinti (es. `ER-GaragePortone`
  e `EM-GaragePortone`), ciascuno con il proprio lock "Esclusione". Fino
  alla 1.2.11 il bridge invertiva la corrispondenza fra ZoneSlot interno
  e "primaria/secondaria" del protocollo PROT_API: cliccando "Esclusione"
  sul device del radar (`ER-...`) veniva esclusa in centrale la manomissione
  (`EM-...`) e viceversa. Dalla 1.2.12 la mappatura e' diretta: ZoneSlot=1
  (zone1 EEPROM, byte[+2] del polling) = zona primaria della centrale,
  ZoneSlot=2 (zone2 EEPROM, byte[+6] del polling) = zona secondaria. Ogni
  lock agisce sul loop fisico corrispondente al suo device.

---

## 1.2.11

### Correzioni
- **Il lucchetto "Esclusione" ora cambia davvero icona tra incluso ed escluso.**
  Nella 1.2.10 il discovery del `lock` passava un'icona fissa (`mdi:shield-lock-outline`),
  quindi la tile HA mostrava sempre lo stesso scudo chiuso in entrambi gli stati
  e solo il testo del pulsante azione cambiava tra "Sblocca" e "Blocca": a colpo
  d'occhio era impossibile distinguere una zona inclusa da una esclusa. Il
  componente `lock` di Home Assistant non supporta icon template via MQTT
  discovery, quindi dalla 1.2.11 il bridge non invia piu' alcuna `icon` custom:
  HA usa le proprie icone standard che cambiano automaticamente con lo stato —
  `mdi:lock` chiuso quando la zona e' inclusa, `mdi:lock-open` aperto quando
  e' esclusa. Differenza visiva netta senza doversi affidare alla label.

---

## 1.2.10

### Correzioni
- **Lo switch "Esclusione" delle zone adesso agisce davvero sulla zona
  giusta.** Nella 1.2.8 lo switch introdotto per escludere/includere le
  zone colpiva il terminale successivo e lo slot opposto a quello
  richiesto: ad esempio cliccando "Esclusione" sulla zona `zona del utente`
  (terminale fisico 156) la centrale finiva per escludere lo slot
  secondario del terminale 157 (il radar accanto), e in Home Assistant
  lo switch tornava subito "ON" perche' il flag della zona originale non
  cambiava mai.

  Tre correzioni combinate:
  - il comando di esclusione usa l'indicizzazione terminale 0-based
    (diversa da quella di attivazione uscite, che e' 1-based);
  - il byte che seleziona slot e direzione e' stato riallineato al
    layout con cui il bridge legge i flag `excluded` dal polling zone;
  - **per le zone mono-zona (INPUT_T e simili) il bridge adesso manda
    il codice di "zona primaria del terminale" invece di "zona
    secondaria".** Nelle versioni precedenti il tentativo su una zona
    mono-zona finiva su una "zona secondaria" che non esiste, quindi la
    centrale rispondeva formalmente Done ma non applicava nulla; dalla
    1.2.10 il bridge riconosce il tipo di terminale (mono-zona vs
    TERM_DOUBLE, guardando se esiste un'altra ZoneInfo con lo stesso
    TerminalIndex) e usa la mappatura corretta.

### Novita'
- **L'entity "Esclusione" diventa un `lock` con PIN utente obbligatorio.**
  Fino alla 1.2.9 era uno `switch` senza richiesta PIN, e usava il codice
  di sistema dell'add-on; su centrali in cui l'utente "HA Bridge" non ha
  i permessi di esclusione (quasi sempre il caso, visto che l'add-on lo
  usiamo per sola lettura) il comando veniva formalmente accettato dalla
  centrale ma mai applicato.

  Dalla 1.2.10 e' un entity `lock.esclusione_<zona>`:
  - **Lucchetto chiuso = zona inclusa**, **aperto = zona esclusa**.
  - Ogni azione apre il tastierino PIN di HA. Il PIN digitato va dritto
    alla centrale: il bridge non ricade mai sul codice di sistema.
  - Se il PIN appartiene a un utente privo del permesso di esclusione
    (in Inim Prime l'abilitazione tipicamente ce l'hanno installatore e
    utente master, non gli utenti base), la centrale non applica il
    bypass e il lucchetto resta chiuso. Nessun PIN "generico" digitato in
    HA puo' compromettere il perimetro: e' sempre la centrale a
    controllare i permessi del codice.

### Diagnostica
- **Lo stato del lock "Esclusione" in HA e' guidato dall'esito del
  comando BYPASS_ZONE, non dal flag del polling.** Sul firmware PR500
  testato il bit `excluded` esposto nel comando di polling GET_TERMINAL_STATUS
  (bit 4 di `byte[+2]` / `byte[+6]`) non si aggiorna finche' la
  partizione non viene inserita, pur essendo la zona effettivamente
  esclusa secondo la centrale. Il check "non applicata" dopo 3 cicli di
  polling, introdotto piu' sopra in questa versione, produceva quindi
  un falso-negativo: pubblicava il messaggio "non applicata: il codice
  utente non ha l'abilitazione all'esclusione zone" anche dopo
  esclusioni andate a buon fine (centrale confermava con esito
  `ZONE_BYPASS_DONE` o `ZONE_ALREADY_BYPASSED`). Il check e' stato
  rimosso: la fonte autoritativa adesso e' solo l'esito del comando.
- **Il bridge adesso legge il byte di esito dedicato della risposta
  BYPASS_ZONE** (offset 18) che la centrale gia' trasportava ma che era
  ignorato. Permette di distinguere i casi:
  - *ExcludeDone / IncludeDone* — zona appena esclusa/inclusa;
  - *AlreadyExcluded / AlreadyIncluded* — era gia' nello stato richiesto;
  - *NotBypassable* — la zona NON e' configurata come escludibile in
    centrale (va abilitato il flag "Zona escludibile" dalla
    programmazione in Prime);
  - *InvalidTerminal* — terminale non valido;
  - *Rejected* — code_type_answer invalido (PIN sconosciuto).

- **Nuovo sensore `Ultimo esito esclusione`** nel device Bridge
  (sezione *Diagnostica*). Segnala in HA cosa e' successo all'ultimo
  tentativo di esclusione/inclusione:
  - *"Esclusione '<nome>' inviata, in attesa di conferma dalla centrale."*
    — il comando e' stato formalmente accettato;
  - *"Esclusione '<nome>' applicata dalla centrale."* — al ciclo di
    polling successivo il flag della zona ha cambiato stato;
  - *"Esclusione '<nome>' non applicata: il codice utente non ha
    l'abilitazione all'esclusione zone."* — dopo ~3 cicli di polling
    lo stato non e' cambiato: la centrale ha accettato il PIN ma
    l'utente associato non ha il permesso;
  - *"Esclusione '<nome>' rifiutata: codice utente non riconosciuto
    dalla centrale."* — il PIN digitato non corrisponde a nessun
    utente in centrale (code_type=2).

### Note per chi aggiorna
- All'avvio il bridge rimuove automaticamente da Home Assistant le vecchie
  entity `switch.esclusione_...` (retained empty su discovery topic) e
  pubblica al loro posto i nuovi `lock.esclusione_...`. Non serve
  pulizia manuale.
- Se avevi automazioni/script che chiamavano `switch.turn_on` sulla
  vecchia entity, vanno rifatti su `lock.unlock` (per escludere) o
  `lock.lock` (per includere) con il campo `code: "<pin utente>"` nel
  service call.
- Se nella 1.2.8 o 1.2.9 avevi provato lo switch "Esclusione" e ti
  ritrovi qualche zona esclusa inaspettatamente (quella accanto a quella
  che pensavi di aver escluso), ri-includila dalla tastiera o dal
  lucchetto corretto dopo aver aggiornato.

---

## 1.2.9

### Manutenzione
- Revisione interna dei commenti del codice sorgente e di questo
  CHANGELOG per uniformare la terminologia con cui il bridge descrive
  il protocollo di comunicazione con la centrale. Nessuna modifica di
  comportamento, nessuna azione richiesta all'aggiornamento.

---

## 1.2.8

### Novita'
- **Esclusione / inclusione zone da Home Assistant.** Per ogni zona scoperta
  il bridge pubblica ora un secondo entity MQTT, uno **switch "Esclusione"**
  che vive nello stesso device della zona (quindi lo trovi accanto al
  binary_sensor di movimento, nella sezione **Configurazione** del device).
  - ON = zona esclusa (ignorata in allarme), OFF = zona inclusa nel perimetro.
  - Lo stato non e' "ottimistico": arriva dal flag `excluded` che la centrale
    aggiorna in tempo reale, quindi se escludi/includi dalla tastiera lo
    switch in HA si allinea da solo entro il successivo ciclo di polling.
  - Lo switch supporta anche i radar Inim (TERM_DOUBLE): c'e' uno switch
    per ogni slot logico (zona1 e zona2 del terminale).
  - Il comando viene inviato alla centrale con il PIN di sistema configurato
    nell'add-on: assicurati che l'utente "HA Bridge" abbia il permesso di
    escludere zone (abilitazione **"Menu gestione allarmi"** come nei
    requisiti gia' documentati). Nessun popup PIN in HA.
- Internamente e' stato implementato il comando PROT_API 9 (esclusione
  zona) del protocollo PRIMELAN, con la stessa serializzazione gia' usata
  per ATTIVA_USCITE (payload di 10 byte: PIN + terminale LE + azione).

### Note per chi aggiorna
- Nessuna azione richiesta sulla configurazione. Dopo il riavvio dell'add-on,
  HA vede apparire N nuovi switch "Esclusione" (uno per ogni zona scoperta)
  gia' raggruppati nei device zona esistenti.
- Se preferisci non vederli nella dashboard, sono gia' nascosti sotto
  "Configurazione" del device; se vuoi proprio rimuoverli, disabilitali
  dal registro entita' di HA.

---

## 1.2.7

### Correzioni importanti
- **Risolto il problema delle tastiere Inim che si riavviavano quando
  l'add-on era attivo.** Fino alla 1.2.6 il bridge girava in *busy-polling*
  sulle zone: appena finito un giro di lettura stato terminali ne iniziava
  subito un altro, senza mai fermarsi (3-5 giri al secondo). Ogni giro
  costringe la centrale a interrogare TUTTI i terminali fisici sul bus
  I-BUS (tastiere, inseritori, espansioni) per prepararne lo stato.
  Il risultato era che la CPU della centrale non riusciva piu' a dare
  tempo di parola alle tastiere sul bus, che andavano in timeout e si
  resettavano a ripetizione — in modo particolarmente visibile sulle
  tastiere lontane dalla centrale, dove la tensione bus e' gia' piu' bassa
  (caduta di linea sul cavo).

  Dalla 1.2.7 fra un giro di polling zone e il successivo c'e' una
  **pausa di 1 secondo** (regolabile con il nuovo parametro
  `zonepollintervalms` in configurazione). Il carico sulla centrale cala
  di circa l'80%, le tastiere restano stabili, e la reattivita' dei
  sensori ai cambi di stato resta ampiamente sotto il secondo.

  **Effetto collaterale positivo:** si riducono drasticamente anche le
  cadute della connessione TCP verso la centrale (nei log non ci saranno
  piu' i cicli `TCP MAIN caduta: riconnetto...`) e si stabilizza il
  modulo GSM (meno falsi `GuastoGsm`).

- **Dopo una disconnessione dalla centrale, i nomi degli eventi tornano
  leggibili.** Fino alla 1.2.6, se la connessione TCP con la centrale
  cadeva e si riconnetteva, il bridge perdeva la tabella che traduce
  i numeri degli eventi (es. 21, 198, 199) nei loro nomi
  ("Codice riconosciuto", "Stop telefonate", ecc.). Da quel momento in
  poi, in Home Assistant, l'entity "Ultimo evento" mostrava scritte
  tipo *"Evento sconosciuto (n° 7545, filter_logger non attivo)"* fino
  al riavvio completo dell'add-on. Dalla 1.2.7 la tabella viene
  ricaricata automaticamente dopo ogni riconnessione.

### Parametri di configurazione
- **Nuovo parametro `inim.zonepollintervalms`** (millisecondi fra un
  giro di polling zone e il successivo). Default: `1000` (1 secondo).
  Se nel file di configurazione non e' presente, viene assunto il
  default — nessuna azione richiesta per chi aggiorna da 1.2.6.
  Valori piu' alti (es. 2000) riducono ulteriormente il carico sulla
  centrale; valori piu' bassi (es. 500) aumentano la reattivita' ma
  caricano di piu'. **Non impostarlo a 0**: reintroduce il vecchio
  comportamento che fa resettare le tastiere.

---

## 1.2.6

### Correzioni
- **Il PIN dell'utente "HA Bridge" nel pannello di configurazione dell'add-on
  adesso è mascherato** (pallini) invece di essere mostrato in chiaro.
  Prima, chi apriva la pagina "Configurazione" dell'add-on vedeva il PIN
  stampato come testo normale, visibile a chiunque desse un'occhiata allo
  schermo. Il dato non cambia (resta salvato nelle opzioni dell'add-on,
  gestite da Home Assistant Supervisor), ma non è più in chiaro a video.

---

## 1.2.5

### Documentazione
- **Riscritta la sezione finale "Note tecniche per curiosi" di DOCS.md**
  in forma più sintetica. La versione precedente entrava nel dettaglio di
  nomi di protocollo, numeri di comando e strutture interne della
  centrale; adesso descrive solo, ad alto livello, i due canali di
  comunicazione verso la centrale (uno dedicato al polling delle zone,
  l'altro a comandi/scenari/log), il fatto che ogni azione viaggia con
  il PIN dell'utente che l'ha richiesta, e la riconnessione automatica.
  Nessun cambio di comportamento, solo documentazione.

---

## 1.2.4

### Correzioni
- **L'add-on non si spegne più se la centrale rifiuta la connessione
  all'avvio.** Capita tipicamente quando l'installatore sta scrivendo la
  programmazione dalla centrale col software Prime/STUDIO (la SmartLAN
  rifiuta connessioni in quel momento), quando la centrale si sta
  riavviando dopo un aggiornamento, o quando la rete fa i capricci. Fino
  alla 1.2.3 un singolo rifiuto bastava a far crashare l'add-on, che
  andava riavviato a mano. Dalla 1.2.4 il bridge aspetta e riprova con
  cadenza crescente (5, 10, 20, 40, poi 60 secondi) fino a quando la
  centrale torna raggiungibile.
- Il messaggio nei log è più chiaro: invece di stampare uno stack trace
  di "SocketException 10061", adesso scrive *"Centrale 192.168.x.y:6004
  ha rifiutato la connessione TCP (SmartLAN occupata, centrale in
  programmazione o porta chiusa?)"*, oppure *"Timeout di 15s
  connettendomi a ... (host offline, rete non raggiungibile o firewall?)"*.
  Lo stesso trattamento vale sia per la connessione iniziale sia per le
  riconnessioni a regime dopo un errore di comunicazione.

---