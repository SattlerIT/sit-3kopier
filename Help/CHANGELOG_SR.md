# Dnevnik promena — S-IT-3Kopier

Sve značajne promene S-IT-3Kopiera, najnovije prvo.

## v3.5.1 — Decembar 2026 · Bezbedno premeštanje

Preporučeno ažuriranje za sve koji koriste „Premesti“.

- **Ispravljeno:** Pri premeštanju se izvorna datoteka briše tek kada se u potpunosti nalazi u odredištu. Ako u odredištu već postoji datoteka istog naziva sa drugačijim sadržajem koja se ne prepisuje, izvorna datoteka ostaje sačuvana, a dnevnik navodi razlog.
- **Ispravljeno:** Ako se pokretanje prekine, na primer zbog nedostatka prostora u odredištu, u odredištu ne ostaje nepotpuna datoteka. Postojeća odredišna datoteka ostaje nepromenjena.
- **Ispravljeno:** Zadaci u kojima su izvor i odredište isti folder ili se odredište nalazi unutar izvora ne izvršavaju se i prijavljuju se kao greška.
- **Ispravljeno:** Skraćeni dugi nazivi datoteka sada su jedinstveni. Datoteke koje je skratila neka ranija verzija jednom se čuvaju pod novim nazivom.
- **Ispravljeno:** Novi dnevni ili nedeljni raspored više se ne pokreće odmah ako je podešeno vreme danas već prošlo, nego u prikazanom sledećem terminu.
- Postojeći profili, filteri i postavke ostaju nepromenjeni.

## v3.5 — Decembar 2026 · Tamni prikaz i brži prenosi na NAS

- **Novo:** Tamni prikaz – kvačica pod ⚙ prebacuje sve prozore, uključujući raspored, na tamnu pozadinu i svetli tekst. Štedi oči pri dugom radu za ekranom; raspored i dugmad ostaju isti.
- **Poboljšano:** Prenosi na NAS i mrežne diskove znatno su brži kada je većina datoteka već na odredištu – nepromenjene datoteke se sada prepoznaju mnogo brže. Samo kopiranje nije promenjeno.
- **Ispravljeno:** Profil se nije mogao izbrisati, a „Novo“ sa već korišćenim imenom prepisivalo je postojeći profil. Brisanje sada radi, a za zauzeto ime pojavljuje se obaveštenje.
- **Ispravljeno:** Ispravke tekstova u više jezika.
- Postojeći profili, filteri i postavke ostaju nepromenjeni.

## v3.3.2.15 — Septembar 2026 · Osamnaest jezika i uredan programski direktorijum

- **Novo:** Dvanaest dodatnih jezika – **Hrvatski, Slovenački, Srpski, Bosanski, Crnogorski, Bugarski, Makedonski, Albanski, Rumunski, Turski, Poljski i Danski**. Alat sada govori osamnaest jezika. Naziv programa se menja: 3Kopiraj, 3Copiază, 3Kopyala, 3Kopiuj.
- Kao i obično, interfejs, dijalozi, poruke, raspored i dnevnici su prevedeni; svaki jezik ima svoju stranicu pomoći.
- **Novo:** Programski direktorijum je sada uredan. Jezičke datoteke, stranice pomoći, podešavanja i profili sada se nalaze u sopstvenim fasciklama (`Lang`, `Help`, `Config`, `Profile`); na vrhu ostaju samo program i `_internal`. Postojeće instalacije se same reorganizuju pri prvom pokretanju – profili, rasporedi i podešavanja ostaju sačuvani i ne treba ih dirati.
- **Novo:** Instalacioni program takođe govori osamnaest jezika. Njegove jezičke datoteke sada se nalaze pored instalacione datoteke umesto unutar nje, što omogućava dodavanje dodatnih jezika bez nove verzije programa.
- **Poboljšano:** Izbor jezika pod ⚙ prilagođava se broju pronađenih jezika – dva, tri ili četiri kolone. Zastavice su poravnate levo, što daje miran prikaz čak i sa osamnaest unosa.
- **Poboljšano:** Stranice pomoći više ne upućuju jedna na drugu. Umesto toga, pomoć prati jezik podešen pod ⚙ – tako da nijedna veza ne vodi u prazno ako paket ne sadrži sve jezike.
- Opseg funkcija ostaje nepromenjen – postojeći profili, filteri i podešavanja ostaju nepromenjeni.

## v3.3.2.10 — Septembar 2026 · Holandski i Italijanski

- **Novo:** Dva dodatna jezika – **Holandski** i **Italijanski**. Alat sada govori šest jezika. Naziv programa se menja: 3Kopieer i 3Copia.
- Kao i obično, interfejs, dijalozi, poruke, raspored i dnevnici su prevedeni; oba jezika imaju svoju stranicu pomoći.
- Jezička traka na svim stranicama pomoći sada prikazuje šest jezika.
- Sam program ostaje nepromenjen – postojeći profili, filteri i podešavanja ostaju nepromenjeni.

## v3.3.2.9 — Avgust 2026 · Međunarodna verzija

- **Novo:** Alat sada govori četiri jezika – Nemački, Engleski, Francuski i Španski. Jezik se bira tokom instalacije i može se promeniti u bilo kom trenutku pod ⚙; izbor prikazuje odgovarajuću zastavicu za svaki jezik. Naziv programa se menja: 3Kopier, 3Copy, 3Copier, 3Copiar.
- Prevedeni su interfejs, svi dijalozi, poruke tokom kopiranja, raspored i dnevnici. Svaki jezik ima svoju stranicu pomoći; stranice su međusobno povezane.
- Nazivi datoteka i podešavanja ostaju isti na svim jezicima (`3Kopier.ini`, profili kao `.3ko`, fascikla `Logs`) – promena jezika ne utiče na postojeće profile, filtere i podešavanja.
- **Poboljšano:** Podešavanja (⚙) sada su prikazana u dve kolone – levo jezik i skaliranje, desno čuvanje dnevnika i obim. Prozor je znatno niži i u potpunosti stane na ekran čak i pri visokom skaliranju.
- **Poboljšano:** Dugmad profilne trake prilagođavaju se dužini svog natpisa, obezbeđujući dovoljnu marginu za tekst na svakom jeziku.

