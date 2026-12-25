# Ændringslog — S-IT-3Kopier

Alle væsentlige ændringer i S-IT-3Kopier, nyeste først.

## v3.5.1 — december 2026 · Sikker flytning

Anbefalet opdatering for alle, der bruger »Flyt«.

- **Rettet:** Ved flytning slettes en kildefil kun, når den ligger fuldstændigt i destinationen. Findes der allerede en fil med samme navn, men andet indhold, som ikke overskrives, bevares kildefilen, og loggen angiver årsagen.
- **Rettet:** Afbrydes en kørsel, fx fordi der ikke er plads nok i destinationen, efterlades ingen ufuldstændig fil i destinationen. En eksisterende destinationsfil forbliver uændret.
- **Rettet:** Job, hvor kilde og destination er den samme mappe, eller hvor destinationen ligger inden i kilden, udføres ikke og meldes som fejl.
- **Rettet:** Forkortede lange filnavne er nu entydige. Filer, der allerede er forkortet af en tidligere version, gemmes én gang under det nye navn.
- **Rettet:** En ny daglig eller ugentlig plan starter ikke længere med det samme, hvis det indstillede klokkeslæt allerede er passeret i dag, men på det viste næste tidspunkt.
- Eksisterende profiler, filtre og indstillinger forbliver uændrede.

## v3.5 — december 2026 · Mørk visning og hurtigere NAS-kørsler

- **Ny:** Mørk visning – en afkrydsning under ⚙ skifter alle vinduer, også tidsstyringen, til mørk baggrund og lys tekst. Mere skånsomt for øjnene ved langt skærmarbejde; opbygning og knapper forbliver de samme.
- **Forbedret:** Kørsler til NAS og netværksdrev er tydeligt hurtigere, når de fleste filer allerede ligger på målet – uændrede filer genkendes nu meget hurtigere. Selve kopieringen er uændret.
- **Rettet:** En profil kunne ikke slettes, og „Ny“ med et navn, der allerede var i brug, overskrev den eksisterende profil. Sletning virker nu, og et navn i brug giver en meddelelse.
- **Rettet:** Tekstrettelser på flere sprog.
- Eksisterende profiler, filtre og indstillinger forbliver uændrede.

## v3.3.2.15 — september 2026 · Atten sprog og en ryddelig programmappe

- **Ny:** Tolv yderligere sprog – **kroatisk, slovensk, serbisk, bosnisk, montenegrinsk, bulgarsk, makedonsk, albansk, rumænsk, tyrkisk, polsk og dansk**. Programmet taler nu atten sprog. Programnavnet ændres tilsvarende: 3Kopiraj, 3Copiază, 3Kopyala, 3Kopiuj.
- Som sædvanlig er brugerflade, dialoger, meddelelser, tidsplanlægning og logfiler oversat; hvert sprog har sin egen hjælpeside.
- **Ny:** Programmappen er nu ryddelig. Sprogfiler, hjælpesider, indstillinger og profiler ligger nu i deres egne mapper (`Lang`, `Help`, `Config`, `Profile`); kun programmet og `_internal` ligger tilbage i hovedmappen. Eksisterende installationer organiserer sig automatisk ved første start – profiler, tidsplaner og indstillinger bevares og skal ikke ændres.
- **Ny:** Installationsprogrammet taler nu også atten sprog. Dets sprogfiler ligger nu ved siden af installationsfilen i stedet for inde i den, så yderligere sprog kan tilføjes uden en ny programversion.
- **Forbedret:** Sprogvalget under ⚙ tilpasser sig antallet af fundne sprog – to, tre eller fire kolonner. Flagene er venstrejusterede, hvilket giver et roligt udseende selv med atten poster.
- **Forbedret:** Hjælpesiderne henviser ikke længere til hinanden. Hjælpen følger i stedet det sprog, der er valgt under ⚙ – dermed fører ingen henvisning længere til en manglende side, hvis en pakke ikke indeholder alle sprog.
- Funktionaliteten er uændret – eksisterende profiler, filtre og indstillinger forbliver uændrede.

## v3.3.2.10 — september 2026 · Hollandsk og italiensk

- **Ny:** To yderligere sprog – **hollandsk** og **italiensk**. Programmet taler nu seks sprog. Programnavnet ændres tilsvarende: 3Kopieer og 3Copia.
- Som sædvanlig er brugerflade, dialoger, meddelelser, tidsplanlægning og logfiler oversat; begge sprog har deres egen hjælpeside.
- Sprogmenuen på alle hjælpesider viser nu seks sprog.
- Selve programmet er ikke ændret – eksisterende profiler, filtre og indstillinger forbliver uændrede.

## v3.3.2.9 — august 2026 · International version

- **Ny:** Programmet taler fire sprog – tysk, engelsk, fransk og spansk. Sproget vælges under installationen og kan til enhver tid ændres under ⚙; hvert sprog vises med det tilhørende flag. Programnavnet ændres tilsvarende: 3Kopier, 3Copy, 3Copier, 3Copiar.
- Brugerflade, alle dialoger, meddelelser under kopiering, tidsplanlægning og logfiler er oversat. Hvert sprog har sin egen hjælpeside; siderne er forbundet med hinanden.
- Filnavne og indstillinger er de samme på alle sprog (`3Kopier.ini`, profiler som `.3ko`, mappen `Logs`) – et sprogskift påvirker ikke eksisterende profiler, filtre og indstillinger.
- **Forbedret:** Indstillingerne (⚙) vises nu i to kolonner – sprog og skalering til venstre, opbevaring og detaljeringsgrad for logfiler til højre. Vinduet er dermed betydeligt lavere og passer helt på skærmen selv ved høj skalering.
- **Forbedret:** Knapperne i profillinjen tilpasser sig længden af deres tekst, så der er tilstrækkelig plads omkring teksten på hvert sprog.

