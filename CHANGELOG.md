# Änderungen

## 3.1.0 (2026-12-01)
Ebenen nur noch leicht angedeutet: Helligkeitsstufen enger, Schatten schmäler und schwächer.

## 3.0.3 (2026-11-30)
Stand wie 3.0.1, ohne Probe-Zeile. Kein neuer Inhalt.

## 3.0.1 (2026-11-30)
- Datei mit Auffüllzeilen am Ende, damit sie größer ist als der letzte installierte Stand (der Marketplace überschreibt sonst nicht). Inhalt wie 2.9.6.

## 3.0.0 (2026-11-30)
- Wie 2.9.6: card-mod-root (Reiter-Leiste unten, Beschriftung), kein card-mod-root-yaml mehr. Nur zur Auslieferung neu veröffentlicht.

## 2.9.6 (2026-11-30)
- Wieder `card-mod-root` (Hauptblock). `card-mod-root-yaml` bleibt als leere Zeichenkette stehen, weil Home Assistant gestrichene Schlüssel nicht entfernt.

## 2.9.5 (2026-11-30)
- card-mod-root-yaml nur mit dem Hauptblock (`.`), ohne Selektor-Kette. Home Assistant entfernt gestrichene Theme-Schlüssel nicht beim Neuladen, darum wird der Schlüssel überschrieben statt gelöscht.

## 2.9.4 (2026-11-30)
- card-mod-root-yaml wieder entfernt (card-mod wendete damit gar nichts an). Reiter-Leiste unten und Beschriftung wie 2.8.0.

## 2.9.3 (2026-11-30)
- Kopfzeile (Uhr und Chips) bleibt beim Scrollen oben stehen, Schatten nach unten. Auswahl der Ansicht jetzt mit dem richtigen Selektor (`hui-view $ hui-sections-view $`).

## 2.9.2 (2026-11-30)
- Stand wie 2.9.1 (nur neu ausgeliefert).

## 2.9.1 (2026-11-30)
- 2.9.0 zurückgenommen: der Schlüssel card-mod-root-yaml wurde von card-mod nicht verstanden, die Leiste unten fiel aus. Stand wie 2.8.0.

## 2.8.0 (2026-11-30)
- Reiter-Leiste: ab 760 px Breite Symbol links und Wort rechts (17 px), darunter wie bisher Symbol über Wort. Wort nicht mehr in Großschreibung gezwungen.

## 2.7.0 (2026-11-30)
- Reiter-Leiste unten wie in der Designvorlage: Symbol über dem Wort, Gruppenfarbe je Reiter, gewählt eingedrückt und getönt.

## 2.6.0 (2026-11-30)
- Reiter-Leiste unten statt oben (CSS im Browser geprüft).

## 2.5.0 (2026-11-30)
- Schalter und Checkbox wie in der Designvorlage: Bahn tief (eingedrückt), Knopf erhöht, an = getönt (ha-switch- und ha-checkbox-Variablen).

## 2.4.0 (2026-11-30)
- Reiter in der Kopfzeile: Beschriftung unter dem Symbol, klein (11 px). Der Text kommt von der Karte keep-texts-in-tabs (im Dashboard `keep_texts_in_tabs` einschalten).

## 2.3.0 (2026-11-29)
- Fehler behoben: Der Schlüssel `card-mod-theme` muss exakt den Namen des Themes tragen („HW18 Ebenen“). Vorher stand dort ein anderer Name, deshalb griffen keine card-mod-Regeln (Kacheln, Menü, Kopfzeile).
- Kacheln: aus = erhaben mit Hauch der Gruppenfarbe, an = eingedrückt, kräftig getönt, Symbol-Kreis stärker.

## 2.2.0 (2026-11-29)
- Menü (Seitenleiste) und Kopfzeile mit Reitern im Ebenen-Stil: eigene Ebene mit Schatten, gewählter Menüpunkt und gewählter Reiter eingedrückt und getönt (über card-mod: card-mod-sidebar, card-mod-root, card-mod-top-app-bar-fixed). Kopfzeile und Menü liegen jetzt auf Ebene 2.

## 2.1.0 (2026-11-29)
- Ebenen-Stil jetzt durchgängig: Dropdown-Listen, Menüs, Dialoge, Textfelder, Schalter, Reiter und obere Leiste über Variablen aller Bauteil-Generationen (Web Awesome, Material 3, Material 1) auf das Design gelegt. Nicht alle Bauteile lassen sich über Variablen formen; Reste meldet bitte Tablets.

## 2.0.0 (2026-11-29)
- Neues Theme **HW18 Ebenen** (`themes/hw18-ebenen.yaml`) nach GUI-Konzept Version 2: vier Ebenen, Licht links oben, eingedrückt = gedrückt/an, kräftigere Kontraste, wärmeres und helleres Dunkel, Textur nur auf der Seite, eigene `--hw18-*`-Variablen. „HW18 Papier“ bleibt unverändert.

## 1.1.0 (2026-11-22)
- Ausgeschaltete Schalter, Lichter, Skripte, Sensoren und Heizungen sind jetzt einheitlich neutral grau (hell #B3AA9C, dunkel #565D65) statt in einer blassen Version der Ein-Farbe. So sieht man auf einen Blick, ob etwas an oder aus ist.

## 1.0.0 (2026-11-20)
- Erste Fassung: Modus hell (Papier mit Textur, warmgraue Rahmen, warme Schatten) und dunkel (Schiefer).
- Farbgruppen für Symbole: Licht, Wärme/Küche, Schlösser, Schlafen/Szenen, Wasser/Fenster, Studio, Alarm/Haus.
