# Guida al Playtest — REdiREGGIO (Reggio Calabria)

> **Stato:** playtest 1 (MVP) · **build corrente 1.4.0+61** · 18/10/2026 ·
> backend su Docker sul PC del Game Leader, **APK remoto** (4G/qualsiasi rete).
> Regole attive: **sfida_libera** + budget **doppia_mossa** (`default_v1`).

## 1. Installazione

1. Scarica l'APK dalla **release pubblica** (nessun account richiesto):
   **https://github.com/aborgx/CONTRADA-testkit/releases/latest**
   → apri la release e scarica `CONTRADA-playtest-*.apk`
   (build corrente: `CONTRADA-playtest-v1.4.0+61-debug.apk`).
2. Copialo sul telefono (cavo USB, invio a te stesso, ecc.).
3. Apri il file e consenti l'installazione da fonti sconosciute se richiesto.
4. **Se l'app ti avvisa «Nuova versione disponibile»** (build +59 e successive):
   non serve fare nulla a mano — premi **«Aggiorna ora»**: l'app scarica e
   installa la nuova build da sola, con la barra di avanzamento. Se preferisci,
   «Non ora» e la scarichi manualmente dalla release come sopra.

**Un solo APK pubblico** (versione remota): funziona **ovunque** (4G/5G, casa,
scuola, qualsiasi Wi-Fi) — si connette al server tramite tunnel HTTPS sicuro.

> ⚠️ Se vedi "Impossibile connettersi": il server potrebbe essere spento o in
> riavvio (vedi §6) — riprova più tardi.

## 2. Primo accesso

1. Apri REdiREGGIO. Ti verrà chiesto uno **pseudonimo** — scegline uno riconoscibile
   (es. `Aki_1`, `Marco_RC`).
2. **Il PIN protegge il tuo account** (novità E0): se lo pseudonimo è nuovo scegli un
   **PIN di 4-8 cifre** e confermalo. Se lo pseudonimo esiste già, inserisci il suo PIN.
   Il PIN impedisce ad altri di entrare nel tuo account — non condividerlo.
   - **Account creati prima di questa novità** (senza PIN): al primo accesso vedrai
     la schermata **"Imposta il tuo PIN"** → scegli il tuo PIN e salva. Da quel
     momento il PIN è attivo anche per te.
   - **PIN dimenticato**: contatta il **coordinatore**, che lo azzera (operazione
     admin, ~1 minuto). Poi riapri l'app, accedi col tuo pseudonimo (il PIN vecchio
     non serve più): apparirà **"Imposta il tuo PIN"** → scegline uno nuovo. ⚠️ Dopo
     l'azzeramento il PRIMO che accede con quel pseudonimo imposta il nuovo PIN.
   - **Troppi tentativi sbagliati**: per proteggerti dal furto, dopo molti errori
     in un'ora l'app chiede di aspettare prima di riprovare. Non è un errore: se
     hai dimenticato il PIN passa dal coordinatore (riga sopra).
   - **Non vuoi impostare il PIN adesso?** Nella schermata "Imposta il tuo PIN"
     premi **Esci**: potrai accedere e impostarlo quando vuoi.
3. Al primo accesso si apre **IL TUO VESSILLO**: scegli i colori, tocca le celle della
   griglia **5×5** e premi **SALVA**. Il vessillo verrà mostrato sulle tue bandiere.
   Se hai già un account, puoi modificarlo da **Profilo → La tua bandiera**.