## v3.3.2.8 — august 2026

- **Ny:** Tidsstempel-tolerance mod afvigelser på NAS- og netværksdrev – i tilstanden „kun hvis nyere” bliver uændrede filer ikke længere fejlagtigt betragtet som nyere på grund af forskelle på et sekund i tidsstemplerne og kopieret igen ved hver kørsel (tolerance på 2 sekunder, som ved Robocopy /FFT).
- **Ny:** 🛡-symbol for hver profil (ved siden af 🚫) – indstiller denne tolerance (Automatisk / Altid / Fra); „Automatisk” gælder kun for `\`-netværksstier og er standardindstillingen, „Altid” hjælper ved netværksdrev, der er tilknyttet et drevbogstav (`X:`, `Y:` …).
- **Forbedret:** Stier i joboversigten bliver ikke længere skåret af ved kanten, men vises forkortet på en pæn måde (start…slut); den fulde sti vises i tooltip.
- **Rettet:** Handlingsvinduet kunne ikke minimeres ved start fra det åbne tidsplanlægningsvindue; luk-knappen (X) fungerer nu som ⏹ Stop og afbryder kun den pågældende kørsel korrekt.

## v3.3.2 — juli 2026

- **Ny:** Hastighedsvisning – statuslinjen viser den aktuelle overførselshastighed under kopiering (f.eks. `157.4 MB/s`), også i tidsplanlægningens statusvindue.
- **Ny:** Jobfiltre (🔰) pr. job – yderligere udelukkelser kun for det pågældende job eller en KUN-regel („kopiér kun bestemte filtyper”), f.eks. job 1 kun `*.pdf`. 🔰-symbolet bliver grønt, når en regel er angivet; profilomfattende udelukkelser gælder fortsat.
- **Ny:** Detaljeringsgraden i loggen kan vælges (⚙) – Kompakt (standard) med én oversigtslinje pr. job, Detaljeret med én linje pr. mappe; fejl vises altid fuldt ud i loggen.
- **Ny:** Kø til tidsplanlægningen – overlappende kørsler går ikke længere tabt, men udføres efter hinanden; resultatvinduer blokerer ikke næste kørsel, ⏹ Stop afbryder kun den aktuelle kørsel. Handlingsvinduet vises også i tray-tilstand og kan minimeres; afbrydelser logges som „RESULTAT (AFBRUDT)”.

## v3.3.1 — juli 2026 · Skift til Python

- Fuldstændigt skift fra AutoIt til Python – betjening og arbejdsgang er uændret, eksisterende `3Kopier.ini`- og `.3ko`-profilfiler fungerer fortsat uden tilpasning.
- Kopieringsprocesserne kører i baggrunden – brugerfladen forbliver responsiv selv ved meget mange filer eller langsomme netværksdrev; blokvis kopiering, „Stop” virker med det samme.
- **Ny:** Automatisk tidsplanlægning – kør profiler efter en tidsplan i baggrunden, inklusive lydløs tilstand og tray-tilstand med automatisk opstart.
- **Ny:** Udelukkelsesliste – filer og hele mapper (browsercaches, midlertidige filer, store billedformater) kan udelukkes fra kopiering; der medfølger standardindstillinger, som kan tilpasses pr. profil.
- **Ny:** Dvaletilstand efter kopiering som alternativ til nedlukning (de to muligheder udelukker hinanden).
- Nye indstillinger (⚙): skalering 90–200 %, opbevaring af logfiler (1 dag til ubegrænset) med øjeblikkelig oprydning; logfiler er nu en separat fil for hver kørsel i mappen `Logs`.
- Resultatvinduet er revideret (separat kolonne for hvert job); profil-dropdown indlæses straks uden knappen „Indlæs”; meget lange stier vises forkortet (start…slut), den fulde sti vises i tooltip.
- Netværks-/NAS-stier (UNC) er forbedret, beregning af datamængde uden frysning; resultatoversigten står nu øverst; mindre layoutkorrektioner; `Lizenz.txt` er inkluderet.

## v3.2.1 — AutoIt-version

- Automatisk håndtering af lange stier (MAX_PATH): destinationsstier over 260 tegn forkortes automatisk – først filnavnet og om nødvendigt også den sidste undermappe. Forkortede navne får mærkningen `-3k`.
- Datamængden vises korrekt og medregnes korrekt i statuslinjen, også ved lange stier.
- Logstørrelsen begrænses automatisk til 512 KB – de ældste poster fjernes, mens aktuelle kørsler bevares.

## v3.2.0 — AutoIt-version

- Indstillingerne Overskriv/Flyt pr. job gemmes nu både i INI-filen og i `.3ko`-profiler.
- Destinationsmapper oprettes før kontrollen; netværksstier springes over ved beregning af datamængden uden at fryse programmet.
- Visuelle rettelser: afstande i overskriften, etiketbredder og placering af afkrydsningsfelter er revideret.

---

© 2026 Sattler IT-Service, Greifenstein · Forfatter: Hans Udo Sattler
