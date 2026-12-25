# Dnevnik promjena — S-IT-3Kopier

Sve značajne promjene S-IT-3Kopiera, najnovije prvo.

## v3.5.1 — Decembar 2026 · Sigurno premještanje

Preporučeno ažuriranje za sve koji koriste „Premjesti“.

- **Ispravljeno:** Pri premještanju se izvorna datoteka briše tek kada se u potpunosti nalazi u cilju. Ako u cilju već postoji datoteka istog naziva s drugačijim sadržajem koja se ne prepisuje, izvorna datoteka ostaje sačuvana, a dnevnik navodi razlog.
- **Ispravljeno:** Ako se pokretanje prekine, na primjer zbog nedostatka prostora u cilju, u cilju ne ostaje nepotpuna datoteka. Postojeća ciljna datoteka ostaje nepromijenjena.
- **Ispravljeno:** Zadaci u kojima su izvor i cilj ista mapa ili se cilj nalazi unutar izvora ne izvršavaju se i prijavljuju se kao greška.
- **Ispravljeno:** Skraćeni dugi nazivi datoteka sada su jedinstveni. Datoteke koje je skratila neka ranija verzija jednom se spremaju pod novim nazivom.
- **Ispravljeno:** Novi dnevni ili sedmični raspored više se ne pokreće odmah ako je postavljeno vrijeme danas već prošlo, nego u prikazanom sljedećem terminu.
- Postojeći profili, filteri i postavke ostaju nepromijenjeni.

## v3.5 — Decembar 2026 · Tamni prikaz i brži prenosi na NAS

- **Novo:** Tamni prikaz – kvačica pod ⚙ prebacuje sve prozore, uključujući raspored, na tamnu pozadinu i svijetli tekst. Štedi oči pri dugom radu za ekranom; raspored i dugmad ostaju isti.
- **Poboljšano:** Prenosi na NAS i mrežne diskove znatno su brži kada je većina datoteka već na odredištu – nepromijenjene datoteke se sada prepoznaju mnogo brže. Samo kopiranje nije promijenjeno.
- **Ispravljeno:** Profil se nije mogao izbrisati, a „Novo“ sa već korištenim imenom prepisivalo je postojeći profil. Brisanje sada radi, a za zauzeto ime pojavljuje se obavještenje.
- **Ispravljeno:** Ispravke tekstova u više jezika.
- Postojeći profili, filteri i postavke ostaju nepromijenjeni.

## v3.3.2.15 — Septembar 2026 · Osamnaest jezika i uredan programski direktorij

- **Novo:** Dvanaest dodatnih jezika – **Hrvatski, Slovenski, Srpski, Bosanski, Crnogorski, Bugarski, Makedonski, Albanski, Rumunski, Turski, Poljski i Danski**. Alat sada govori osamnaest jezika. Naziv programa se mijenja: 3Kopiraj, 3Copiază, 3Kopyala, 3Kopiuj.
- Kao i obično, interfejs, dijalozi, poruke, raspored i dnevnici su prevedeni; svaki jezik ima svoju stranicu pomoći.
- **Novo:** Programski direktorij je sada uredan. Jezičke datoteke, stranice pomoći, postavke i profili sada se nalaze u vlastitim mapama (`Lang`, `Help`, `Config`, `Profile`); na vrhu ostaju samo program i `_internal`. Postojeće instalacije se same reorganizuju pri prvom pokretanju – profili, rasporedi i postavke ostaju sačuvani i ne treba ih dirati.
- **Novo:** Instalacijski program također govori osamnaest jezika. Njegove jezičke datoteke sada se nalaze pored instalacijske datoteke umjesto unutar nje, što omogućava dodavanje dodatnih jezika bez nove verzije programa.
- **Poboljšano:** Izbor jezika pod ⚙ prilagođava se broju pronađenih jezika – dva, tri ili četiri kolone. Zastavice su poravnate lijevo, što daje miran prikaz čak i sa osamnaest unosa.
- **Poboljšano:** Stranice pomoći više ne upućuju jedna na drugu. Umjesto toga, pomoć prati jezik postavljen pod ⚙ – tako da nijedna veza ne vodi u prazno ako paket ne sadrži sve jezike.
- Opseg funkcija ostaje nepromijenjen – postojeći profili, filteri i postavke ostaju nepromijenjeni.

## v3.3.2.10 — Septembar 2026 · Holandski i Italijanski

- **Novo:** Dva dodatna jezika – **Holandski** i **Italijanski**. Alat sada govori šest jezika. Naziv programa se mijenja: 3Kopieer i 3Copia.
- Kao i obično, interfejs, dijalozi, poruke, raspored i dnevnici su prevedeni; oba jezika imaju svoju stranicu pomoći.
- Jezička traka na svim stranicama pomoći sada prikazuje šest jezika.
- Sam program ostaje nepromijenjen – postojeći profili, filteri i postavke ostaju nepromijenjeni.

## v3.3.2.9 — Avgust 2026 · Međunarodna verzija

- **Novo:** Alat sada govori četiri jezika – Njemački, Engleski, Francuski i Španski. Jezik se bira tokom instalacije i može se promijeniti u bilo kojem trenutku pod ⚙; izbor prikazuje odgovarajuću zastavicu za svaki jezik. Naziv programa se mijenja: 3Kopier, 3Copy, 3Copier, 3Copiar.
- Prevedeni su interfejs, svi dijalozi, poruke tokom kopiranja, raspored i dnevnici. Svaki jezik ima svoju stranicu pomoći; stranice su međusobno povezane.
- Nazivi datoteka i postavke ostaju isti na svim jezicima (`3Kopier.ini`, profili kao `.3ko`, mapa `Logs`) – promjena jezika ne utiče na postojeće profile, filtere i postavke.
- **Poboljšano:** Postavke (⚙) sada su prikazane u dvije kolone – lijevo jezik i skaliranje, desno čuvanje dnevnika i obim. Prozor je znatno niži i u potpunosti stane na ekran čak i pri visokom skaliranju.
- **Poboljšano:** Dugmad profilne trake prilagođavaju se dužini svog natpisa, osiguravajući dovoljnu marginu za tekst na svakom jeziku.