4. Alla richiesta di **consenso GPS**, premi **"Attiva GPS"** — è obbligatorio per
   giocare (le bandiere si piantano nella tua posizione reale).
   **Come vengono usate le tue coordinate:** la posizione viene letta SOLO al
   momento dell'azione (pianta/rimuovi/chat di zona) per verificare che tu sia
   nella zona giusta — **non c'è tracciamento continuo**. Nota di trasparenza:
   quando pianti una bandiera, le sue coordinate diventano parte dello stato di
   gioco (il punto esatto in cui sta la bandiera, visibile a chi la conquista).
   Non vengono mai usate per profilazione e non finiscono nella telemetria
   (che registra solo il nome dell'evento).
5. Attenzione al **consenso alla posizione di Android**: concedi "Solo mentre usi l'app".

## 3. Cosa puoi fare

### 🗺️ Mappa (schermata principale)
- **I cerchi sulla mappa** = le 125 contrade di Reggio Calabria.
- **Tap su una zona senza bandiera** → scheda di piantagione → **"PIANTA BANDIERA QUI"**.
  Devi essere **fisicamente dentro** quella zona (la posizione GPS viene verificata lato server).
- **Tap su una zona con bandiera** → scheda con il proprietario. Puoi piantare la tua
  bandiera anche in una zona già occupata, purché a **≥10 metri** da quelle esistenti.
- **Tap sul vessillo (bandiera) in mappa** → conferma e **rimozione**: puoi rimuovere
  solo bandiere **altrui**, stando a **≤10 metri** e nella stessa suddivisione, con la
  mossa di rimozione di oggi ancora disponibile. La **tua** bandiera non è rimovibile.
- **Icona 🔍 (ricerca)**: cerca una contrada per nome e salta direttamente lì.

> **Build +18**: prima di questa build il tap sulla mappa risultava "morto" (la zona
> non rispondeva) — era un bug noto, ora corretto. Se la mappa non risponde al tap,
> è una regressione: segnalalo!

### ⚑ Le tue bandiere
- Il tuo **stemma** (vessillo 5×5) è generato al primo accesso — lo vedi nel Profilo.
- Budget giornaliero **doppia_mossa**: **1 piantagione + 1 rimozione al giorno**
  (2 mosse). Il contatore si azzera a mezzanotte.
- **Commento e foto** (build **+61**, nuovo): quando **pianti** una bandiera, nel
  foglio di piantagione puoi aggiungere un **commento** e scattare una **foto**
  con la fotocamera del telefono (la foto deve pesare meno di 1 MiB). Chi entra
  nella **scheda della bandiera** (dettaglio autenticato) vede commento e foto:
  è il modo più semplice per lasciare un ricordo del luogo o una sfida gentile
  a chi arriva dopo di te.

### 🏆 Classifiche (tab 2)
- **Città**: media dei punteggi delle 5 circoscrizioni.
- **Circoscrizione** (Reggio Centro/Est/Nord/Sud/Centro-Sud) e **Suddivisione** (singola contrada).

### 💬 Chat (tab 3)
- **Città**: chat globale di Reggio Calabria (funziona ovunque).
- **Circoscrizione / Suddivisione**: accessibili **solo se sei fisicamente nella zona**
  (geo-fence). **Build +18**: ora la chat geo legge la tua posizione GPS; se compare
  "Posizione non disponibile", attiva il GPS/servizio di posizione e riprova.

### 👤 Profilo (tab 4)
- Il tuo stemma, pseudonimo, **consenso GPS** (puoi revocarlo), la tua bandiera
  (Flag Designer), notifiche e modalità di gioco attiva.
- **Versione + riga Server** (in fondo): la versione app (es. `1.4.0+61`) e lo
  stato del backend (`contrada-api 1.4.0` = ok, `non raggiungibile` = problema
  di rete/server). Se vedi "Impossibile connettersi", guarda questa riga.
- **Cambia PIN** (card Sicurezza): proteggi il tuo pseudonimo con un PIN di
  4-8 cifre. Il PIN serve a chiunque acceda con il tuo pseudonimo: impostalo
  al primo accesso (se richiesto) e cambialo quando vuoi da qui.
- **Stato di gioco** (Impostazioni → Stato di gioco): verifica completa
  server+app con pulsante **Riprova** per l'autodiagnosi dei problemi di connessione.

## 4. Cosa vogliamo scoprire (focus del playtest)

1. **Il GPS funziona in strada?** Bandiere piantate/sfidate dalla posizione reale,
   senza errori di distanza. **Da verificare per primo**: al primo accesso, dopo aver
   attivato il GPS dal Profilo, la mappa deve mostrare la posizione entro qualche secondo
   (senza dover riavviare l'app — era un bug, ora corretto).
2. **Il tap sulla mappa risponde?** Tap su una zona libera → foglio pianta; tap sul
   vessillo → conferma rimozione. **Da verificare per primo**: il tap NON deve più
   "morire" (era il bug principale della +17).
3. **Commenti e foto sulle bandiere** (novità +61): pianta una bandiera con un
   commento e una foto, poi **riloggia l'app** e riapri la scheda di quella
   bandiera: devono comparire entrambi, e la foto deve caricare. Segnala subito
   qualsiasi anomalia (foto grigia, commento sparito, caricamento lento su 4G).
4. **L'aggiornamento in-app** (nuovo dalla +59): quando pubblichiamo una build
   nuova, all'avvio l'app deve mostrare «Nuova versione disponibile» e
   «Aggiorna ora» deve completare download e installazione senza errori.
5. **La ricerca zona e il dettaglio sono chiari?** Si capisce dove sei e cosa succede al tap?
6. **La piantagione dalla ricerca funziona?** Cerca una zona, entra nel dettaglio e
   premi "PIANTA": la bandiera deve andare **dove sei tu** (non al centro della zona —
   era un bug, ora corretto).
7. **La chat di circoscrizione/suddivisione si apre?** Con GPS attivo deve mostrare i
   messaggi della zona (era un bug: restava sempre "non accessibile").
8. **Chat e classifiche si aggiornano bene?** Qualsiasi ritardo o freeze è un bug per noi.
9. **Il gioco non crasha mai?** Ogni crash va segnalato (vedi sotto).

## 5. Come segnalare problemi (importante!)

Copia il **template qui sotto**, compila i campi e invialo al coordinatore
(chat dedicata). I primi tre campi (**Versione, Server, URL**) si leggono in
pochi secondi: **Profilo → in fondo** (righe Versione e Server — il codice
errore, es. 522, compare accanto a "non raggiungibile") e **Impostazioni →
Stato di gioco** (riga "URL server testato"). Sono i dati che ci dicono
subito se il problema è l'app, la rete o il server.

> **Dal client (più rapido)**: Profilo → **"Segnala un problema"** —
> Versione/Server/URL si compilano da soli; scrivi cosa stavi facendo e cosa
> è successo, premi **Copia messaggio** e incolla il testo nella chat.

```
Versione: 1.4.0+61 (si compila da sola nel client)
Server: OK / NO (se NO: scrivi il codice errore, es. 522)
URL: (riga "URL server testato" da Stato di gioco)
Cosa facevi: es. piantavo una bandiera nella zona di Archi
Cosa è successo: es. errore "budget esaurito" anche se non avevo mosso
Quando: data/ora circa
Screenshot/video: se possibile
```

**Non serve** riportare messaggi tecnici o log: dietro le quinte il gioco
registra già eventi anonimi di telemetria (quali schermate apri, bandiere
piantate/fallite) per aiutarci a capire senza chiederti nulla.

## 6. Limiti noti del playtest

- **Il server è il PC del Game Leader**: durante il playtest quel PC deve restare
  **acceso e collegato a internet** (è lui che ospita il gioco). Se il PC è
  spento, si riavvia o perde la rete, l'app non può connettersi: nessun dato si
  perde, ma il gioco è irraggiungibile fino al ripristino.
- **Disponibilità del servizio**: durante il playtest il servizio potrebbe essere
  momentaneamente in manutenzione o non raggiungibile. Se l'app mostra
  "Impossibile connettersi", riprova più tardi.
- **Rete di test**: se molte persone giocano insieme, il server potrebbe rallentare — segnalalo.
- **Dati di gioco**: il playtest usa il database di sviluppo: i dati (bandiere, chat)
  potrebbero essere azzerati/resettati tra una sessione e l'altra. **Il tuo account (pseudonimo) resta.**
- **Non è la versione finale**: la UI può cambiare; il tuo feedback la migliora.

---
## 7. Cronologia delle build (CHANGELOG-BUILD.md)

Ogni release include, insieme all'APK e a questa guida, un file
**`CHANGELOG-BUILD.md`**: è la cronologia completa di tutte le build
distribuite (dalla prima alla più recente), con data e cosa è cambiato.

- **Dove trovarlo**: nella pagina della release
  (https://github.com/aborgx/CONTRADA-testkit/releases/latest), sezione
  **Assets** → file `CHANGELOG-BUILD.md` → clicca per scaricarlo.
- **Come leggerlo**: le build più recenti sono in alto. Se un tester segnala
  "nella build X funzionava", puoi cercare X qui sotto e capire cosa è cambiato
  dopo.
- **Perché esiste**: le note della release mostrano l'ultima build + la
  cronologia precedente; questo file è la stessa cronologia in formato
  scaricabile, così resta consultabile anche senza aprire GitHub.

---

## 8. Cosa resta sul telefono (e cosa no)

L'app è un **client**: il gioco vive sul server del Game Leader, non sul tuo
telefono. Sul dispositivo restano soltanto:

- il **token di accesso** e lo pseudonimo scelto, in archivio cifrato protetto
  dal keystore di Android (così non rifai il login a ogni apertura);
- le **preferenze di interfaccia** (tooltip già visti, modalità di gioco scelta).

**Non** restano sul telefono bandiere, zone, classifiche e chat: vengono
richieste al server a ogni sessione, quindi sono sempre quelle di tutti.

Conseguenze pratiche:

- **"Cancella dati" o reinstallazione**: perdi solo l'accesso (rientri con
  pseudonimo e PIN) — nessun progresso, perché non era locale;
- se il server è spento o il tunnel non risponde, l'app non ha una copia da
  mostrare: vedrai "Impossibile connettersi" (vedi §6);
- quello che fai **non** è recuperabile dal telefono: se un dato sparisce dal
  server (reset del playtest, §6) non esiste una copia sul dispositivo.

---

## Appendice (per il coordinatore) — pubblicare un nuovo APK

> Regola di ferro (AGENTS.md): mai push diretto su `main` → tutto passa da
> `testing` → PR → review → merge.

1. Il server deve essere raggiungibile (vedi §6).
2. Flusso principale: **GitHub Actions** (`.github/workflows/release-ci.yml`,
   D80) — eseguito da GitHub → Actions → Run workflow con `api_url` = URL del
   server di produzione. Fallo in locale solo come riserva:
   ```bash
   scripts/publish_all.sh --dry-run   # anteprima: versione, asset, comandi
   scripts/publish_all.sh             # build +N, release duali, LFS, push
   ```
3. Entrambi i flussi fanno tutto: bump `+N`, build APK, note release con
   cronologia, rigenerano questa guida in PDF, caricano **APK + GUIDA-PLAYTEST.pdf
   + CHANGELOG-BUILD.md** su **entrambe** le repo (privata + pubblica
   `CONTRADA-testkit`), caricano l'oggetto Git LFS con verifica sul server e
   pushano su `testing`; poi la PR viene mergiata su `main`. I gate D85/D86
   bloccano la pubblicazione se mancano asset, note o cronologia.
4. Aggiornare il **backend di produzione** (PC del Game Leader) tramite
   `contrada-agente` (`POST /aggiorna` sul funnel) — vedi
   `docs/game/PROMPT-GL-AGGIORNAMENTO-BACKEND.md`.
5. Comunicare ai tester il link: **https://github.com/aborgx/CONTRADA-testkit/releases/latest**
   (l'APK include il numero di build, es. `CONTRADA-playtest-v1.4.0+61-debug.apk`;
   chi ha una build precedente riceve comunque la proposta di aggiornamento
   dentro l'app alla riapertura).

**Grazie per aver testato REdiREGGIO!** 🚩 Ogni bandiera piantata è un passo verso il lancio.
