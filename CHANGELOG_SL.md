# Dnevnik sprememb — S-IT-3Kopier

Vse pomembne spremembe S-IT-3Kopierja, najnovejše najprej.

## v3.5.1 — December 2026 · Varno premikanje

Priporočena posodobitev za vse, ki uporabljajo »Premakni«.

- **Popravljeno:** Pri premikanju se izvorna datoteka izbriše šele, ko je v celoti v cilju. Če v cilju že obstaja datoteka z enakim imenom in drugačno vsebino, ki se ne prepiše, izvorna datoteka ostane ohranjena, dnevnik pa navede razlog.
- **Popravljeno:** Če se izvajanje prekine, na primer zaradi premalo prostora v cilju, v cilju ne ostane nepopolna datoteka. Obstoječa ciljna datoteka ostane nespremenjena.
- **Popravljeno:** Naročila, pri katerih sta vir in cilj ista mapa ali je cilj znotraj vira, se ne izvedejo in se javijo kot napaka.
- **Popravljeno:** Skrajšana dolga imena datotek so zdaj enolična. Datoteke, ki jih je skrajšala že prejšnja različica, se enkrat shranijo pod novim imenom.
- **Popravljeno:** Nov dnevni ali tedenski urnik se ne zažene več takoj, če je nastavljena ura danes že minila, temveč ob prikazanem naslednjem terminu.
- Obstoječi profili, filtri in nastavitve ostanejo nespremenjeni.

## v3.5 — December 2026 · Temni prikaz in hitrejši prenosi na NAS

- **Novo:** Temni prikaz – kljukica pod ⚙ preklopi vsa okna, tudi urnik, na temno ozadje in svetlo besedilo. Prijazneje do oči pri dolgem delu za zaslonom; razporeditev in gumbi ostanejo enaki.
- **Izboljšano:** Prenosi na NAS in omrežne pogone so občutno hitrejši, ko je večina datotek že na cilju – nespremenjene datoteke so zdaj prepoznane veliko hitreje. Samo kopiranje je nespremenjeno.
- **Popravljeno:** Profila ni bilo mogoče izbrisati, »Novo« z že uporabljenim imenom pa je prepisalo obstoječi profil. Brisanje zdaj deluje, pri zasedenem imenu pa se prikaže obvestilo.
- **Popravljeno:** Popravki besedil v več jezikih.
- Obstoječi profili, filtri in nastavitve ostanejo nespremenjeni.

## v3.3.2.15 — September 2026 · Osemnajst jezikov in urejen programski imenik

- **Novo:** Dvanajst dodatnih jezikov – **Hrvaščina, Slovenščina, Srbščina, Bosanščina, Črnogorščina, Bolgarščina, Makedonščina, Albanščina, Romunščina, Turščina, Poljščina in Danščina**. Orodje zdaj govori osemnajst jezikov. Ime programa se spremeni: 3Kopiraj, 3Copiază, 3Kopyala, 3Kopiuj.
- Kot običajno so prevedeni vmesnik, pogovorna okna, sporočila, razporejevalnik in dnevniki; vsak jezik ima svojo stran pomoči.
- **Novo:** Programski imenik je zdaj urejen. Jezikovne datoteke, strani pomoči, nastavitve in profili so zdaj v lastnih mapah (`Lang`, `Help`, `Config`, `Profile`); zgoraj ostaneta le program in `_internal`. Obstoječe namestitve se ob prvem zagonu same uredijo – profili, razporedi in nastavitve ostanejo ohranjeni in jih ni treba spreminjati.
- **Novo:** Namestitveni program prav tako govori osemnajst jezikov. Njegove jezikovne datoteke so zdaj poleg namestitvene datoteke namesto v njej, kar omogoča dodajanje dodatnih jezikov brez nove različice programa.
- **Izboljšano:** Izbira jezika pod ⚙ se prilagodi številu najdenih jezikov – dva, tri ali štiri stolpce. Zastavice so poravnane levo, kar daje miren videz tudi z osemnajstimi vnosi.
- **Izboljšano:** Strani pomoči se ne sklicujejo več druga na drugo. Namesto tega pomoč sledi jeziku, nastavljenemu pod ⚙ – tako nobena povezava ne vodi v prazno, če paket ne vsebuje vseh jezikov.
- Obseg funkcij ostaja nespremenjen – obstoječi profili, filtri in nastavitve ostanejo nespremenjeni.

