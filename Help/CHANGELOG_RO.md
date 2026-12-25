# Jurnalul modificărilor — S-IT-3Kopier

Toate modificările importante aduse S-IT-3Kopier, de la cea mai recentă.

## v3.5.1 — decembrie 2026 · Mutare sigură

Actualizare recomandată pentru toți cei care folosesc „Mutare”.

- **Remediat:** La mutare, un fișier sursă este șters doar atunci când se află complet în destinație. Dacă în destinație există deja un fișier cu același nume, dar cu alt conținut, care nu este suprascris, fișierul sursă este păstrat, iar jurnalul indică motivul.
- **Remediat:** Dacă o rulare se întrerupe, de exemplu din lipsă de spațiu în destinație, nu rămâne niciun fișier incomplet în destinație. Un fișier de destinație existent rămâne neschimbat.
- **Remediat:** Sarcinile în care sursa și destinația sunt același folder sau în care destinația se află în interiorul sursei nu sunt executate și sunt semnalate ca eroare.
- **Remediat:** Numele lungi de fișiere scurtate sunt acum unice. Fișierele scurtate deja de o versiune anterioară sunt salvate o singură dată sub noul nume.
- **Remediat:** O nouă planificare zilnică sau săptămânală nu mai pornește imediat dacă ora setată a trecut deja astăzi, ci la următoarea rulare afișată.
- Profilurile, filtrele și setările existente rămân neschimbate.

## v3.5 — decembrie 2026 · Afișare întunecată și copieri mai rapide pe NAS

- **Nou:** Afișare întunecată – o bifă în ⚙ trece toate ferestrele, inclusiv planificatorul, pe fundal întunecat și text deschis. Mai odihnitor pentru ochi la lucrul îndelungat la ecran; aranjarea și butoanele rămân aceleași.
- **Îmbunătățit:** Copierile pe NAS și unități de rețea sunt vizibil mai rapide atunci când majoritatea fișierelor se află deja la destinație – fișierele nemodificate sunt acum recunoscute mult mai repede. Copierea propriu-zisă este neschimbată.
- **Remediat:** Un profil nu putea fi șters, iar „Nou” cu un nume deja folosit suprascria profilul existent. Ștergerea funcționează acum, iar la un nume ocupat apare un mesaj.
- **Remediat:** Corecturi de text în mai multe limbi.
- Profilurile, filtrele și setările existente rămân neschimbate.

## v3.3.2.15 — septembrie 2026 · Optsprezece limbi și un director al programului reorganizat

- **Nou:** Douăsprezece limbi suplimentare – **croată, slovenă, sârbă, bosniacă, muntenegreană, bulgară, macedoneană, albaneză, română, turcă, poloneză și daneză**. Programul vorbește acum optsprezece limbi. Și numele programului se schimbă corespunzător: 3Kopiraj, 3Copiază, 3Kopyala, 3Kopiuj.
- Ca de obicei, sunt traduse interfața, dialogurile, mesajele, planificarea și jurnalele; fiecare limbă are propria pagină de ajutor.
- **Nou:** Directorul programului este acum ordonat. Fișierele de limbă, paginile de ajutor, setările și profilurile se află acum în foldere proprii (`Lang`, `Help`, `Config`, `Profile`); în directorul principal rămân doar programul și `_internal`. Instalările existente se reorganizează automat la prima pornire – profilurile, planificările și setările sunt păstrate și nu trebuie modificate.
- **Nou:** Și programul de instalare vorbește optsprezece limbi. Fișierele sale de limbă se află acum lângă fișierul de instalare, în loc să fie incluse în acesta, astfel încât să poată fi adăugate limbi noi fără o versiune nouă a programului.
- **Îmbunătățit:** Selectarea limbii din ⚙ se adaptează la numărul de limbi găsite – două, trei sau patru coloane. Steagurile sunt aliniate la stânga, ceea ce oferă un aspect ordonat chiar și cu optsprezece intrări.
- **Îmbunătățit:** Paginile de ajutor nu mai fac trimitere unele la altele. Ajutorul urmează acum limba selectată în ⚙, astfel încât niciun link să nu mai ducă spre o pagină inexistentă dacă un pachet nu conține toate limbile.
- Funcționalitatea nu s-a schimbat – profilurile, filtrele și setările existente rămân neschimbate.

## v3.3.2.10 — septembrie 2026 · Olandeză și italiană

- **Nou:** Două limbi suplimentare – **olandeză** și **italiană**. Programul vorbește acum șase limbi. Și numele programului se schimbă corespunzător: 3Kopieer și 3Copia.
- Ca de obicei, sunt traduse interfața, dialogurile, mesajele, planificarea și jurnalele; ambele limbi au propria pagină de ajutor.
- Bara de limbi din toate paginile de ajutor afișează acum șase limbi.
- Programul în sine nu s-a schimbat – profilurile, filtrele și setările existente rămân neschimbate.

## v3.3.2.9 — august 2026 · Versiune internațională

- **Nou:** Programul vorbește patru limbi – germană, engleză, franceză și spaniolă. Limba este aleasă în timpul instalării și poate fi schimbată oricând din ⚙; selecția afișează steagul corespunzător pentru fiecare limbă. Și numele programului se schimbă: 3Kopier, 3Copy, 3Copier, 3Copiar.
- Sunt traduse interfața, toate dialogurile, mesajele din timpul copierii, planificarea și jurnalele. Fiecare limbă are propria pagină de ajutor; paginile sunt legate între ele.
- Numele fișierelor și setările rămân identice în toate limbile (`3Kopier.ini`, profile ca `.3ko`, folderul `Logs`) – schimbarea limbii nu afectează profilurile, filtrele și setările existente.
- **Îmbunătățit:** Setările (⚙) sunt afișate acum în două coloane – în stânga limba și scalarea, în dreapta păstrarea și nivelul de detaliu al jurnalelor. Fereastra este astfel mult mai scurtă și încape complet pe ecran chiar și la o scalare mare.
- **Îmbunătățit:** Butoanele din bara de profiluri se adaptează la lungimea etichetelor, astfel încât textul să aibă suficient spațiu în fiecare limbă.

