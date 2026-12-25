# Wijzigingslogboek — S-IT-3Kopier

Alle opmerkelijke wijzigingen aan S-IT-3Kopier, nieuwste eerst.

## v3.5.1 — December 2026 · Veilig verplaatsen

Aanbevolen update voor iedereen die „Verplaatsen” gebruikt.

- **Opgelost:** Bij verplaatsen wordt een bronbestand alleen nog verwijderd als het volledig in het doel staat. Staat daar al een bestand met dezelfde naam maar andere inhoud dat niet wordt overschreven, dan blijft het bronbestand behouden en vermeldt het logboek de reden.
- **Opgelost:** Wordt een taak afgebroken, bijvoorbeeld omdat er te weinig ruimte in het doel is, dan blijft er geen onvolledig bestand in het doel achter. Een bestaand doelbestand blijft daarbij ongewijzigd.
- **Opgelost:** Opdrachten waarbij bron en doel dezelfde map zijn of het doel binnen de bron ligt, worden niet uitgevoerd en als fout gemeld.
- **Opgelost:** Ingekorte lange bestandsnamen zijn nu uniek. Bestanden die al met een eerdere versie zijn ingekort, worden daarbij eenmalig onder de nieuwe naam opgeslagen.
- **Opgelost:** Een nieuw dagelijks of wekelijks schema start niet meer direct als de ingestelde tijd vandaag al voorbij is, maar op het getoonde volgende tijdstip.
- Bestaande profielen, filters en instellingen blijven ongewijzigd.

## v3.5 — December 2026 · Donkere weergave en snellere NAS-taken

- **Nieuw:** Donkere weergave – een vinkje onder ⚙ zet alle vensters, ook de planner, op een donkere achtergrond met lichte tekst. Prettiger voor de ogen bij lang beeldschermwerk; indeling en knoppen blijven gelijk.
- **Verbeterd:** Taken naar een NAS of netwerkstation zijn duidelijk sneller wanneer de meeste bestanden al op het doel staan – ongewijzigde bestanden worden nu veel sneller herkend. Het kopiëren zelf is ongewijzigd.
- **Opgelost:** Een profiel kon niet worden verwijderd, en ‘Nieuw’ met een al gebruikte naam overschreef het bestaande profiel. Verwijderen werkt nu, en bij een al gebruikte naam verschijnt een melding.
- **Opgelost:** Tekstcorrecties in meerdere talen.
- Bestaande profielen, filters en instellingen blijven ongewijzigd.

## v3.3.2.15 — September 2026 · Achttien talen en opgeruimde programmamap

- **Nieuw:** Twaalf extra talen – **Kroatisch, Sloveens, Servisch, Bosnisch, Montenegrijns, Bulgaars, Macedonisch, Albanees, Roemeens, Turks, Pools en Deens**. De tool spreekt nu achttien talen. De programmanaam verandert mee: 3Kopiraj, 3Copiază, 3Kopyala, 3Kopiuj.
- Zoals gebruikelijk zijn de interface, dialogen, berichten, planner en logboeken vertaald; elke taal heeft een eigen help-pagina.
- **Nieuw:** De programmamap is nu opgeruimd. Taalbestanden, help-pagina's, instellingen en profielen bevinden zich nu in eigen mappen (`Lang`, `Help`, `Config`, `Profile`); alleen het programma en `_internal` blijven in de hoofdmap. Bestaande installaties herorganiseren zich bij de eerste start – profielen, planningen en instellingen blijven behouden en hoeven niet te worden aangepast.
- **Nieuw:** De setup spreekt ook achttien talen. De taalbestanden staan nu naast het setup-bestand in plaats van erin, zodat extra talen kunnen worden toegevoegd zonder een nieuwe programmaversie.
- **Verbeterd:** De taalkeuze onder ⚙ past zich aan het aantal gevonden talen aan – twee, drie of vier kolommen. De vlaggen staan links uitgelijnd, wat zelfs met achttien items een rustig beeld geeft.
- **Verbeterd:** De help-pagina's verwijzen niet meer naar elkaar. In plaats daarvan volgt de help de taal die onder ⚙ is ingesteld – zodat geen enkele verwijzing naar een leegte leidt als een pakket niet alle talen bevat.
- De functionaliteit is ongewijzigd – bestaande profielen, filters en instellingen blijven onaangetast.

## v3.3.2.10 — September 2026 · Nederlands en Italiaans

- **Nieuw:** Twee extra talen – **Nederlands** en **Italiaans**. De tool spreekt nu zes talen. De programmanaam verandert mee: 3Kopieer en 3Copia.
- Zoals gebruikelijk zijn de interface, dialogen, berichten, planner en logboeken vertaald; beide talen hebben een eigen help-pagina.
- De taal-balk op alle help-pagina's toont nu zes talen.
- Het programma zelf is ongewijzigd – bestaande profielen, filters en instellingen blijven onaangetast.

## v3.3.2.9 — Augustus 2026 · Internationale versie

- **Nieuw:** De tool spreekt nu vier talen – Duits, Engels, Frans en Spaans. De taal wordt gekozen tijdens de installatie en kan op elk moment worden gewijzigd onder ⚙; de selectie toont de bijbehorende vlag voor elke taal. De programmanaam verandert mee: 3Kopier, 3Copy, 3Copier, 3Copiar.
- De interface, alle dialogen, de kopieerberichten, de planner en de logboeken zijn vertaald. Elke taal heeft een eigen help-pagina; de pagina's zijn onderling verbonden.
- Bestandsnamen en instellingen blijven in alle talen gelijk (`3Kopier.ini`, profielen als `.3ko`, map `Logs`) – een taalwissel heeft geen invloed op bestaande profielen, filters of instellingen.
- **Verbeterd:** De instellingen (⚙) worden nu in twee kolommen weergegeven – links taal en schaal, rechts logboekbewaring en -detail. Het venster is aanzienlijk lager en past zelfs bij hoge schaling volledig op het scherm.
- **Verbeterd:** De knoppen van de profielbalk passen zich aan de lengte van hun label aan, zodat de tekst in elke taal voldoende marge heeft.