## v3.3.2.10 — September 2026 · Nizozemščina in Italijanščina

- **Novo:** Dva dodatna jezika – **Nizozemščina** in **Italijanščina**. Orodje zdaj govori šest jezikov. Ime programa se spremeni: 3Kopieer in 3Copia.
- Kot običajno so prevedeni vmesnik, pogovorna okna, sporočila, razporejevalnik in dnevniki; oba jezika imata svojo stran pomoči.
- Jezikovna vrstica na vseh straneh pomoči zdaj prikazuje šest jezikov.
- Sam program ostaja nespremenjen – obstoječi profili, filtri in nastavitve ostanejo nespremenjeni.

## v3.3.2.9 — Avgust 2026 · Mednarodna različica

- **Novo:** Orodje zdaj govori štiri jezike – Nemščino, Angleščino, Francosko in Španščino. Jezik se izbere med namestitvijo in ga je kadar koli mogoče spremeniti pod ⚙; izbor prikaže ustrezno zastavico za vsak jezik. Ime programa se spremeni: 3Kopier, 3Copy, 3Copier, 3Copiar.
- Prevedeni so vmesnik, vsa pogovorna okna, sporočila med kopiranjem, razporejevalnik in dnevniki. Vsak jezik ima svojo stran pomoči; strani so med seboj povezane.
- Imena datotek in nastavitve ostanejo enaka v vseh jezikih (`3Kopier.ini`, profili kot `.3ko`, mapa `Logs`) – sprememba jezika ne vpliva na obstoječe profile, filtre in nastavitve.
- **Izboljšano:** Nastavitve (⚙) so zdaj prikazane v dveh stolpcih – levo jezik in skaliranje, desno hramba in obseg dnevnika. Okno je znatno nižje in se v celoti prilega zaslonu tudi pri visokem skaliranju.
- **Izboljšano:** Gumbi v profilni vrstici se prilagodijo dolžini svojega napisa, kar zagotavlja dovolj roba za besedilo v vsakem jeziku.

## v3.3.2.8 — Avgust 2026

- **Novo:** Toleranca časovnega žiga proti odstopanju na NAS in omrežnih pogonih – v načinu "samo če je novejše" se nespremenjene datoteke zaradi odstopanj v sekundah ne prepoznajo več zmotno kot novejše in se ob vsakem zagonu znova kopirajo (toleranca 2 sekund, kot Robocopy /FFT).
- **Novo:** 🛡 ikona na profil (poleg 🚫) – nastavi to toleranco (Samodejno / Vedno / Izključeno); "Samodejno" deluje samo na `\\` omrežnih poteh in je privzeto, "Vedno" pomaga pri preslikanih omrežnih pogonih (`X:`, `Y:` …).
- **Izboljšano:** Poti v pregledu opravil niso več odrezane na robu, temveč prikazane lepo skrajšano (začetek…konec); polna pot je prikazana v namigu.
- **Popravljeno:** Okna akcije ob zagonu iz odprtega okna razporejevalnika ni bilo mogoče pomanjšati; gumb za zapiranje (X) zdaj deluje kot ⏹ Stop in prekine samo ta en zagon na čist način.

## v3.3.2 — Julij 2026

