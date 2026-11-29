# HW18 Papier und HW18 Ebenen

Dieses Repository enthält zwei Themes: **HW18 Papier** (Version 1, flach) und **HW18 Ebenen** (GUI-Konzept Version 2, der neue Standard).

## HW18 Ebenen (neu, 29.11.2026)

Datei `themes/hw18-ebenen.yaml`. Hell = Papier mit Faser, dunkel = warmes Grau mit Korn.

- **Vier Ebenen:** Seite, Bereich, wichtiger Bereich, Element. Je wichtiger, desto heller und höher. Zwischen den Ebenen immer ein sichtbarer Helligkeitsunterschied.
- **Licht von links oben:** Highlight oben links, Schatten unten rechts. Gedrückt oder aktiv = eingedrückt (Schatten innen).
- **Farbe nur für Symbole und Zustände:** aus neutral, an kräftig in der Gruppenfarbe; Kacheln an sind getönt und eingedrückt (über `card-mod`, Theme-Schlüssel `card-mod-card`).
- **Textur nur auf der Seite** (`lovelace-background`), nicht auf Karten.
- **Eigene Variablen** für Dashboards und Apps: `--hw18-l0` … `--hw18-l3`, `--hw18-text`, `--hw18-text-2`, `--hw18-text-3`, `--hw18-edge`, `--hw18-hl`, `--hw18-sh`, `--hw18-raised`, `--hw18-raised-hi`, `--hw18-raised-s`, `--hw18-pressed`, `--hw18-well`, `--hw18-tint-off`, `--hw18-tint-on`, `--hw18-ok`, `--hw18-warn`, `--hw18-bad`, `--hw18-info`.
- **Voraussetzung:** `card-mod` (HACS) für die getönten, eingedrückten Kacheln. Ohne card-mod gilt der Rest des Themes trotzdem.
- **Regeln und Referenz:** `gemeinsam/GUI-KONZEPT.md` (Abschnitt 0) im Haus-Repo.

## HW18 Papier (Version 1)

Home-Assistant-Theme mit zwei Modi:

- **Hell:** E-Paper-Aufbau (2 px Rahmen, Radius 8), warmgraue Rahmen, helles Papier mit feinem Korn und Faserstruktur, Kacheln mit dezentem warmem Schatten.
- **Dunkel („Schiefer“):** dunkles Blaugrau, gedämpfte Schrift, blaugraue Rahmen, Schatten mit feiner heller Oberkante.
- **Symbole:** Farbgruppen, inaktiv pastellig, aktiv kräftig.

Abgeleitet vom [Graphite Theme](https://github.com/TilmanGriesel/graphite) von Tilman Griesel (MIT). Herkunft und Änderungen: [`NOTICE.md`](NOTICE.md).

## Farbnamen für Kacheln (`color:`)

| Gruppe | aktiv | fest/inaktiv |
|---|---|---|
| Licht | `amber` | `lime` |
| Wärme/Küche | `orange` | `brown` |
| Schlösser | `green` | `light-green` |
| Schlafen/Szenen | `purple` | `indigo` |
| Wasser/Fenster | `blue` | `light-blue` |
| Studio | `pink` | `blue-grey` |
| Alarm/Haus | `teal` | `cyan` |

## Installation

Marketplace (HACS) → benutzerdefiniertes Repository, Kategorie „Theme“. Voraussetzung in `configuration.yaml`: `frontend: themes: !include_dir_merge_named themes`.

## Auswahl

- **Für alle:** Einstellungen → Profil → Theme bzw. als Standard über `frontend.set_theme` (`name: HW18 Papier`, `mode: light` und `mode: dark`).
- Hell oder dunkel folgt der Einstellung des Geräts (oder bei Tablets mit browser_mod einer Automation).

## Hinweise

- Die Papiertextur liegt nur auf dem Seitenhintergrund (`lovelace-background`), nicht auf den Karten.
- Ein Theme unterscheidet nicht zwischen Buttons und Anzeigen. Alle Karten bekommen denselben leichten Schatten.
- Ungenutzte Farbnamen (`lime`, `brown`, `indigo`, `blue-grey`, `light-blue`, `light-green`, `cyan`) sind auf Pastelltöne umgelegt. Wer diese Namen anderswo für kräftige Farben nutzt, sieht dort Pastell.

## Lizenz

MIT, siehe [`LICENSE`](LICENSE). Enthält den Copyright-Hinweis von Graphite (© 2022 Tilman Griesel).

## Änderungen

Siehe [`CHANGELOG.md`](CHANGELOG.md).
