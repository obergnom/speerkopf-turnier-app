# Spearhead Turnier

Turnier-Software für **Age of Sigmar – Spearhead**: Paarungen, Ergebnisse, Tabelle, Rundentimer und eine Anzeigetafel für den Beamer.
Alles steckt in zwei HTML-Dateien, ohne Installation, ohne Server, ohne Anmeldung.

**Direkt im Browser starten:** über die GitHub-Pages-Seite dieses Repositorys (Link rechts unter „About“).
**Offline nutzen:** `spearhead-turnier.html` und `spearhead-display.html` herunterladen, in denselben Ordner legen und `spearhead-turnier.html` im Browser öffnen.

## Funktionen

- **Schweizer System** mit Vermeidung von Rückspielen; ungerade Spielerzahl → Freilos oder Spiel gegen einen Springer aus der Orga
- **Wertung:** Match-Punkte (Sieg 3 · Unentschieden 1 · Freilos 3) → Siegpunkte → Buchholz Cut 1 (schwächster Gegner gestrichen)
- **Tische & Boards:** mehrere Board-Sets (Fire & Jade, Sand & Bone, City of Ash) mit ausgeglichener Verteilung, oder ein Board für alle
- **Teams & Jugend (optional):** Team/Verein und U16/U18 pro Spieler; Runde 1 lost Spieler desselben Teams möglichst nicht gegeneinander (abschaltbar, ab Runde 2 ohne Einfluss); 🍭 markiert den besten Jugendspieler, am Ende gibt es eine eigene U16/U18-Wertung
- **Rundenzahl** vorab festlegen, Ergebnisse jederzeit korrigieren, Spieler entfernen/wieder aufnehmen, manuelle Paarungen
- **Rundentimer** mit Erinnerung (z. B. 15 min vor Schluss) und Endsignal, mehrere Signaltöne zur Auswahl
- **Anzeigetafel** für Beamer/zweiten Bildschirm: Paarungen, Tabelle, große Uhr – aktualisiert sich live
- **Best Painted:** Plätze 1–3 eintragen, erscheinen nach Turnierende in Tabelle und Anzeigetafel
- **Designs:** mehrere Farbschemata inkl. heller Varianten für schwache Beamer; Rundenanzeige mit Speeren bzw. Kriegshämmern (Advent-Designs: Adventskranz)
- **Speichern & Laden:** Konfiguration und Zwischenstand als Datei; der laufende Stand wird zusätzlich automatisch im Browser gesichert
- **Export** der Ergebnisse als Text
- **Testfunktion:** Zufallsergebnisse auf Knopfdruck zum Ausprobieren

## Ausprobieren

In [`beispiele/`](beispiele/) liegt eine Beispielkonfiguration mit 16 erfundenen Spielern (mit Teams und U16/U18). Datei herunterladen, in der App über „📂 Laden“ öffnen, Turnier starten – und mit „🧪 Test: Zufallsergebnisse“ ein paar Runden durchspielen.

## Datenschutz

Alle Turnierdaten (Spielernamen, Ergebnisse) bleiben im Browser des Rechners, auf dem die App läuft, bzw. in den Dateien, die du selbst speicherst. Es wird nichts an einen Server geschickt – auch nicht bei der Online-Version.

## Hinweis

Inoffizielles Fan-Projekt, nicht mit Games Workshop verbunden. *Warhammer Age of Sigmar* und *Spearhead* sind Marken von Games Workshop Ltd.

## Lizenz

[MIT](LICENSE)
