# Registro delle modifiche — S-IT-3Kopier

Tutte le modifiche significative a S-IT-3Kopier, dalla più recente.

## v3.5.1 — dicembre 2026 · Spostamento sicuro

Aggiornamento consigliato per chi usa «Sposta».

- **Risolto:** Durante lo spostamento, un file di origine viene eliminato solo quando si trova completo nella destinazione. Se nella destinazione c'è già un file con lo stesso nome ma contenuto diverso, che non viene sovrascritto, il file di origine viene mantenuto e il registro ne indica il motivo.
- **Risolto:** Se un'esecuzione si interrompe, ad esempio per spazio insufficiente nella destinazione, nella destinazione non resta alcun file incompleto. Un file di destinazione esistente resta invariato.
- **Risolto:** Le attività in cui origine e destinazione sono la stessa cartella, o in cui la destinazione si trova all'interno dell'origine, non vengono eseguite e vengono segnalate come errore.
- **Risolto:** I nomi di file lunghi abbreviati ora sono univoci. I file già abbreviati da una versione precedente vengono salvati una volta con il nuovo nome.
- **Risolto:** Una nuova pianificazione giornaliera o settimanale non parte più subito se l'orario impostato oggi è già passato, ma alla prossima esecuzione indicata.
- Profili, filtri e impostazioni esistenti restano invariati.

## v3.5 — dicembre 2026 · Modalità scura e copie su NAS più rapide

- **Nuovo:** Modalità scura – una casella in ⚙ porta tutte le finestre, incluso il pianificatore, a sfondi scuri e testo chiaro. Più riposante per gli occhi durante un lungo lavoro al monitor; disposizione e pulsanti restano invariati.
- **Migliorato:** Le copie verso NAS e unità di rete sono molto più rapide quando la maggior parte dei file si trova già nella destinazione: i file invariati vengono ora riconosciuti molto più in fretta. La copia in sé è invariata.
- **Risolto:** Un profilo non si poteva eliminare, e «Nuovo» con un nome già usato sovrascriveva il profilo esistente. Ora l’eliminazione funziona e un nome già usato mostra un avviso.
- **Risolto:** Correzioni dei testi in diverse lingue.
- Profili, filtri e impostazioni esistenti restano invariati.

## v3.3.2.15 — settembre 2026 · Diciotto lingue e directory del programma riordinata

- **Nuovo:** Dodici nuove lingue – **croato, sloveno, serbo, bosniaco, montenegrino, bulgaro, macedone, albanese, rumeno, turco, polacco e danese**. Ora il programma parla diciotto lingue. Anche il nome del programma cambia: 3Kopiraj, 3Copiază, 3Kopyala, 3Kopiuj.
- Come di consueto, sono tradotti l'interfaccia, le finestre di dialogo, i messaggi, la pianificazione e i registri; ogni lingua dispone di una propria pagina di aiuto.
- **Nuovo:** La directory del programma è ora ordinata. I file delle lingue, le pagine di aiuto, le impostazioni e i profili si trovano ora nelle rispettive cartelle (`Lang`, `Help`, `Config`, `Profile`); nella cartella principale rimangono solo il programma e `_internal`. Le installazioni esistenti vengono riorganizzate automaticamente al primo avvio; profili, pianificazioni e impostazioni vengono conservati e non devono essere modificati.
- **Nuovo:** Anche il programma di installazione parla diciotto lingue. I relativi file linguistici si trovano ora accanto al file di installazione invece che al suo interno, consentendo di aggiungere altre lingue senza una nuova versione del programma.
- **Migliorato:** La selezione della lingua sotto ⚙ si adatta al numero di lingue trovate – due, tre o quattro colonne. Le bandiere sono allineate a sinistra, per un aspetto ordinato anche con diciotto voci.
- **Migliorato:** Le pagine di aiuto non rimandano più l'una all'altra. L'aiuto segue invece la lingua impostata sotto ⚙, così nessun collegamento porta a una pagina inesistente se un pacchetto non contiene tutte le lingue.
- Le funzionalità non sono cambiate – profili, filtri e impostazioni esistenti rimangono invariati.

## v3.3.2.10 — settembre 2026 · Olandese e italiano

- **Nuovo:** Due nuove lingue – **olandese** e **italiano**. Ora il programma parla sei lingue. Anche il nome del programma cambia: 3Kopieer e 3Copia.
- Come di consueto, sono tradotti l'interfaccia, le finestre di dialogo, i messaggi, la pianificazione e i registri; entrambe le lingue dispongono di una propria pagina di aiuto.
- La barra delle lingue in tutte le pagine di aiuto ora mostra sei lingue.
- Il programma stesso non è cambiato – profili, filtri e impostazioni esistenti rimangono invariati.

## v3.3.2.9 — agosto 2026 · Versione internazionale

- **Nuovo:** Il programma parla quattro lingue – tedesco, inglese, francese e spagnolo. La lingua viene scelta durante l'installazione e può essere modificata in qualsiasi momento sotto ⚙; la selezione mostra la relativa bandiera per ogni lingua. Anche il nome del programma cambia: 3Kopier, 3Copy, 3Copier, 3Copiar.
- Sono tradotti l'interfaccia, tutte le finestre di dialogo, i messaggi durante la copia, la pianificazione e i registri. Ogni lingua dispone di una propria pagina di aiuto; le pagine sono collegate tra loro.
- I nomi dei file e le impostazioni rimangono uguali in tutte le lingue (`3Kopier.ini`, profili come `.3ko`, cartella `Logs`); il cambio di lingua non modifica i profili, i filtri e le impostazioni esistenti.
- **Migliorato:** Le impostazioni (⚙) sono ora disposte su due colonne – a sinistra lingua e ridimensionamento, a destra conservazione e livello di dettaglio dei registri. La finestra è ora molto più bassa e si adatta completamente allo schermo anche con un ridimensionamento elevato.
- **Migliorato:** I pulsanti della barra dei profili si adattano alla lunghezza delle relative etichette, garantendo spazio sufficiente per il testo in ogni lingua.

