# Dnevnik promjena — S-IT-3Kopier

Sve značajne promjene u programu S-IT-3Kopier, najnovije promjene prve.

## v3.5.1 — prosinac 2026. · Sigurno premještanje

Preporučeno ažuriranje za sve koji koriste „Premjesti”.

- **Ispravljeno:** Pri premještanju izvorna se datoteka briše tek kada se u cijelosti nalazi u odredištu. Ako u odredištu već postoji datoteka istog naziva s drugačijim sadržajem koja se ne prepisuje, izvorna datoteka ostaje sačuvana, a dnevnik navodi razlog.
- **Ispravljeno:** Ako se pokretanje prekine, primjerice zbog nedostatka prostora u odredištu, u odredištu ne ostaje nepotpuna datoteka. Postojeća odredišna datoteka ostaje nepromijenjena.
- **Ispravljeno:** Zadaci u kojima su izvor i odredište ista mapa ili se odredište nalazi unutar izvora ne izvršavaju se i prijavljuju se kao pogreška.
- **Ispravljeno:** Skraćeni dugi nazivi datoteka sada su jedinstveni. Datoteke koje je skratila neka ranija verzija jednom se spremaju pod novim nazivom.
- **Ispravljeno:** Novi dnevni ili tjedni raspored više se ne pokreće odmah ako je postavljeno vrijeme danas već prošlo, nego u prikazanom sljedećem terminu.
- Postojeći profili, filtri i postavke ostaju nepromijenjeni.

## v3.5 — prosinac 2026. · Tamni prikaz i brži prijenosi na NAS

- **Novo:** Tamni prikaz – kvačica pod ⚙ prebacuje sve prozore, uključujući raspoređivač, na tamnu pozadinu i svijetli tekst. Štedi oči pri dugom radu za zaslonom; raspored i gumbi ostaju isti.
- **Poboljšano:** Prijenosi na NAS i mrežne pogone znatno su brži kad je većina datoteka već na odredištu – nepromijenjene datoteke sada se prepoznaju mnogo brže. Samo kopiranje nije promijenjeno.
- **Ispravljeno:** Profil se nije mogao izbrisati, a „Novo“ s već korištenim imenom prepisivalo je postojeći profil. Brisanje sada radi, a za zauzeto ime pojavljuje se obavijest.
- **Ispravljeno:** Ispravci tekstova u više jezika.
- Postojeći profili, filtri i postavke ostaju nepromijenjeni.

## v3.3.2.15 — rujan 2026. · Osamnaest jezika i uredan direktorij programa

- **Novo:** Dvanaest dodatnih jezika – **hrvatski, slovenski, srpski, bosanski, crnogorski, bugarski, makedonski, albanski, rumunjski, turski, poljski i danski**. Program sada govori osamnaest jezika. Sukladno tome mijenja se i naziv programa: 3Kopiraj, 3Copiază, 3Kopyala, 3Kopiuj.
- Kao i dosad, prevedeni su sučelje, dijalozi, poruke, raspoređivanje i zapisnici; svaki jezik ima vlastitu stranicu pomoći.
- **Novo:** Direktorij programa sada je uredan. Jezične datoteke, stranice pomoći, postavke i profili sada se nalaze u vlastitim mapama (`Lang`, `Help`, `Config`, `Profile`); u glavnom direktoriju ostaju samo program i `_internal`. Postojeće instalacije automatski se reorganiziraju pri prvom pokretanju – profili, rasporedi i postavke ostaju sačuvani i ne treba ih mijenjati.
- **Novo:** I instalacijski program sada govori osamnaest jezika. Njegove jezične datoteke sada se nalaze uz instalacijsku datoteku umjesto unutar nje, pa se novi jezici mogu dodavati bez nove verzije programa.
- **Poboljšano:** Odabir jezika pod ⚙ prilagođava se broju pronađenih jezika – dvije, tri ili četiri kolone. Zastavice su poravnate ulijevo, što daje uredan izgled i s osamnaest stavki.
- **Poboljšano:** Stranice pomoći više ne upućuju jedna na drugu. Pomoć sada prati jezik postavljen pod ⚙, tako da nijedna poveznica više ne vodi na nepostojeću stranicu ako paket ne sadrži sve jezike.
- Funkcionalnost se nije promijenila – postojeći profili, filtri i postavke ostaju nepromijenjeni.

