# Format der `buecher.csv`

Die Webseite (`index.html`) liest diese Datei beim Öffnen automatisch ein. Neue Bücher
einfach als neue Zeilen anfügen (auf GitHub: Datei öffnen → Stift-Symbol → Zeile
anhängen → Commit), danach die Beispielzeilen mit „BEISPIEL“ im Titel löschen.

## Spalten (Reihenfolge und Namen nicht ändern)

| Spalte | Bedeutung |
|---|---|
| `titel` | Buchtitel |
| `autor` | Autor/in |
| `amazon_preis` | Preis in Euro, **Punkt** als Dezimalzeichen (z. B. `12.99`). Leer lassen, wenn nicht verfügbar. |
| `amazon_lieferzeit` | Freitext, z. B. `Lieferung in 2-3 Tagen`. Enthält der Text `Wochen`, wird er auf der Seite automatisch gelb markiert. |
| `amazon_url` | Direkter Produktlink, bei Amazon meist `https://www.amazon.de/dp/<ASIN>` |
| `amazon_cover` | Bild-URL des Covers: auf der Amazon-Produktseite mit der rechten Maustaste aufs Cover klicken → „Bild-Adresse kopieren“. Leer lassen = Platzhalter. |
| `thalia_preis` | wie `amazon_preis` |
| `thalia_lieferzeit` | wie `amazon_lieferzeit` (z. B. `2-3 Wochen` – wird gelb markiert) |
| `thalia_url` | Produktlink von thalia.de (Link „Details“ kopieren) |
| `stand` | Datum der letzten Preisprüfung, Format `JJJJ-MM-TT` (z. B. `2026-12-09`) |

## Regeln

- Kodierung UTF-8, Komma als Spaltentrenner. Enthält ein Feld ein Komma, in
  doppelte Anführungszeichen setzen: `"Titel, der ein Komma hat"`.
- Nicht verfügbare Felder leer lassen (z. B. kein Thalia-Preis, wenn vergriffen –
  dann in `thalia_lieferzeit` gern `Vergriffen` schreiben).
- Preise ohne Währungssymbol eintragen, nur die Zahl.
- Ein Buch bleibt beim Preisfilter sichtbar, wenn mindestens einer der beiden
  Preise in den gewählten Rahmen fällt; der andere wird ausgegraut.
