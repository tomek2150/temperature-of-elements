# Periodensystem – Aggregatzustände

Interaktives Periodensystem im Browser: Mit einem Schieberegler stellst du die Temperatur
zwischen −273 °C und 6000 °C ein und siehst für jedes Element, ob es bei dieser Temperatur
**fest** (schwarz), **flüssig** (blau) oder **gasförmig** (rot) ist – bei Normaldruck (1013 hPa).

## Starten

`index.html` herunterladen und per Doppelklick im Browser öffnen. Keine Installation, keine
Internetverbindung nötig.

## Ansichten

| Ansicht | Was sie zeigt |
|---|---|
| Periodensystem | Klassische Anordnung, Symbolfarbe = Aggregatzustand, Hintergrund = Elementkategorie |
| Nach Schmelzpunkt / Nach Siedepunkt | Elemente zeilenweise vom niedrigsten zum höchsten Wert – die Farbfront läuft beim Regeln gleichmäßig durch |
| Temperaturleiter | Ein Balken pro Element (fest / flüssig / gasförmig) entlang der Temperaturachse |
| Temperaturkarte | Jedes Element am Punkt (Schmelzpunkt, Siedepunkt) – Elemente mit ähnlichen Temperaturbereichen liegen nah beieinander |

Beim Umschalten gleiten die Elemente animiert an ihre neue Position. In Leiter und Karte kann
die Temperatur auch per Klicken oder Ziehen gesetzt werden. Ein Tooltip zeigt Schmelz- und
Siedepunkt jedes Elements.

## Daten

Schmelz- und Siedepunkte bei Normaldruck aus dem *CRC Handbook of Chemistry and Physics*,
übernommen von den Wikipedia-Datenseiten
[Melting points of the elements](https://en.wikipedia.org/wiki/Melting_points_of_the_elements_(data_page))
und [Boiling points of the elements](https://en.wikipedia.org/wiki/Boiling_points_of_the_elements_(data_page)).
Wo das CRC keinen Wert nennt, ist die Ersatzquelle (Lange's Handbook, WebElements) im Tooltip angegeben.

Besonderheiten:
- Kohlenstoff und Arsen sublimieren bei Normaldruck (fest → gasförmig).
- Helium wird bei Normaldruck nicht fest.
- Für Astat, Protactinium, Berkelium, Californium und Einsteinium ist kein verlässlicher Siedepunkt bekannt.
- Für Elemente ab Fermium (100) gibt es keine Messwerte; sie werden grau dargestellt.
- Geschätzte Werte sind mit „≈“ markiert.
