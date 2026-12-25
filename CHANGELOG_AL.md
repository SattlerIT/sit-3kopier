# Regjistri i ndryshimeve — S-IT-3Kopier

Të gjitha ndryshimet e rëndësishme në S-IT-3Kopier, nga më i riu te më i vjetri.

## v3.5.1 — dhjetor 2026 · Zhvendosje e sigurt

Përditësim i rekomanduar për të gjithë ata që përdorin «Zhvendos».

- **Rregulluar:** Gjatë zhvendosjes, skedari burim fshihet vetëm kur ndodhet i plotë në destinacion. Nëse në destinacion ekziston tashmë një skedar me të njëjtin emër, por me përmbajtje tjetër, që nuk mbishkruhet, skedari burim ruhet dhe regjistri tregon arsyen.
- **Rregulluar:** Nëse një ekzekutim ndërpritet, për shembull sepse nuk ka hapësirë të mjaftueshme në destinacion, në destinacion nuk mbetet asnjë skedar i paplotë. Një skedar ekzistues në destinacion mbetet i pandryshuar.
- **Rregulluar:** Detyrat në të cilat burimi dhe destinacioni janë e njëjta dosje ose destinacioni ndodhet brenda burimit nuk ekzekutohen dhe raportohen si gabim.
- **Rregulluar:** Emrat e gjatë të shkurtuar të skedarëve tani janë unikë. Skedarët e shkurtuar tashmë nga një version i mëparshëm ruhen një herë me emrin e ri.
- **Rregulluar:** Një planifikim i ri ditor ose javor nuk nis më menjëherë nëse ora e caktuar ka kaluar sot, por në ekzekutimin e radhës që shfaqet.
- Profilet, filtrat dhe cilësimet ekzistuese mbeten të pandryshuara.

## v3.5 — dhjetor 2026 · Pamje e errët dhe kopjime më të shpejta në NAS

- **E re:** Pamje e errët – një shenjë te ⚙ i kalon të gjitha dritaret, përfshirë planifikuesin, në sfond të errët dhe tekst të çelët. Më e lehtë për sytë gjatë punës së gjatë para ekranit; struktura dhe butonat mbeten të njëjta.
- **Përmirësuar:** Kopjimet në NAS dhe disqe rrjeti janë dukshëm më të shpejta kur shumica e skedarëve ndodhen tashmë në destinacion – skedarët e pandryshuar tani njihen shumë më shpejt. Vetë kopjimi është i pandryshuar.
- **Rregulluar:** Një profil nuk mund të fshihej, dhe „E re“ me një emër tashmë të përdorur e mbishkruante profilin ekzistues. Fshirja tani funksionon, dhe për një emër të zënë shfaqet një njoftim.
- **Rregulluar:** Korrigjime tekstesh në disa gjuhë.
- Profilet, filtrat dhe cilësimet ekzistuese mbeten të pandryshuara.

## v3.3.2.15 — shtator 2026 · Tetëmbëdhjetë gjuhë dhe direktori i rregulluar i programit

- **E re:** Dymbëdhjetë gjuhë të tjera – **kroatisht, sllovenisht, serbisht, boshnjakisht, malazezisht, bullgarisht, maqedonisht, shqip, rumanisht, turqisht, polonisht dhe danisht**. Programi tani flet tetëmbëdhjetë gjuhë. Edhe emri i programit ndryshon sipas gjuhës: 3Kopiraj, 3Copiază, 3Kopyala, 3Kopiuj.
- Si zakonisht, janë përkthyer ndërfaqja, dialogët, mesazhet, planifikimi dhe regjistrat; çdo gjuhë ka faqen e vet të ndihmës.
- **E re:** Direktori i programit tani është i rregulluar. Skedarët e gjuhëve, faqet e ndihmës, cilësimet dhe profilet tani ndodhen në dosjet e tyre (`Lang`, `Help`, `Config`, `Profile`); në direktorinë kryesore mbeten vetëm programi dhe `_internal`. Instalimet ekzistuese riorganizohen automatikisht në nisjen e parë – profilet, oraret dhe cilësimet ruhen dhe nuk kanë nevojë të ndryshohen.
- **E re:** Edhe instaluesi tani flet tetëmbëdhjetë gjuhë. Skedarët e tij gjuhësorë tani ndodhen pranë skedarit të instalimit dhe jo brenda tij, kështu që gjuhë të tjera mund të shtohen pa një version të ri të programit.
- **Përmirësuar:** Zgjedhja e gjuhës nën ⚙ përshtatet me numrin e gjuhëve të gjetura – dy, tre ose katër kolona. Flamujt janë të rreshtuar majtas, duke dhënë një pamje të rregullt edhe me tetëmbëdhjetë hyrje.
- **Përmirësuar:** Faqet e ndihmës nuk lidhen më me njëra-tjetrën. Ndihma tani ndjek gjuhën e vendosur nën ⚙, kështu që asnjë lidhje nuk çon më në një faqe që mungon nëse një paketë nuk përmban të gjitha gjuhët.
- Funksionaliteti nuk ka ndryshuar – profilet, filtrat dhe cilësimet ekzistuese mbeten të pandryshuara.