## v3.3.2.10 — rujan 2026. · Nizozemski i talijanski

- **Novo:** Dva dodatna jezika – **nizozemski** i **talijanski**. Program sada govori šest jezika. Sukladno tome mijenja se i naziv programa: 3Kopieer i 3Copia.
- Kao i dosad, prevedeni su sučelje, dijalozi, poruke, raspoređivanje i zapisnici; oba jezika imaju vlastitu stranicu pomoći.
- Jezična traka na svim stranicama pomoći sada prikazuje šest jezika.
- Sam program nije promijenjen – postojeći profili, filtri i postavke ostaju nepromijenjeni.

## v3.3.2.9 — kolovoz 2026. · Međunarodna verzija

- **Novo:** Program govori četiri jezika – njemački, engleski, francuski i španjolski. Jezik se odabire tijekom instalacije i u bilo kojem trenutku može promijeniti pod ⚙; uz svaki jezik prikazana je pripadajuća zastavica. Sukladno tome mijenja se i naziv programa: 3Kopier, 3Copy, 3Copier, 3Copiar.
- Prevedeni su sučelje, svi dijalozi, poruke tijekom kopiranja, raspoređivanje i zapisnici. Svaki jezik ima vlastitu stranicu pomoći; stranice su međusobno povezane.
- Nazivi datoteka i postavke ostaju isti u svim jezicima (`3Kopier.ini`, profili kao `.3ko`, mapa `Logs`) – promjena jezika ne utječe na postojeće profile, filtre i postavke.
- **Poboljšano:** Postavke (⚙) sada su raspoređene u dvije kolone – lijevo jezik i skaliranje, desno zadržavanje i razina detalja zapisnika. Prozor je zbog toga znatno niži i potpuno stane na zaslon čak i pri visokom skaliranju.
- **Poboljšano:** Gumbi trake profila prilagođavaju se duljini svoje oznake kako bi tekst na svakom jeziku imao dovoljno prostora.

## v3.3.2.8 — kolovoz 2026.

