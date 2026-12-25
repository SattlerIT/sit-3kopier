# Dziennik zmian — S-IT-3Kopier

Wszystkie istotne zmiany w S-IT-3Kopier, od najnowszych.

## v3.5.1 — grudzień 2026 · Bezpieczne przenoszenie

Zalecana aktualizacja dla wszystkich, którzy używają funkcji „Przenieś”.

- **Naprawiono:** Podczas przenoszenia plik źródłowy jest usuwany dopiero wtedy, gdy w całości znajduje się w miejscu docelowym. Jeśli w miejscu docelowym istnieje już plik o tej samej nazwie i innej zawartości, który nie jest nadpisywany, plik źródłowy zostaje zachowany, a dziennik podaje przyczynę.
- **Naprawiono:** Jeśli przebieg zostanie przerwany, np. z powodu braku miejsca w miejscu docelowym, nie pozostaje tam żaden niekompletny plik. Istniejący plik docelowy pozostaje bez zmian.
- **Naprawiono:** Zadania, w których źródło i cel to ten sam folder lub cel znajduje się wewnątrz źródła, nie są wykonywane i są zgłaszane jako błąd.
- **Naprawiono:** Skrócone długie nazwy plików są teraz jednoznaczne. Pliki skrócone już przez wcześniejszą wersję zostaną jednorazowo zapisane pod nową nazwą.
- **Naprawiono:** Nowy dzienny lub tygodniowy harmonogram nie uruchamia się już od razu, jeśli ustawiona godzina dziś już minęła, lecz w wyświetlonym następnym terminie.
- Istniejące profile, filtry i ustawienia pozostają bez zmian.

## v3.5 — grudzień 2026 · Tryb ciemny i szybsze kopiowanie na NAS

- **Nowość:** Tryb ciemny – pole w ⚙ przełącza wszystkie okna, także harmonogram, na ciemne tło i jasny tekst. Mniej męczy oczy przy długiej pracy przy ekranie; układ i przyciski pozostają bez zmian.
- **Ulepszono:** Kopiowanie na NAS i dyski sieciowe jest wyraźnie szybsze, gdy większość plików jest już w miejscu docelowym – niezmienione pliki są teraz rozpoznawane znacznie szybciej. Samo kopiowanie się nie zmieniło.
- **Naprawiono:** Nie dało się usunąć profilu, a „Nowy” z już używaną nazwą nadpisywał istniejący profil. Usuwanie działa, a przy zajętej nazwie pojawia się komunikat.
- **Naprawiono:** Poprawki tekstów w kilku językach.
- Istniejące profile, filtry i ustawienia pozostają bez zmian.

## v3.3.2.15 — wrzesień 2026 · Osiemnaście języków i uporządkowany katalog programu

- **Nowość:** Dwanaście dodatkowych języków – **chorwacki, słoweński, serbski, bośniacki, czarnogórski, bułgarski, macedoński, albański, rumuński, turecki, polski i duński**. Program obsługuje teraz osiemnaście języków. Odpowiednio zmienia się także nazwa programu: 3Kopiraj, 3Copiază, 3Kopyala, 3Kopiuj.
- Jak zwykle przetłumaczone są interfejs, okna dialogowe, komunikaty, harmonogram i dzienniki; każdy język ma własną stronę pomocy.
- **Nowość:** Katalog programu jest teraz uporządkowany. Pliki językowe, strony pomocy, ustawienia i profile znajdują się teraz w osobnych folderach (`Lang`, `Help`, `Config`, `Profile`); w katalogu głównym pozostają tylko program i `_internal`. Istniejące instalacje uporządkują się automatycznie przy pierwszym uruchomieniu – profile, harmonogramy i ustawienia zostają zachowane i nie wymagają zmian.
- **Nowość:** Instalator również obsługuje teraz osiemnaście języków. Jego pliki językowe znajdują się teraz obok pliku instalacyjnego zamiast wewnątrz niego, dzięki czemu można dodawać kolejne języki bez tworzenia nowej wersji programu.
- **Ulepszono:** Wybór języka pod ⚙ dostosowuje się do liczby znalezionych języków – dwie, trzy lub cztery kolumny. Flagi są wyrównane do lewej, co zapewnia spokojny i uporządkowany wygląd nawet przy osiemnastu pozycjach.
- **Ulepszono:** Strony pomocy nie odsyłają już do siebie nawzajem. Pomoc korzysta teraz z języka ustawionego pod ⚙ – dzięki temu żaden odsyłacz nie prowadzi do nieistniejącej strony, jeśli pakiet nie zawiera wszystkich języków.
- Zakres funkcji nie uległ zmianie – istniejące profile, filtry i ustawienia pozostają bez zmian.