## v3.3.2.8 — agosto 2026

- **Nuovo:** Tolleranza dei timestamp contro le differenze su NAS e unità di rete – nella modalità "solo se più recente", i file invariati non vengono più erroneamente riconosciuti come più recenti a causa di differenze di un secondo nei timestamp e ricopiati a ogni esecuzione (tolleranza di 2 secondi, come Robocopy /FFT).
- **Nuovo:** Simbolo 🛡 per ogni profilo (accanto a 🚫) – imposta questa tolleranza (Automatico / Sempre / Disattivato); "Automatico" agisce solo sui percorsi di rete `\` ed è l'impostazione predefinita, "Sempre" è utile per le unità di rete collegate come lettere di unità (`X:`, `Y:` …).
- **Migliorato:** I percorsi nella panoramica dei lavori non vengono più tagliati sul bordo, ma abbreviati in modo ordinato (inizio…fine); il percorso completo viene mostrato nel tooltip.
- **Risolto:** La finestra delle operazioni non poteva essere ridotta a icona all'avvio dalla finestra di pianificazione aperta; il pulsante di chiusura (X) ora si comporta come ⏹ Stop e interrompe correttamente solo quell'esecuzione.

## v3.3.2 — luglio 2026

- **Nuovo:** Indicazione della velocità – durante la copia, la barra di stato mostra la velocità di trasferimento attuale (ad es. `157.4 MB/s`), anche nella finestra di avanzamento della pianificazione.
- **Nuovo:** Filtri dei lavori (🔰) per ogni lavoro – esclusioni aggiuntive solo per quel lavoro oppure una regola SOLO ("copia solo determinati tipi di file"), ad es. lavoro 1 solo `*.pdf`. Il simbolo 🔰 diventa verde quando è impostata una regola; le esclusioni a livello di profilo continuano ad essere applicate.
- **Nuovo:** Livello di dettaglio dei registri selezionabile (⚙) – Compatto (predefinito) con una riga riepilogativa per ogni lavoro, Dettagliato con una riga per ogni directory; gli errori vengono sempre riportati per esteso nel registro.
- **Nuovo:** Coda per la pianificazione – le esecuzioni sovrapposte non vengono più perse, ma vengono eseguite una dopo l'altra; le finestre dei risultati non bloccano l'esecuzione successiva, ⏹ Stop interrompe solo quella in corso. La finestra delle operazioni appare anche in modalità tray e può essere ridotta a icona; gli annullamenti vengono registrati come "RISULTATO (ANNULLATO)".

## v3.3.1 — luglio 2026 · Passaggio a Python

- Passaggio completo da AutoIt a Python – funzionamento e procedura rimangono invariati, i file di profilo esistenti `3Kopier.ini` e `.3ko` continuano a funzionare senza modifiche.
- Le operazioni di copia vengono eseguite in background – l'interfaccia rimane reattiva anche con moltissimi file o unità di rete lente; copia a blocchi, "Stop" ha effetto immediato.
- **Nuovo:** Pianificazione automatica – esecuzione dei profili secondo un programma in background, inclusi modalità silenziosa e funzionamento nel tray con avvio automatico.
- **Nuovo:** Elenco delle esclusioni – esclude dalla copia file e intere cartelle (cache dei browser, file temporanei, grandi formati immagine); include impostazioni predefinite, modificabili per profilo.
- **Nuovo:** Modalità sospensione dopo la copia come alternativa allo spegnimento (le due opzioni si escludono a vicenda).
- Nuove impostazioni (⚙): ridimensionamento 90–200 %, conservazione dei registri (da 1 giorno a illimitata) con pulizia immediata; ora i registri sono un file separato per ogni esecuzione nella cartella `Logs`.
- Finestra dei risultati rivista (una colonna separata per ogni lavoro); il menu a discesa dei profili carica immediatamente senza pulsante "Carica"; i percorsi molto lunghi vengono abbreviati (inizio…fine), il percorso completo è nel tooltip.
- Percorsi di rete/NAS (UNC) migliorati, calcolo della quantità di dati senza blocchi; il riepilogo del risultato è ora in alto; piccole correzioni del layout; `Lizenz.txt` incluso.

## v3.2.1 — versione AutoIt

- Gestione automatica dei percorsi lunghi (MAX_PATH): i percorsi di destinazione oltre 260 caratteri vengono abbreviati automaticamente – prima il nome del file, se necessario anche l'ultima sottocartella. I nomi abbreviati ricevono il contrassegno `-3k`.
- La quantità di dati viene considerata correttamente nella visualizzazione e nella barra di avanzamento anche con percorsi lunghi.
- La dimensione del registro viene limitata automaticamente a 512 KB – le voci più vecchie vengono rimosse, mentre le esecuzioni attuali vengono conservate.

## v3.2.0 — versione AutoIt

- Le opzioni Sovrascrivi/Sposta per ogni lavoro vengono ora salvate sia nell'INI sia nei profili `.3ko`.
- Le directory di destinazione vengono create prima della verifica; i percorsi di rete vengono ignorati durante il calcolo della quantità di dati senza causare blocchi.
- Correzioni grafiche: rivisti gli spazi nell'intestazione, le larghezze delle etichette e le posizioni delle caselle di controllo.

---

© 2026 Sattler IT-Service, Greifenstein · Autore: Hans Udo Sattler