## v3.3.2.8 — Avgust 2026

- **Novo:** Tolerancija vremenske oznake protiv odstupanja na NAS i mrežnim diskovima – u režimu "samo ako je novije", nepromijenjene datoteke se više ne prepoznaju pogrešno kao novije zbog odstupanja u sekundama i ponovo kopiraju pri svakom pokretanju (tolerancija od 2 sekunde, poput Robocopy /FFT).
- **Novo:** 🛡 ikona po profilu (pored 🚫) – postavlja ovu toleranciju (Automatski / Uvijek / Isključeno); "Automatski" djeluje samo na `\\` mrežne putanje i podrazumijevano je, "Uvijek" pomaže kod mapiranih mrežnih diskova (`X:`, `Y:` …).
- **Poboljšano:** Putanje u pregledu zadataka više se ne odsijecaju na ivici, već se uredno prikazuju skraćeno (početak…kraj); puna putanja prikazana je u opisu alata.
- **Ispravljeno:** Prozor akcije nije se mogao minimizovati pri pokretanju iz otvorenog prozora rasporeda; dugme za zatvaranje (X) sada djeluje kao ⏹ Stop i prekida samo to jedno pokretanje na čist način.

## v3.3.2 — Juli 2026

- **Novo:** Prikaz brzine – statusna traka prikazuje trenutnu brzinu prijenosa tokom kopiranja (npr. `157.4 MB/s`), također u prozoru napretka rasporeda.
- **Novo:** Filteri zadataka (🔰) po zadatku – dodatna isključenja samo za taj zadatak ili SAMO pravilo ("kopiraj samo određene vrste datoteka"), npr. Zadatak 1 samo `*.pdf`. 🔰 ikona postaje zelena čim je pravilo postavljeno; isključenja na nivou profila i dalje se dodatno primjenjuju.
- **Novo:** Obim dnevnika po izboru (⚙) – Sažetak (podrazumijevano) sa jednim redom sažetka po zadatku, Detaljno sa jednim redom po direktoriju; greške su uvijek u potpunosti navedene u dnevniku.
- **Novo:** Red čekanja za raspored – kolizijska pokretanja se više ne gube, već se izvršavaju jedno za drugim; prozori rezultata ne blokiraju sljedeće pokretanje, ⏹ Stop prekida samo tekuće pokretanje. Prozor akcije pojavljuje se i u Tray režimu i može se minimizovati; prekidi se u dnevniku bilježe kao "REZULTAT (PREKINUTO)".

## v3.3.1 — Juli 2026 · Prebacivanje na Python

- Potpuni prelazak sa AutoIt na Python – upravljanje i tok rada nepromijenjeni, postojeće `3Kopier.ini` i `.3ko` datoteke profila rade bez prilagođavanja.
- Operacije kopiranja rade u pozadini – interfejs ostaje odzivan čak i sa veoma mnogo datoteka ili sporim mrežnim diskovima; kopiranje po blokovima, "Stop" djeluje odmah.
- **Novo:** Automatski raspored – izvršavanje profila prema rasporedu u pozadini, uključujući tihi režim i Tray režim sa automatskim pokretanjem.
- **Novo:** Lista isključenja – isključivanje datoteka i cijelih mapa (keš memorije pregledača, privremene datoteke, veliki formati slika) iz kopiranja; sa ugrađenim podrazumijevanim vrijednostima, prilagodljivo po profilu.
- **Novo:** Režim mirovanja nakon kopiranja kao alternativa gašenju (obe opcije se međusobno isključuju).
- Nova postavke (⚙): Skaliranje 90–200 %, čuvanje dnevnika (1 dan do neograničeno) sa trenutnim čišćenjem; dnevnici sada kao posebna datoteka po pokretanju u mapi `Logs`.
- Prozor rezultata prerađen (posebna kolona po zadatku); padajući izbornik profila učitava se odmah bez dugmeta "Učitaj"; veoma duge putanje prikazuju se skraćeno (početak…kraj), puna putanja u opisu alata.
- Mrežne/NAS putanje (UNC) poboljšane, izračun količine podataka bez zamrzavanja; sažetak rezultata sada je na vrhu; manje korekcije rasporeda; `Lizenz.txt` uključen.

## v3.2.1 — AutoIt verzija

- Automatsko rukovanje dugim putanjama (MAX_PATH): odredišne putanje duže od 260 znakova automatski se skraćuju – prvo naziv datoteke, zatim i posljednja podmapa ako je potrebno. Skraćeni nazivi dobijaju oznaku `-3k`.
- Količina podataka ispravno prikazana u prikazu i traci napretka čak i sa dugim putanjama.
- Veličina dnevnika automatski ograničena na 512 KB – najstariji unosi se uklanjaju, tekuća pokretanja ostaju sačuvana.

## v3.2.0 — AutoIt verzija

- Opcije prepisivanja/premještanja po zadatku sada se čuvaju i u INI i u `.3ko` profile.
- Odredišni direktoriji se kreiraju prije provjere; mrežne putanje se preskaču tokom izračuna količine podataka bez zamrzavanja.
- Vizuelne korekcije: razmaci zaglavlja, širine oznaka i položaji potvrdnih polja prerađeni.

---

© 2026 Sattler IT-Service, Greifenstein · Autor: Hans Udo Sattler