## v3.3.2.10 — wrzesień 2026 · Niderlandzki i włoski

- **Nowość:** Dwa dodatkowe języki – **niderlandzki** i **włoski**. Program obsługuje teraz sześć języków. Odpowiednio zmienia się także nazwa programu: 3Kopieer i 3Copia.
- Jak zwykle przetłumaczone są interfejs, okna dialogowe, komunikaty, harmonogram i dzienniki; oba języki mają własną stronę pomocy.
- Pasek języków na wszystkich stronach pomocy pokazuje teraz sześć języków.
- Sam program nie został zmieniony – istniejące profile, filtry i ustawienia pozostają bez zmian.

## v3.3.2.9 — sierpień 2026 · Wersja międzynarodowa

- **Nowość:** Program obsługuje cztery języki – niemiecki, angielski, francuski i hiszpański. Język wybiera się podczas instalacji i można go w każdej chwili zmienić pod ⚙; przy każdym języku wyświetlana jest odpowiednia flaga. Odpowiednio zmienia się także nazwa programu: 3Kopier, 3Copy, 3Copier, 3Copiar.
- Przetłumaczone są interfejs, wszystkie okna dialogowe, komunikaty podczas kopiowania, harmonogram i dzienniki. Każdy język ma własną stronę pomocy; strony są ze sobą połączone.
- Nazwy plików i ustawienia pozostają takie same we wszystkich językach (`3Kopier.ini`, profile jako `.3ko`, folder `Logs`) – zmiana języka nie wpływa na istniejące profile, filtry i ustawienia.
- **Ulepszono:** Ustawienia (⚙) są teraz wyświetlane w dwóch kolumnach – po lewej język i skalowanie, po prawej przechowywanie i szczegółowość dzienników. Okno jest dzięki temu znacznie niższe i mieści się w całości na ekranie nawet przy dużym skalowaniu.
- **Ulepszono:** Przyciski paska profili dostosowują się do długości etykiet, dzięki czemu tekst w każdym języku ma wystarczający margines.

## v3.3.2.8 — sierpień 2026

