# S-IT-3Kopier

**Portabler Dreifach-Kopierer mit Profilen, Protokoll und Zeitsteuerung für Windows**

Bis zu drei unabhängige Kopier- oder Verschiebe-Aufträge in einem einzigen Durchlauf –
ideal zum Verteilen von Dateien auf NAS-Laufwerke, USB-Sticks oder Cloud-Verzeichnisse.
Beliebig viele Profile lassen sich zusätzlich automatisch nach Zeitplan im Hintergrund
ausführen – effektiv unbegrenzt viele automatisierte Kopieraufgaben.

🇬🇧 **[This page in English](README.md)**

---

![S-IT-3Kopier Screenshot](screenshot-3kopier.png)

---

## Achtzehn Sprachen

Oberfläche, alle Dialoge, die Zeitsteuerung, die Protokolle und die Hilfeseiten gibt es auf
**Deutsch, Englisch, Französisch, Spanisch, Niederländisch, Italienisch, Kroatisch,
Slowenisch, Serbisch, Bosnisch, Montenegrinisch, Bulgarisch, Mazedonisch, Albanisch,
Rumänisch, Türkisch, Polnisch und Dänisch**. Die Sprache wird bei der Installation gewählt
und lässt sich jederzeit unter ⚙ umstellen. Der Programmname wechselt mit: 3Kopier, 3Copy,
3Copier, 3Copiar, 3Kopieer, 3Copia, 3Kopiraj, 3Copiază, 3Kopyala, 3Kopiuj.

Dateinamen und Einstellungen bleiben in allen Sprachen gleich (`3Kopier.ini`, Profile als
`.3ko`, Ordner `Logs`) – ein Sprachwechsel lässt Profile, Filter und Einstellungen unberührt.

## Aufgeräumtes Programmverzeichnis

Sprachdateien, Hilfeseiten, Einstellungen und Profile liegen jeweils in einem eigenen
Ordner – `Lang`, `Help`, `Config` und `Profile`. Oben bleiben nur das Programm selbst und
`_internal`. Eine vorhandene Installation ordnet sich beim ersten Start von selbst; es muss
nichts von Hand verschoben werden.

## Features

- 📋 **Drei Aufträge** – Quelle, Ziel und Optionen je Auftrag unabhängig konfigurierbar
- ⚙️ **Optionen pro Auftrag** – Überschreiben (immer oder nur wenn neuer) und Verschieben
- 💾 **Profile** – Konfigurationen als `.3ko`-Dateien speichern, Auswahl im Dropdown lädt sofort
- 📊 **Blockweise Kopie & echter Fortschritt** – Fortschrittsbalken bewegt sich auch innerhalb einer einzelnen großen Datei, „Stop" wirkt sofort
- 🕐 **Automatische Zeitsteuerung** – Profile nach Zeitplan (täglich, an bestimmten Wochentagen oder im Intervall) im Hintergrund ausführen
- 🔇 **Silent-Modus** – automatische Läufe komplett ohne Fenster, Meldung nur bei echten Fehlern
- 🗔 **Eigenständiges Aktionsfenster** – Hauptfenster bleibt während automatischer Läufe unberührt
- 📌 **Tray & Autostart** – läuft bei aktivem Zeitplan im Hintergrund weiter, startet bei Bedarf automatisch mit Windows
- 🖥 **Skalierbare Oberfläche** – feste Stufen von 90–200 %, einstellbare Protokoll-Aufbewahrung
- 💻 **Herunterfahren** – optional nach fehlerfreiem Abschluss
- 🔄 **Einstellungen merken** – alle Pfade und Optionen werden beim Beenden gespeichert

## Download

➡️ **[Aktuelle Version herunterladen](https://github.com/SattlerIT/sit-3kopier/releases)**

ZIP entpacken und das Setup starten. Im Setup wählen Sie, ob 3Kopier auf der Festplatte installiert wird (mit Eintrag in der Windows-Programmliste und Deinstaller) oder portabel eingerichtet wird, etwa auf einem USB-Stick.

🔐 **SHA-256** der Datei `sit-3kopier_latest.zip` (Version 3.5.1):
`aa7808a2be864c8f77e781b1665644d3d4d721234c039fc06135da2311eac437`
Prüfen: PowerShell im Download-Ordner öffnen und `Get-FileHash .\sit-3kopier_latest.zip` eingeben – der angezeigte Wert muss übereinstimmen.

## Systemanforderungen

- Windows 10 / Windows 11 (64-Bit)
- Setup: Administratorrechte · Programm: keine Administratorrechte erforderlich
- Installation über das Setup – wahlweise auf der Festplatte oder portabel

## Weitere Informationen

📄 **[Zur Projektseite](https://sattlerit.github.io/sit-3kopier/)**

## Sicherheitshinweis

Windows SmartScreen oder Virenscanner können die EXE beim ersten Start als unbekannt einstufen.
Bitte als vertrauenswürdig bzw. Ausnahme hinzufügen.
Alle Dateien stammen ausschließlich von **Sattler IT-Service** über diese GitHub-Seite.

## Spende / Donate

Die S-IT-Tools werden kostenlos entwickelt und gepflegt.
Eine kleine Spende hilft dabei, die Entwicklung fortzuführen – herzlichen Dank! 🙏

[![Spende via PayPal](https://img.shields.io/badge/Spende-PayPal-blue?logo=paypal)](https://www.paypal.com/donate/?business=tool-entwicklung%40sattler-it.de&currency_code=EUR)

---

© 2026 Hans Udo Sattler · Sattler IT-Service, Greifenstein