- **Novo:** Tolerancija vremenskih oznaka na NAS-u i mrežnim pogonima – u načinu „samo ako je novije” nepromijenjene se datoteke više ne prepoznaju pogrešno kao novije zbog odstupanja od jedne sekunde u vremenskim oznakama i ne kopiraju se ponovno pri svakom pokretanju (tolerancija od 2 sekunde, kao kod Robocopy /FFT).
- **Novo:** Simbol 🛡 za svaki profil (uz 🚫) – postavlja ovu toleranciju (Automatski / Uvijek / Isključeno); „Automatski” djeluje samo na mrežne putanje `\` i zadana je postavka, „Uvijek” pomaže kod mrežnih pogona povezanih slovom pogona (`X:`, `Y:` …).
- **Poboljšano:** Putanje u pregledu zadataka više se ne odrezuju na rubu, nego se uredno skraćuju (početak…kraj); puna putanja prikazuje se u tooltipu.
- **Ispravljeno:** Prozor radnji nije se mogao minimizirati pri pokretanju iz otvorenog prozora raspoređivanja; gumb za zatvaranje (X) sada se ponaša kao ⏹ Stop i ispravno prekida samo to pokretanje.

## v3.3.2 — srpanj 2026.

- **Novo:** Prikaz brzine – statusna traka tijekom kopiranja prikazuje trenutačnu brzinu prijenosa (npr. `157.4 MB/s`), također u prozoru napretka raspoređivanja.
- **Novo:** Filtri zadataka (🔰) za svaki zadatak – dodatna izuzimanja samo za taj zadatak ili pravilo SAMO („kopiraj samo određene vrste datoteka”), npr. zadatak 1 samo `*.pdf`. Simbol 🔰 postaje zelen kada je postavljeno pravilo; izuzimanja na razini profila i dalje se dodatno primjenjuju.
- **Novo:** Razina detalja zapisnika može se odabrati (⚙) – Kompaktno (zadano) s jednom sažetom retkom po zadatku, Detaljno s jednom retkom po direktoriju; pogreške su uvijek u zapisniku navedene u cijelosti.
- **Novo:** Red čekanja za raspoređivanje – pokretanja koja se preklapaju više se ne gube, nego se izvršavaju jedno za drugim; prozori rezultata ne blokiraju sljedeće pokretanje, ⏹ Stop prekida samo trenutačno pokretanje. Prozor radnji pojavljuje se i u tray načinu rada i može se minimizirati; prekidi se u zapisniku bilježe kao „REZULTAT (PREKINUTO)”.

## v3.3.1 — srpanj 2026. · Prelazak na Python

- Potpuni prelazak s AutoIta na Python – način rada i tijek postupka ostali su nepromijenjeni, postojeće datoteke profila `3Kopier.ini` i `.3ko` i dalje rade bez prilagodbi.
- Operacije kopiranja izvršavaju se u pozadini – sučelje ostaje odzivno i s vrlo velikim brojem datoteka ili sporim mrežnim pogonima; kopiranje u blokovima, „Stop” djeluje odmah.
- **Novo:** Automatsko raspoređivanje – izvršavanje profila prema rasporedu u pozadini, uključujući tihi način rada i rad u trayu s automatskim pokretanjem.
- **Novo:** Popis izuzetaka – datoteke i cijele mape (predmemorije preglednika, privremene datoteke, veliki formati slika) mogu se izuzeti iz kopiranja; uključene su zadane postavke koje se mogu prilagoditi za svaki profil.
- **Novo:** Način mirovanja nakon kopiranja kao alternativa isključivanju računala (obje se opcije međusobno isključuju).
- Nove postavke (⚙): skaliranje 90–200 %, zadržavanje zapisnika (od 1 dana do neograničeno) uz trenutačno čišćenje; zapisnici su sada zasebna datoteka za svako pokretanje u mapi `Logs`.
- Prozor rezultata je izmijenjen (zasebna kolona za svaki zadatak); padajući izbornik profila učitava se odmah bez gumba „Učitaj”; vrlo duge putanje prikazuju se skraćeno (početak…kraj), a puna putanja nalazi se u tooltipu.
- Mrežne/NAS putanje (UNC) poboljšane su, izračun količine podataka odvija se bez zamrzavanja; sažetak rezultata sada je na vrhu; manje korekcije rasporeda; `Lizenz.txt` je uključen.

## v3.2.1 — verzija AutoIt

- Automatsko upravljanje dugim putanjama (MAX_PATH): odredišne putanje dulje od 260 znakova automatski se skraćuju – najprije naziv datoteke, a po potrebi i posljednja podmapa. Skraćeni nazivi dobivaju oznaku `-3k`.
- Količina podataka ispravno se uzima u obzir u prikazu i traci napretka čak i kod dugih putanja.
- Veličina zapisnika automatski je ograničena na 512 KB – najstariji unosi se uklanjaju, a trenutačna pokretanja ostaju sačuvana.

## v3.2.0 — verzija AutoIt

- Opcije Prepiši/Premjesti za svaki zadatak sada se spremaju i u INI i u profile `.3ko`.
- Odredišni direktoriji stvaraju se prije provjere; mrežne putanje preskaču se pri izračunu količine podataka bez zamrzavanja programa.
- Vizualne korekcije: dorađeni su razmaci zaglavlja, širine oznaka i položaji potvrdnih okvira.

---

© 2026 Sattler IT-Service, Greifenstein · Autor: Hans Udo Sattler