- **Novo:** Prikaz hitrosti – vrstica stanja med kopiranjem prikazuje trenutno hitrost prenosa (npr. `157.4 MB/s`), tudi v oknu napredka razporejevalnika.
- **Novo:** Filtri opravil (🔰) po opravilu – dodatne izključitve samo za to opravilo ali pravilo SAMO ("kopiraj samo določene vrste datotek"), npr. Opravilo 1 samo `*.pdf`. Ikona 🔰 postane zelena takoj, ko je pravilo nastavljeno; izključitve na ravni profila še vedno veljajo dodatno.
- **Novo:** Obseg dnevnika po izbiri (⚙) – Strnjeno (privzeto) z eno vrstico povzetka na opravilo, Podrobno z eno vrstico na mapo; napake so vedno v celoti navedene v dnevniku.
- **Novo:** Čakalna vrsta za razporejevalnik – kolizijski zagoni se ne izgubijo več, ampak se izvedejo zaporedno; okna rezultatov ne blokirajo naslednjega zagona, ⏹ Stop prekine samo trenutni zagon. Okno akcije se prikaže tudi v Tray načinu in ga je mogoče pomanjšati; prekinitve so v dnevniku zabeležene kot "REZULTAT (PREKINJENO)".

## v3.3.1 — Julij 2026 · Prehod na Python

- Popoln prehod z AutoIt na Python – upravljanje in potek dela nespremenjena, obstoječe `3Kopier.ini` in `.3ko` profilne datoteke delujejo brez prilagoditve.
- Kopiranje poteka v ozadju – vmesnik ostane odziven tudi pri zelo veliko datotekah ali počasnih omrežnih pogonih; kopiranje po blokih, "Stop" deluje takoj.
- **Novo:** Samodejni razporejevalnik – izvajanje profilov po razporedu v ozadju, vključno s tihim načinom in Tray načinom s samodejnim zagonom.
- **Novo:** Seznam izključitev – izključitev datotek in celih map (predpomniki brskalnika, začasne datoteke, veliki slikovni formati) iz kopiranja; s privzetimi vrednostmi, prilagodljivo po profilu.
- **Novo:** Način mirovanja po kopiranju kot alternativa zaustavitvi (obe možnosti se medsebojno izključujeta).
- Nove nastavitve (⚙): Skaliranje 90–200 %, hramba dnevnikov (1 dan do neomejeno) s takojšnjim čiščenjem; dnevniki zdaj kot ločena datoteka na zagon v mapi `Logs`.
- Okno rezultatov prenovljeno (ločen stolpec na opravilo); spustni seznam profilov se naloži takoj brez gumba "Naloži"; zelo dolge poti so prikazane skrajšano (začetek…konec), polna pot v namigu.
- Omrežne/NAS poti (UNC) izboljšane, izračun količine podatkov brez zamrznitve; povzetek rezultatov je zdaj na vrhu; manjše popravke postavitve; `Lizenz.txt` priložen.

## v3.2.1 — AutoIt različica

- Samodejno ravnanje z dolgimi potmi (MAX_PATH): ciljne poti, daljše od 260 znakov, se samodejno skrajšajo – najprej ime datoteke, nato po potrebi tudi zadnja podmapa. Skrajšana imena dobijo oznako `-3k`.
- Količina podatkov pravilno prikazana v prikazu in vrstici napredka tudi pri dolgih poteh.
- Velikost dnevnika samodejno omejena na 512 KB – najstarejši vnosi se odstranijo, trenutni zagoni ostanejo ohranjeni.

## v3.2.0 — AutoIt različica

- Možnosti prepisovanja/premikanja po opravilu se zdaj shranjujejo tako v INI kot v `.3ko` profile.
- Ciljne mape se ustvarijo pred preverjanjem; omrežne poti se med izračunom količine podatkov preskočijo brez zamrznitve.
- Vizualne popravke: razmiki glav, širine oznak in položaji potrditvenih polj prenovljeni.

---

© 2026 Sattler IT-Service, Greifenstein · Avtor: Hans Udo Sattler