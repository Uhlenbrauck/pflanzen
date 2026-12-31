# 🌿 Unsere Pflanzen

Pflanzendatenbank mit Wunschliste und 3D-druckbaren QR-Etiketten.
Seite: **https://uhlenbrauck.github.io/pflanzen/**

## Benutzen

- **Neue Pflanze / neuer Wunsch:** Auf der Seite unten rechts „+ Pflanze“ bzw. „+ Wunsch“ antippen und das Formular ausfüllen. Nach 1–2 Minuten ist sie auf der Seite, samt Etiketten.
- **Ändern, gekauft, löschen:** Pflanze öffnen → „Ändern“.
- **Pflegeinfos:** Claude sagen „recherchier die neuen Pflanzen“, dann werden Licht, Wasser usw. mit Quellen ergänzt.

Formulare werden nur von dir und eingeladenen Mitwirkenden (Settings → Collaborators) verarbeitet.

## Etiketten drucken (Bambu Studio, AMS)

Pro Pflanze gibt es drei 3MF-Dateien: Klebeschild (1,6 mm), Stecker (2,4 mm) und Anhänger (2,0 mm).

- Jede Datei enthält ein Objekt aus zwei Teilen: **Grundkörper → Filament 1** (hell), **Code + Text → Filament 2** (dunkel).
- Der Code ist 0,6 mm tief bündig eingelegt, gedruckt mit 0,2 mm Schichthöhe.
- Falls die Farben nicht automatisch zugeordnet sind: in der Objektliste den Teil anklicken → Filament wählen.
- Matte Filamente lesen sich am besten; PETG oder ASA für feuchte Standorte.

## Technik

| Datei | Zweck |
|---|---|
| `pflanzen.json` | alle Daten |
| `ideen.json` | Ideensammlungen zur Wunschliste |
| `index.html` | Webseite |
| `tools/etiketten.py` | erzeugt die 3MF-Etiketten |
| `tools/build.py` | baut die Seite nach `_site/` |
| `tools/issue.py` | übernimmt Formulare in `pflanzen.json` |
| `.github/workflows/pflanzen.yml` | Automatik: Formular → Daten → Seite |

## Fotos und Bildnachweis

Eigene Fotos liegen unter `fotos/`. Fremde Bilder nur mit freier Lizenz (Creative Commons): `foto` zeigt dann direkt auf die Quelle, und `bildnachweis` (Urheber, Lizenz, Link) wird unter dem Bild angezeigt. Shop-Fotos nicht kopieren.

## Standorte und Tags

In „Pflanzen“, „Wünsche“ und „Gießen“ lässt sich oben nach **Standort** und **Tag** filtern (z. B. nur das Kallax-Terrarium oder nur Juwelorchideen). In der Detailansicht führt ein Tipp auf einen Tag oder den Standort direkt zur gefilterten Liste.

Tags stehen je Pflanze im Feld `tags` in `pflanzen.json` und werden im Formular mit Komma getrennt eingetragen („Orchideen, Juwelorchideen“). Beim Ändern ersetzt das Feld alle bisherigen Tags, „-“ entfernt sie. Eine Pflanze darf mehrere Tags haben; allgemeine und speziellere Gruppen ergänzen sich (Orchideen → Juwelorchideen, Karnivoren → Sonnentau).

## Merkliste

Der Tab „Merkliste“ sammelt Zubehör, Händler, Veranstaltungen, Internetseiten und Sonstiges. Neuer Eintrag über „+ Eintrag“, abhaken oder löschen über „Erledigt / ändern“. Die Daten liegen in `merkliste.json`.

## Ideensammlungen

Im Tab „Wünsche“ stehen über der Liste Ideensammlungen, z. B. „Schwarze Pflanzen“. Eine Sammlung ist eine Übersichtsseite mit Kandidaten, die noch keine Wünsche sind (Kurzbeschreibung, Eckdaten, Quellen). Oben zeigt sie alle Pflanzen und Wünsche mit dem passenden Tag. „Als Wunsch anlegen“ öffnet das Formular „Neue Pflanze“ vorausgefüllt. Die Daten liegen in `ideen.json`.

## Einkaufsliste

Im Tab „Wünsche“ führt „Einkauf: Jungle Leaves“ zu einer Liste zum Abhaken für den Besuch beim Händler. Sie füllt sich selbst: Wünsche mit dem Händler als Herkunft oder im Shop-Link, dazu offene Merklisten-Einträge mit einem Link zum Händler. Zeigt der Link woanders hin oder braucht der Posten einen eigenen Text, hilft das Feld `einkauf` in `merkliste.json` (`haendler`, wahlweise `titel`, `preis`, `hinweis`). Dasselbe Feld in `pflanzen.json` setzt eine Pflanze im Besitz als Ersatzkauf auf die Liste. Haken speichert nur das jeweilige Gerät. Weitere Händler kommen in `HAENDLER` in `index.html`.

## Gießübersicht

Der Tab „Gießen“ fasst alle Pflanzen nach Standort zusammen. Die Angaben stehen je Pflanze im Feld `giessen` in `pflanzen.json`:

| Feld | Werte |
|---|---|
| `wasser` | `weich` (Regen-, destilliertes, Osmosewasser) oder `leitung` |
| `stufe` | `nass`, `feucht`, `antrocknen`, `trocken`, `tauchen` |
| `methode` | frei, z. B. „Anstau“ |
| `kurz`, `winter` | je ein Satz |

## Recherche-Quellen

Wunschlisten-Einträge werden genauso gründlich recherchiert wie Pflanzen im Besitz: Shopseite plus mindestens eine unabhängige Quelle, Namen prüfen.

Luftfeuchte steht immer als Spanne in Prozent im Feld `pflege.feuchte`, mit Quelle. Wo keine Quelle eine Zahl nennt, steht „Richtwert, keine geprüfte Quelle“ dabei.

Bestimmung und Namen: Fachgesellschaften (International Aroid Society, American Begonia Society, American Orchid Society, Bromeliad Society International, Gesneriad Reference Web, LLIFLE für Sukkulenten und Kakteen), dazu GBIF, Tropicos und die Biodiversity Heritage Library. Für Karnivoren zusätzlich die International Carnivorous Plant Society, für akzeptierte Namen Plants of the World Online (Kew).