## v3.3.2.8 — Avgust 2026

- **Novo:** Tolerancija vremenske oznake protiv odstupanja na NAS i mrežnim diskovima – u režimu "samo ako je novije", nepromenjene datoteke se više ne prepoznaju pogrešno kao novije zbog odstupanja u sekundama i ponovo kopiraju pri svakom pokretanju (tolerancija od 2 sekunde, poput Robocopy /FFT).
- **Novo:** 🛡 ikona po profilu (pored 🚫) – postavlja ovu toleranciju (Automatski / Uvek / Isključeno); "Automatski" deluje samo na `\\` mrežne putanje i podrazumevano je, "Uvek" pomaže kod mapiranih mrežnih diskova (`X:`, `Y:` …).
- **Poboljšano:** Putanje u pregledu zadataka više se ne odsecaju na ivici, već se uredno prikazuju skraćeno (početak…kraj); puna putanja prikazana je u opisu alata.
- **Ispravljeno:** Prozor akcije nije se mogao minimizovati pri pokretanju iz otvorenog prozora rasporeda; dugme za zatvaranje (X) sada deluje kao ⏹ Stop i prekida samo to jedno pokretanje na čist način.

## v3.3.2 — Jul 2026

- **Novo:** Prikaz brzine – statusna traka prikazuje trenutnu brzinu prenosa tokom kopiranja (npr. `157.4 MB/s`), takođe u prozoru napretka rasporeda.
- **Novo:** Filteri zadataka (🔰) po zadatku – dodatna isključenja samo za taj zadatak ili SAMO pravilo ("kopiraj samo određene vrste datoteka"), npr. Zadatak 1 samo `*.pdf`. 🔰 ikona postaje zelena čim je pravilo postavljeno; isključenja na nivou profila i dalje se dodatno primenjuju.
- **Novo:** Obim dnevnika po izboru (⚙) – Sažetak (podrazumevano) sa jednim redom sažetka po zadatku, Detaljno sa jednim redom po direktorijumu; greške su uvek u potpunosti navedene u dnevniku.
- **Novo:** Red čekanja za raspored – kolizijska pokretanja se više ne gube, već se izvršavaju jedno za drugim; prozori rezultata ne blokiraju sledeće pokretanje, ⏹ Stop prekida samo tekuće pokretanje. Prozor akcije pojavljuje se i u Tray režimu i može se minimizovati; prekidi se u dnevniku beleže kao "REZULTAT (PREKINUTO)".

## v3.3.1 — Jul 2026 · Prebacivanje na Python

- Potpuni prelazak sa AutoIt na Python – upravljanje i tok rada nepromenjeni, postojeće `3Kopier.ini` i `.3ko` datoteke profila rade bez prilagođavanja.
- Operacije kopiranja rade u pozadini – interfejs ostaje odzivan čak i sa veoma mnogo datoteka ili sporim mrežnim diskovima; kopiranje po blokovima, "Stop" deluje odmah.
- **Novo:** Automatski raspored – izvršavanje profila prema rasporedu u pozadini, uključujući tihi režim i Tray režim sa automatskim pokretanjem.
- **Novo:** Lista isključenja – isključivanje datoteka i celih fascikli (keš memorije pregledača, privremene datoteke, veliki formati slika) iz kopiranja; sa ugrađenim podrazumevanim vrednostima, prilagodljivo po profilu.
- **Novo:** Režim mirovanja nakon kopiranja kao alternativa gašenju (obe opcije se međusobno isključuju).
- Nova podešavanja (⚙): Skaliranje 90–200 %, čuvanje dnevnika (1 dan do neograničeno) sa trenutnim čišćenjem; dnevnici sada kao posebna datoteka po pokretanju u fascikli `Logs`.
- Prozor rezultata prerađen (posebna kolona po zadatku); padajući izbornik profila učitava se odmah bez dugmeta "Učitaj"; veoma duge putanje prikazuju se skraćeno (početak…kraj), puna putanja u opisu alata.
- Mrežne/NAS putanje (UNC) poboljšane, izračun količine podataka bez zamrzavanja; sažetak rezultata sada je na vrhu; manje korekcije rasporeda; `Lizenz.txt` uključen.

## v3.2.1 — AutoIt verzija

- Automatsko rukovanje dugim putanjama (MAX_PATH): odredišne putanje duže od 260 znakova automatski se skraćuju – prvo naziv datoteke, zatim i poslednja podfascikla ako je potrebno. Skraćeni nazivi dobijaju oznaku `-3k`.
- Količina podataka ispravno prikazana u prikazu i traci napretka čak i sa dugim putanjama.
- Veličina dnevnika automatski ograničena na 512 KB – najstariji unosi se uklanjaju, tekuća pokretanja ostaju sačuvana.

## v3.2.0 — AutoIt verzija

- Opcije prepisivanja/premeštanja po zadatku sada se čuvaju i u INI i u `.3ko` profile.
- Odredišni direktorijumi se kreiraju pre provere; mrežne putanje se preskaču tokom izračuna količine podataka bez zamrzavanja.
- Vizuelne korekcije: razmaci zaglavlja, širine oznaka i položaji potvrdnih polja prerađeni.

---

© 2026 Sattler IT-Service, Greifenstein · Autor: Hans Udo Sattler