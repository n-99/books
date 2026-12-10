# Format der `buecher.csv`

Die Webseite (`index.html`) liest diese Datei beim Öffnen automatisch ein. Neue Bücher
einfach als neue Zeilen anfügen (auf GitHub: Datei öffnen → Stift-Symbol → Zeile
anhängen → Commit), danach die Beispielzeilen mit „BEISPIEL“ im Titel löschen.

## Spalten (Reihenfolge und Namen nicht ändern)

| Spalte | Bedeutung |
|---|---|
| `titel` | Buchtitel |
| `reihe` | Optional: Reihe/Serie, erscheint kursiv unter dem Titel und wird mitgesucht. Leer lassen, wenn keine. |
| `autor` | Autor/in |
| `amazon_preis` | Preis in Euro, **Punkt** als Dezimalzeichen (z. B. `12.99`). Leer lassen, wenn nicht verfügbar. |
| `amazon_lieferzeit_tage` | Lieferzeit in **Tagen**, entweder eine Zahl (`3`) oder ein Spann (`14-21` für „2-3 Wochen“). Werte **bis 5 gelten als Werktage** (Montag bis Samstag, sonntags wird nicht geliefert), **ab 6 als Kalendertage**. Die Seite berechnet daraus das voraussichtliche Lieferdatum ab heute: gelb = spätestes Datum nach Heiligabend oder Spanne ab 2 Wochen; rot = frühestes Datum nach Heiligabend bzw. Text wie `Vergriffen`. |
| `amazon_url` | Direkter Produktlink, bei Amazon meist `https://www.amazon.de/dp/<ASIN>` |
| `amazon_cover` | Bild-URL des Covers: auf der Amazon-Produktseite mit der rechten Maustaste aufs Cover klicken → „Bild-Adresse kopieren“. Leer lassen = Platzhalter. |
| `thalia_preis` | wie `amazon_preis` |
| `thalia_lieferzeit_tage` | wie `amazon_lieferzeit_tage` |
| `thalia_url` | Produktlink von thalia.de (Link „Details“ kopieren) |

## Umrechnungshilfe für Lieferzeiten

| Shop-Angabe | Wert in der CSV |
|---|---|
| „Auf Lager“ (1-3 Werktage) | `1-3` |
| „Lieferung in 1-2 Tagen“ | `1-2` |
| „Lieferung in 2-3 Tagen“ | `2-3` |
| „Lieferung in 3-5 Tagen“ | `3-5` |
| „Lieferung in 1 Woche“ | `7` |
| „Lieferung in 1-2 Wochen“ | `7-14` |
| „Lieferung in 2-3 Wochen“ | `14-21` |
| „Vergriffen“ / „Nicht lieferbar“ | `Vergriffen` (Text) |

Bei Unsicherheit großzügig runden: Minimum eher niedriger, Maximum eher höher ansetzen.

## Regeln

- Sonderzeichen (ä, ö, ü, ß, œ, é …) immer direkt eingeben – niemals durch `?` oder
  Buchstabenkombinationen ersetzen. Die Datei muss als **UTF-8** gespeichert werden
  (GitHub-Webeditor tut das automatisch; bei Excel „CSV UTF-8“ wählen).

- Kodierung UTF-8, Komma als Spaltentrenner. Enthält ein Feld ein Komma, in
  doppelte Anführungszeichen setzen: `"Titel, der ein Komma hat"`.
- Nicht verfügbare Felder leer lassen (z. B. kein Thalia-Preis, wenn vergriffen –
  dann in `thalia_lieferzeit_tage` gern `Vergriffen` schreiben).
- Preise ohne Währungssymbol eintragen, nur die Zahl.
- Ein Buch bleibt beim Preisfilter sichtbar, wenn mindestens einer der beiden
  Preise in den gewählten Rahmen fällt; der andere wird ausgegraut. Der rechte
  Regler ganz rechts bedeutet „unbegrenzt“.
