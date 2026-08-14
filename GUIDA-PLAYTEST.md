# Guida al Playtest — REdiREGGIO (Reggio Calabria)

> **Stato:** playtest 1 (MVP) · 12/08/2026 · backend in container, **APK remoto** (4G/qualsiasi rete) o LAN.
> Regole attive: **sfida_libera** + budget **doppia_mossa** (`default_v1`).

## 1. Installazione

1. Scarica l'APK dalla **release pubblica** (nessun account richiesto):
   **https://github.com/aborgx/CONTRADA-testkit/releases/latest**
   → apri la release e scarica `CONTRADA-playtest-*.apk`.
2. Copialo sul telefono (cavo USB, WhatsApp/Telegram a te stesso, ecc.).
3. Apri il file e consenti l'installazione da fonti sconosciute se richiesto.

**Un solo APK pubblico** (versione remota): funziona **ovunque** (4G/5G, casa,
scuola, qualsiasi Wi-Fi) — si connette al server tramite tunnel HTTPS sicuro.

> ⚠️ Se vedi "Impossibile connettersi": il server potrebbe essere spento o in
> riavvio (vedi §6) — riprova più tardi.

## 2. Primo accesso

1. Apri REdiREGGIO. Ti verrà chiesto uno **pseudonimo** — scegline uno riconoscibile
   (es. `Aki_1`, `Marco_RC`). Non serve password: lo pseudonimo È il tuo account.
2. Al primo accesso si apre **IL TUO VESSILLO**: scegli i colori, tocca le celle della
   griglia **5×5** e premi **SALVA**. Il vessillo verrà mostrato sulle tue bandiere.
   Se hai già un account, puoi modificarlo da **Profilo → La tua bandiera**.
3. Alla richiesta di **consenso GPS**, premi **"Attiva GPS"** — è obbligatorio per
   giocare (le bandiere si piantano nella tua posizione reale).
   **Come vengono usate le tue coordinate:** la posizione viene letta SOLO al
   momento dell'azione (pianta/rimuovi/chat di zona) per verificare che tu sia
   nella zona giusta — **non c'è tracciamento continuo**. Nota di trasparenza:
   quando pianti una bandiera, le sue coordinate diventano parte dello stato di
   gioco (il punto esatto in cui sta la bandiera, visibile a chi la conquista).
   Non vengono mai usate per profilazione e non finiscono nella telemetria
   (che registra solo il nome dell'evento).
4. Attenzione al **consenso alla posizione di Android**: concedi "Solo mentre usi l'app".

## 3. Cosa puoi fare

### 🗺️ Mappa (schermata principale)
- **Cerchia di zone** = le 125 contrade di Reggio Calabria.
- **Tap su una zona senza bandiera** → scheda di piantagione → **"PIANTA BANDIERA QUI"**.
  Devi essere **dentro fisicamente** quella zona (la posizione GPS viene verificata lato server).
- **Tap su una zona con bandiera** → scheda con il proprietario. Se sei dentro la zona,
  puoi **sfidare** e rimuovere la bandiera altrui (**sfida_libera**: nessun limite, basta
  essere lì).
- **Icona 🔍 (ricerca)**: cerca una contrada per nome e salta direttamente lì.

### ⚑ Le tue bandiere
- Il tuo **stemma** (vessillo 5×5) è generato al primo accesso — lo vedi nel Profilo.
- Budget giornaliero **doppia_mossa**: max **2 mosse al giorno** (es. 1 piantagione + 1
  rimozione, oppure 2 piantagioni). Il contatore resetta a mezzanotte.

### 🏆 Classifiche (tab 2)
- **Città**: media dei punteggi delle 5 circoscrizioni.
- **Circoscrizione** (Reggio Centro/Est/Nord/Sud/Centro-Sud) e **Suddivisione** (singola contrada).

### 💬 Chat (tab 3)
- **Città**: chat globale di Reggio Calabria (funziona ovunque).
- **Circoscrizione / Suddivisione**: accessibili **solo se sei fisicamente nella zona** (geo-fence).

### 👤 Profilo (tab 4)
- Il tuo stemma, pseudonimo, **consenso GPS** (puoi revocarlo), la tua bandiera
  (Flag Designer), notifiche e modalità di gioco attiva.

## 4. Cosa vogliamo scoprire (focus del playtest)

1. **Il GPS funziona in strada?** Bandiere piantate/sfidate dalla posizione reale,
   senza errori di distanza.
2. **La ricerca zona e il dettaglio sono chiari?** Si capisce dove sei e cosa succede al tap?
3. **La sfida è divertente e leggibile?** Si capisce chi possiede cosa e come conquistare?
4. **Chat e classifiche si aggiornano bene?** Qualsiasi ritardo o freeze è un bug per noi.
5. **Il gioco non crasha mai?** Ogni crash va segnalato (vedi sotto).

## 5. Come segnalare problemi (importante!)

Ogni segnalazione deve contenere:

- **Cosa stavi facendo** (es. "stavo piantando bandiera nella zona di Archi")
- **Cosa è successo** (es. "errore 'budget esaurito' anche se non avevo mosso")
- **Quando** (data/ora circa)
- **Screenshot se possibile**

Invialo al coordinatore (chat/telegram dedicata). **Non serve** riportare messaggi
tecnici o log: dietro le quinte il gioco registra già eventi anonimi di telemetria
(quali schermate apri, bandiere piantate/fallite) per aiutarci a capire senza chiederti nulla.

## 6. Limiti noti del playtest

- **Server acceso**: il gioco funziona solo quando il PC del coordinatore è acceso
  e il backend è attivo. Se l'app mostra "Impossibile connettersi", il server è
  spento o in riavvio — riprova più tardi.
- **Rete di test**: se molte persone giocano insieme, il server potrebbe rallentare — segnalalo.
- **Dati di gioco**: il playtest usa il database di sviluppo: i dati (bandiere, chat)
  potrebbero essere azzerati/resettati tra una sessione e l'altra. **Il tuo account (pseudonimo) resta.**
- **Non è la versione finale**: la UI può cambiare; il tuo feedback la migliora.

---

**Grazie per aver testato REdiREGGIO!** 🚩 Ogni bandiera piantata è un passo verso il lancio.