- **Nowość:** Tolerancja znaczników czasu na NAS i dyskach sieciowych – w trybie „tylko jeśli nowszy” niezmienione pliki nie są już błędnie rozpoznawane jako nowsze z powodu jednosekundowych różnic znaczników czasu i nie są kopiowane ponownie przy każdym uruchomieniu (tolerancja 2 sekund, jak w Robocopy /FFT).
- **Nowość:** Symbol 🛡 dla każdego profilu (obok 🚫) – ustawia tę tolerancję (Automatycznie / Zawsze / Wyłączone); „Automatycznie” działa tylko dla ścieżek sieciowych `\` i jest ustawieniem domyślnym, „Zawsze” pomaga w przypadku dysków sieciowych podłączonych jako litery dysków (`X:`, `Y:` …).
- **Ulepszono:** Ścieżki w przeglądzie zadań nie są już ucinane przy krawędzi, lecz skracane w czytelny sposób (początek…koniec); pełna ścieżka jest wyświetlana w podpowiedzi.
- **Naprawiono:** Okna akcji nie można było zminimalizować przy uruchamianiu z otwartego okna harmonogramu; przycisk zamknięcia (X) działa teraz jak ⏹ Stop i prawidłowo przerywa tylko dane uruchomienie.

## v3.3.2 — lipiec 2026

- **Nowość:** Wyświetlanie prędkości – podczas kopiowania pasek stanu pokazuje aktualną prędkość transferu (np. `157.4 MB/s`), również w oknie postępu harmonogramu.
- **Nowość:** Filtry zadań (🔰) dla każdego zadania – dodatkowe wykluczenia tylko dla danego zadania lub reguła TYLKO („kopiuj tylko określone typy plików”), np. zadanie 1 tylko `*.pdf`. Symbol 🔰 zmienia kolor na zielony po ustawieniu reguły; wykluczenia na poziomie profilu nadal są stosowane dodatkowo.
- **Nowość:** Możliwość wyboru szczegółowości dziennika (⚙) – Kompaktowy (domyślnie) z jednym wierszem podsumowania na zadanie, Szczegółowy z jednym wierszem na katalog; błędy są zawsze zapisywane w dzienniku w pełnej postaci.
- **Nowość:** Kolejka harmonogramu – nakładające się uruchomienia nie są już tracone, lecz wykonywane kolejno; okna wyników nie blokują następnego uruchomienia, ⏹ Stop przerywa tylko bieżące. Okno akcji pojawia się także w trybie tray i można je zminimalizować; przerwania są zapisywane w dzienniku jako „WYNIK (PRZERWANO)”.

## v3.3.1 — lipiec 2026 · Przejście na Python

- Pełne przejście z AutoIt na Python – obsługa i przebieg działania pozostały bez zmian, istniejące pliki profili `3Kopier.ini` i `.3ko` nadal działają bez modyfikacji.
- Operacje kopiowania działają w tle – interfejs pozostaje responsywny nawet przy bardzo dużej liczbie plików lub wolnych dyskach sieciowych; kopiowanie blokowe, „Stop” działa natychmiast.
- **Nowość:** Automatyczny harmonogram – wykonywanie profili zgodnie z harmonogramem w tle, w tym tryb cichy i tryb tray z automatycznym uruchamianiem.
- **Nowość:** Lista wykluczeń – pliki i całe foldery (pamięci podręczne przeglądarek, pliki tymczasowe, duże formaty obrazów) można wykluczyć z kopiowania; dostępne są ustawienia domyślne, które można dostosować dla każdego profilu.
- **Nowość:** Tryb uśpienia po kopiowaniu jako alternatywa dla wyłączenia komputera (obie opcje wzajemnie się wykluczają).
- Nowe ustawienia (⚙): skalowanie 90–200 %, przechowywanie dzienników (od 1 dnia do bezterminowo) z natychmiastowym czyszczeniem; dzienniki są teraz osobnym plikiem dla każdego uruchomienia w folderze `Logs`.
- Okno wyników zostało zmienione (osobna kolumna dla każdego zadania); lista rozwijana profili ładuje się natychmiast bez przycisku „Wczytaj”; bardzo długie ścieżki są wyświetlane skrótowo (początek…koniec), pełna ścieżka znajduje się w podpowiedzi.
- Ulepszono ścieżki sieciowe/NAS (UNC), obliczanie ilości danych odbywa się bez zawieszania; podsumowanie wyniku znajduje się teraz u góry; drobne korekty układu; dołączono `Lizenz.txt`.

## v3.2.1 — wersja AutoIt

- Automatyczna obsługa długich ścieżek (MAX_PATH): ścieżki docelowe dłuższe niż 260 znaków są automatycznie skracane – najpierw nazwa pliku, a w razie potrzeby także ostatni podfolder. Skrócone nazwy otrzymują oznaczenie `-3k`.
- Ilość danych jest prawidłowo uwzględniana w wyświetlaniu i na pasku postępu także przy długich ścieżkach.
- Rozmiar dziennika jest automatycznie ograniczany do 512 KB – najstarsze wpisy są usuwane, a bieżące uruchomienia pozostają zachowane.

## v3.2.0 — wersja AutoIt

- Opcje Nadpisz/Przenieś dla każdego zadania są teraz zapisywane zarówno w INI, jak i w profilach `.3ko`.
- Katalogi docelowe są tworzone przed weryfikacją; ścieżki sieciowe są pomijane podczas obliczania ilości danych bez zawieszania programu.
- Korekty wizualne: poprawiono odstępy nagłówka, szerokości etykiet i położenie pól wyboru.

---

© 2026 Sattler IT-Service, Greifenstein · Autor: Hans Udo Sattler