## v3.3.2.8 — august 2026

- **Nou:** Toleranță pentru diferențele de timestamp pe NAS și unități de rețea – în modul „doar dacă este mai nou”, fișierele neschimbate nu mai sunt recunoscute în mod eronat ca fiind mai noi din cauza diferențelor de o secundă ale timestamp-urilor și nu mai sunt copiate la fiecare rulare (toleranță de 2 secunde, ca la Robocopy /FFT).
- **Nou:** Simbolul 🛡 pentru fiecare profil (lângă 🚫) – stabilește această toleranță (Automat / Întotdeauna / Dezactivat); „Automat” acționează numai pentru căile de rețea `\` și este setarea implicită, „Întotdeauna” este util pentru unitățile de rețea mapate cu litere (`X:`, `Y:` …).
- **Îmbunătățit:** Căile din prezentarea generală a sarcinilor nu mai sunt tăiate la margine, ci sunt afișate prescurtat și ordonat (început…sfârșit); calea completă este afișată în tooltip.
- **Remediat:** Fereastra de acțiune nu putea fi minimizată la pornirea din fereastra de planificare deschisă; butonul de închidere (X) se comportă acum ca ⏹ Stop și întrerupe corect doar rularea respectivă.

## v3.3.2 — iulie 2026

- **Nou:** Afișarea vitezei – în timpul copierii, bara de stare afișează viteza actuală de transfer (de ex. `157.4 MB/s`), inclusiv în fereastra de progres a planificării.
- **Nou:** Filtre pentru sarcini (🔰) pentru fiecare sarcină – excluderi suplimentare doar pentru acea sarcină sau o regulă DOAR („copiază numai anumite tipuri de fișiere”), de ex. sarcina 1 doar `*.pdf`. Simbolul 🔰 devine verde când este definită o regulă; excluderile la nivel de profil se aplică în continuare.
- **Nou:** Nivelul de detaliu al jurnalului poate fi selectat (⚙) – Compact (implicit), cu o linie de sumar pentru fiecare sarcină, sau Detaliat, cu o linie pentru fiecare director; erorile sunt întotdeauna înregistrate complet.
- **Nou:** Coadă pentru planificare – rulările care se suprapun nu mai sunt pierdute, ci sunt executate succesiv; ferestrele de rezultat nu blochează următoarea rulare, iar ⏹ Stop întrerupe doar rularea curentă. Fereastra de acțiune apare și în modul tray și poate fi minimizată; anulările sunt înregistrate ca „REZULTAT (ANULAT)”.

## v3.3.1 — iulie 2026 · Trecerea la Python

- Trecere completă de la AutoIt la Python – operarea și fluxul de lucru rămân neschimbate, iar fișierele de profil existente `3Kopier.ini` și `.3ko` funcționează în continuare fără modificări.
- Operațiunile de copiere rulează în fundal – interfața rămâne receptivă chiar și cu foarte multe fișiere sau unități de rețea lente; copiere pe blocuri, „Stop” are efect imediat.
- **Nou:** Planificare automată – executarea profilurilor conform unui program în fundal, inclusiv modul silențios și funcționarea în tray cu pornire automată.
- **Nou:** Listă de excluderi – fișierele și directoarele întregi (cache-uri de browser, fișiere temporare, formate mari de imagine) pot fi excluse de la copiere; sunt incluse valori implicite, configurabile pentru fiecare profil.
- **Nou:** Modul de repaus după copiere, ca alternativă la oprire (cele două opțiuni se exclud reciproc).
- Setări noi (⚙): scalare 90–200 %, păstrarea jurnalelor (de la 1 zi la nelimitat) cu curățare imediată; jurnalele sunt acum câte un fișier separat pentru fiecare rulare în folderul `Logs`.
- Fereastra de rezultate a fost revizuită (câte o coloană separată pentru fiecare sarcină); lista derulantă a profilurilor se încarcă imediat fără butonul „Încarcă”; căile foarte lungi sunt afișate prescurtat (început…sfârșit), calea completă apare în tooltip.
- Căile de rețea/NAS (UNC) au fost îmbunătățite, calcularea volumului de date se face fără blocarea programului; rezumatul rezultatului este acum în partea de sus; mici corecții de aspect; `Lizenz.txt` inclus.

## v3.2.1 — versiunea AutoIt

- Gestionare automată a căilor lungi (MAX_PATH): căile de destinație cu peste 260 de caractere sunt prescurtate automat – mai întâi numele fișierului, iar dacă este necesar și ultimul subdirector. Numele prescurtate primesc marcajul `-3k`.
- Volumul de date este reflectat corect în afișare și în bara de progres chiar și pentru căile lungi.
- Dimensiunea jurnalului este limitată automat la 512 KB – intrările cele mai vechi sunt eliminate, iar rulările curente sunt păstrate.

## v3.2.0 — versiunea AutoIt

- Opțiunile Suprascriere/Mutare pentru fiecare sarcină sunt salvate acum atât în INI, cât și în profilurile `.3ko`.
- Directoarele de destinație sunt create înainte de verificare; căile de rețea sunt omise la calcularea volumului de date, fără blocarea programului.
- Corecții vizuale: au fost revizuite spațierea antetului, lățimile etichetelor și pozițiile casetelor de selectare.

---

© 2026 Sattler IT-Service, Greifenstein · Autor: Hans Udo Sattler