## v3.3.2.10 — shtator 2026 · Holandisht dhe italisht

- **E re:** Dy gjuhë të tjera – **holandisht dhe italisht**. Programi tani flet gjashtë gjuhë. Edhe emri i programit ndryshon: 3Kopieer dhe 3Copia.
- Si zakonisht, janë përkthyer ndërfaqja, dialogët, mesazhet, planifikimi dhe regjistrat; të dyja gjuhët kanë faqen e tyre të ndihmës.
- Shiriti i gjuhëve në të gjitha faqet e ndihmës tani shfaq gjashtë gjuhë.
- Vetë programi nuk ka ndryshuar – profilet, filtrat dhe cilësimet ekzistuese mbeten të pandryshuara.

## v3.3.2.9 — gusht 2026 · Versioni ndërkombëtar

- **E re:** Programi flet katër gjuhë – gjermanisht, anglisht, frëngjisht dhe spanjisht. Gjuha zgjidhet gjatë instalimit dhe mund të ndryshohet në çdo kohë nën ⚙; zgjedhja shfaq flamurin përkatës për çdo gjuhë. Edhe emri i programit ndryshon: 3Kopier, 3Copy, 3Copier, 3Copiar.
- Janë përkthyer ndërfaqja, të gjithë dialogët, mesazhet gjatë kopjimit, planifikimi dhe regjistrat. Çdo gjuhë ka faqen e vet të ndihmës; faqet janë të lidhura me njëra-tjetrën.
- Emrat e skedarëve dhe cilësimet mbeten të njëjta në të gjitha gjuhët (`3Kopier.ini`, profilet si `.3ko`, dosja `Logs`) – ndryshimi i gjuhës nuk ndikon te profilet, filtrat dhe cilësimet ekzistuese.
- **Përmirësuar:** Cilësimet (⚙) tani shfaqen në dy kolona – majtas gjuha dhe shkallëzimi, djathtas ruajtja dhe niveli i detajeve të regjistrave. Dritarja është kështu dukshëm më e ulët dhe përshtatet plotësisht në ekran edhe me shkallëzim të lartë.
- **Përmirësuar:** Butonat e shiritit të profileve përshtaten me gjatësinë e etiketës së tyre, duke siguruar hapësirë të mjaftueshme për tekstin në çdo gjuhë.

## v3.3.2.8 — gusht 2026