## v3.3.2.8 — Augustus 2026

- **Nieuw:** Tijdstempel-tolerantie tegen drift op NAS- en netwerkstations – in de modus "alleen als nieuwer" worden onveranderde bestanden niet langer ten onrechte als nieuwer herkend door seconde-afwijkingen en bij elke run opnieuw gekopieerd (tolerantie van 2 seconden, zoals Robocopy /FFT).
- **Nieuw:** 🛡-icoon per profiel (naast 🚫) – stelt deze tolerantie in (Automatisch / Altijd / Uit); "Automatisch" werkt alleen bij `\\`-netwerkpaden en is de standaard, "Altijd" helpt bij als stationsletter gekoppelde netwerkstations (`X:`, `Y:` …).
- **Verbeterd:** Paden in het taakoverzicht worden niet meer aan de rand afgesneden, maar netjes ingekort weergegeven (begin…einde); het volledige pad staat in de tooltip.
- **Opgelost:** Het actievenster kon bij het opstarten vanuit het geopende planner-venster niet worden geminimaliseerd; de sluitknop (X) werkt nu als ⏹ Stop en breekt alleen die ene run netjes af.

## v3.3.2 — Juli 2026

- **Nieuw:** Snelheidsweergave – de statusbalk toont tijdens het kopiëren de actuele overdrachtssnelheid (bijv. `157.4 MB/s`), ook in het voortgangsvenster van de planner.
- **Nieuw:** Taakfilters (🔰) per taak – extra uitsluitingen alleen voor die taak of een ALLEEN-regel ("alleen bepaalde bestandstypen kopiëren"), bijv. Taak 1 alleen `*.pdf`. Het 🔰-icoon wordt groen zodra een regel is ingesteld; profielbrede uitsluitingen blijven daarnaast van toepassing.
- **Nieuw:** Logboekdetail selecteerbaar (⚙) – Compact (standaard) met één samenvattingsregel per taak, Uitgebreid met één regel per map; fouten staan altijd volledig in het logboek.
- **Nieuw:** Wachtrij voor de planner – conflicterende runs gaan niet meer verloren, maar worden na elkaar uitgevoerd; resultaatvensters blokkeren de volgende run niet, ⏹ Stop breekt alleen de huidige run af. Het actievenster verschijnt ook in Tray-modus en kan worden geminimaliseerd; annuleringen worden in het logboek vastgelegd als "RESULTAAT (GEANNULEERD)".

## v3.3.1 — Juli 2026 · Overstap naar Python

- Volledige overstap van AutoIt naar Python – bediening en workflow ongewijzigd, bestaande `3Kopier.ini`- en `.3ko`-profielbestanden werken zonder aanpassingen.
- Kopieerbewerkingen draaien op de achtergrond – de interface blijft reageerbaar, zelfs met veel bestanden of trage netwerkstations; bloksgewijs kopiëren, "Stop" werkt onmiddellijk.
- **Nieuw:** Automatische planner – profielen volgens schema op de achtergrond uitvoeren, inclusief stille modus en Tray-modus met automatisch starten.
- **Nieuw:** Uitsluitingslijst – bestanden en hele mappen (browsercaches, tijdelijke bestanden, grote afbeeldingsformaten) uitsluiten van kopiëren; met standaardinstellingen uit de doos, aanpasbaar per profiel.
- **Nieuw:** Slaapstand na het kopiëren als alternatief voor uitschakelen (beide opties sluiten elkaar uit).
- Nieuwe instellingen (⚙): Schaal 90–200 %, logboekbewaring (1 dag tot onbeperkt) met onmiddellijke opschoning; logboeken nu als apart bestand per run in de map `Logs`.
- Resultaatvenster herzien (aparte kolom per taak); profiel-dropdown laadt onmiddellijk zonder knop "Laden"; zeer lange paden worden ingekort weergegeven (begin…einde), volledig pad in tooltip.
- Netwerk-/NAS-paden (UNC) verbeterd, berekening van gegevensomvang zonder vastlopen; resultaat-samenvatting staat nu bovenaan; kleine lay-outcorrecties; `Lizenz.txt` bijgevoegd.

## v3.2.1 — AutoIt-versie

- Automatische verwerking van lange paden (MAX_PATH): doelpaden langer dan 260 tekens worden automatisch ingekort – eerst de bestandsnaam, indien nodig ook de laatste submap. Ingekorte namen krijgen de aanduiding `-3k`.
- Gegevensomvang correct weergegeven in beeld en voortgangsbalk, zelfs bij lange paden.
- Logboekgrootte automatisch beperkt tot 512 KB – oudste items worden verwijderd, huidige runs blijven behouden.

## v3.2.0 — AutoIt-versie

- Overschrijven/Verplaatsen-opties per taak worden nu zowel in de INI als in `.3ko`-profielen opgeslagen.
- Doelmappen worden aangemaakt vóór de verificatie; netwerkpaden worden overgeslagen tijdens de berekening van de gegevensomvang zonder vastlopen.
- Visuele correcties: kopafstanden, labelbreedtes en checkbox-posities herzien.

---

© 2026 Sattler IT-Service, Greifenstein · Auteur: Hans Udo Sattler