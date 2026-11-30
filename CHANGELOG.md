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