- **E re:** Tolerancë e vulave kohore ndaj devijimeve në NAS dhe disqet e rrjetit – në modalitetin „vetëm nëse është më i ri”, skedarët e pandryshuar nuk njihen më gabimisht si më të rinj për shkak të diferencave prej një sekonde në vulat kohore dhe nuk kopjohen përsëri në çdo ekzekutim (tolerancë prej 2 sekondash, si te Robocopy /FFT).
- **E re:** Simboli 🛡 për çdo profil (pranë 🚫) – vendos këtë tolerancë (Automatik / Gjithmonë / Joaktiv); „Automatik” vepron vetëm për shtigjet e rrjetit `\` dhe është parazgjedhje, ndërsa „Gjithmonë” ndihmon për disqet e rrjetit të lidhura me shkronjë (`X:`, `Y:` …).
- **Përmirësuar:** Shtigjet në përmbledhjen e detyrave nuk priten më në skaj, por shkurtohen në mënyrë të rregullt (fillimi…fundi); shtegu i plotë shfaqet në tooltip.
- **Rregulluar:** Dritarja e veprimit nuk mund të minimizohej kur nisej nga dritarja e hapur e planifikimit; butoni i mbylljes (X) tani sillet si ⏹ Stop dhe ndërpret siç duhet vetëm atë ekzekutim.

## v3.3.2 — korrik 2026

- **E re:** Shfaqja e shpejtësisë – gjatë kopjimit, shiriti i statusit tregon shpejtësinë aktuale të transferimit (p.sh. `157.4 MB/s`), edhe në dritaren e progresit të planifikimit.
- **E re:** Filtra për detyrë (🔰) – përjashtime shtesë vetëm për atë detyrë ose një rregull VETËM („kopjo vetëm lloje të caktuara skedarësh”), p.sh. detyra 1 vetëm `*.pdf`. Simboli 🔰 bëhet i gjelbër sapo vendoset një rregull; përjashtimet në nivel profili vazhdojnë të zbatohen.
- **E re:** Niveli i detajeve të regjistrit mund të zgjidhet (⚙) – Kompakt (parazgjedhje), me një rresht përmbledhës për çdo detyrë, ose i Detajuar, me një rresht për çdo direktori; gabimet shënohen gjithmonë të plota në regjistër.
- **E re:** Radhë për planifikimin – ekzekutimet që përplasen nuk humbasin më, por kryhen njëri pas tjetrit; dritaret e rezultateve nuk bllokojnë ekzekutimin tjetër, ⏹ Stop anulon vetëm atë që po ekzekutohet. Dritarja e veprimit shfaqet edhe në modalitetin tray dhe mund të minimizohet; anulimet regjistrohen si „REZULTAT (ANULUAR)”.

## v3.3.1 — korrik 2026 · Kalimi në Python

- Kalim i plotë nga AutoIt në Python – përdorimi dhe rrjedha e punës mbeten të pandryshuara, skedarët ekzistues të profileve `3Kopier.ini` dhe `.3ko` vazhdojnë të funksionojnë pa ndryshime.
- Operacionet e kopjimit kryhen në sfond – ndërfaqja mbetet reaguese edhe me shumë skedarë ose disqe rrjeti të ngadalta; kopjimi në blloqe, „Stop” vepron menjëherë.
- **E re:** Planifikim automatik – ekzekutimi i profileve sipas një orari në sfond, duke përfshirë modalitetin pa zë dhe modalitetin tray me nisje automatike.
- **E re:** Lista e përjashtimeve – skedarët dhe dosjet e plota (cache të shfletuesve, skedarë të përkohshëm, formate të mëdha imazhesh) mund të përjashtohen nga kopjimi; përfshihen vlera parazgjedhje dhe mund të përshtaten për çdo profil.
- **E re:** Modaliteti i gjumit pas kopjimit si alternativë ndaj fikjes (të dyja opsionet përjashtojnë njëra-tjetrën).
- Cilësime të reja (⚙): shkallëzim 90–200 %, ruajtja e regjistrave (nga 1 ditë deri në pakufi) me pastrim të menjëhershëm; regjistrat tani ruhen si skedar i veçantë për çdo ekzekutim në dosjen `Logs`.
- Dritarja e rezultateve është rishikuar (kolonë e veçantë për çdo detyrë); lista zbritëse e profileve ngarkohet menjëherë pa butonin „Ngarko”; shtigjet shumë të gjata shfaqen të shkurtuara (fillimi…fundi), ndërsa shtegu i plotë shfaqet në tooltip.
- Shtigjet e rrjetit/NAS (UNC) janë përmirësuar, llogaritja e sasisë së të dhënave bëhet pa bllokim; përmbledhja e rezultatit tani është në krye; korrigjime të vogla të paraqitjes; `Lizenz.txt` është përfshirë.

## v3.2.1 — versioni AutoIt

- Trajtim automatik i shtigjeve të gjata (MAX_PATH): shtigjet e destinacionit me më shumë se 260 karaktere shkurtohen automatikisht – fillimisht emri i skedarit, dhe nëse është e nevojshme edhe nëndosja e fundit. Emrat e shkurtuar marrin shenjën `-3k`.
- Sasia e të dhënave merret parasysh saktë në shfaqje dhe në shiritin e progresit edhe me shtigje të gjata.
- Madhësia e regjistrit kufizohet automatikisht në 512 KB – hyrjet më të vjetra hiqen, ndërsa ekzekutimet aktuale ruhen.

## v3.2.0 — versioni AutoIt

- Opsionet Mbishkruaj/Zhvendos për çdo detyrë tani ruhen si në INI ashtu edhe në profilet `.3ko`.
- Direktori i destinacionit krijohet para verifikimit; shtigjet e rrjetit anashkalohen gjatë llogaritjes së sasisë së të dhënave pa shkaktuar bllokim.
- Korrigjime vizuale: janë rishikuar hapësirat e kokës, gjerësitë e etiketave dhe pozicionet e kutive të kontrollit.

---

© 2026 Sattler IT-Service, Greifenstein · Autor: Hans Udo Sattler
