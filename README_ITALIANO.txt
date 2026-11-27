J.A.R.V.I.S. — PROGETTO ANDROID NATIVO (versione iniziale)

Questo archivio contiene un progetto Android nativo in Kotlin, NON un sito web.
Funzioni incluse:
- schermata Android con interfaccia scura/ciano in stile assistente AI
- sintesi vocale italiana tramite il motore TTS installato sul telefono
- riconoscimento vocale italiano tramite i servizi vocali Android
- risposte a ora e data
- apertura dell'app Orologio per impostare una sveglia
- apertura delle Impostazioni, YouTube e Chrome tramite comandi vocali
- preparazione chiamata: apre il tastierino Android dopo inserimento numero; l’utente conferma la chiamata

LIMITI IMPORTANTI:
- Questo è il codice sorgente del progetto, non ancora un APK installabile.
- Per compilare l'APK serve Android Studio su un computer con Android SDK.
- La conversazione AI libera, la memoria cloud, le chiamate gestite da una voce AI e la parola di attivazione continua
  non sono ancora implementate. La chiamata standard resta sotto il controllo dell’utente.
- La qualità/voce italiana dipende dai motori vocali installati su Android.

Compilazione quando avrai un PC:
1. Installa Android Studio.
2. Estrai la cartella JARVIS_Android.
3. In Android Studio scegli Open e seleziona la cartella JARVIS_Android.
4. Attendi la sincronizzazione Gradle.
5. Collega il telefono con debug USB oppure usa un emulatore.
6. Seleziona Build > Build APK(s). L'APK sarà in app/build/outputs/apk/debug/.

Non condividere chiavi API in chiaro nel codice. Quando aggiungeremo un servizio AI,
useremo un backend sicuro per proteggere le credenziali.


COMPILAZIONE SENZA PC (tramite GitHub Actions):
1. Crea/accedi a un account GitHub.
2. Dal browser del telefono crea un nuovo repository, ad esempio "JARVIS-Android".
3. Carica tutti i contenuti di questa cartella nel repository (compresa la cartella nascosta .github).
4. Apri la scheda Actions del repository e abilita GitHub Actions se richiesto.
5. Il workflow "Build JARVIS APK" parte al push oppure può essere avviato da Actions > Build JARVIS APK > Run workflow.
6. Quando termina con esito verde, apri la singola esecuzione e scarica l'artifact "JARVIS-debug-apk".
7. Estrai lo ZIP dell'artifact: contiene app-debug.apk. Aprilo su Android e autorizza l'installazione da quella fonte se Android lo richiede.

Nota: GitHub Actions compila il progetto su un server cloud; Acode sul telefono serve solo per gestire i file. Non inserire password o chiavi API nel repository.
