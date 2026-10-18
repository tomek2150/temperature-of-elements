# Periodensystem – Aggregatzustände

Interaktives Periodensystem im Browser: Mit zwei Schiebereglern stellst du die **Temperatur**
(−273 °C bis 6000 °C) und den **Druck** (1 Pa bis 10 MPa) ein und siehst für jedes Element, ob es
**fest** (schwarz), **flüssig** (blau), **gasförmig** (rot) oder **überkritisch** (violett) ist.

## Starten

`index.html` herunterladen und per Doppelklick im Browser öffnen. Keine Installation, keine
Internetverbindung nötig.

## Ansichten

| Ansicht | Was sie zeigt |
|---|---|
| Periodensystem | Klassische Anordnung, Symbolfarbe = Aggregatzustand, Hintergrund = Elementkategorie |
| Nach Schmelzpunkt / Nach Siedepunkt | Elemente zeilenweise vom niedrigsten zum höchsten Wert beim eingestellten Druck |
| Temperaturleiter | Ein Balken pro Element (fest / flüssig / gasförmig / überkritisch) entlang der Temperaturachse |
| Temperaturkarte | Jedes Element am Punkt (Ende des festen Zustands, Beginn des gasförmigen) – Elemente mit ähnlichen Temperaturbereichen liegen nah beieinander |
| 3D mit Druck | Die Temperaturkarte mit dem Druck als dritter Achse; jedes Element wird zu einer Linie. Mit der Maus drehbar |

Ein **Klick auf ein Element** öffnet sein Phasendiagramm (Druck gegen Temperatur) mit Tripelpunkt,
kritischem Punkt und den Messpunkten der Dampfdruckkurve. Ein Klick ins Diagramm setzt Temperatur und Druck.

## Daten

Alle Werte aus dem *CRC Handbook of Chemistry and Physics*, übernommen von den Wikipedia-Datenseiten
[Melting points](https://en.wikipedia.org/wiki/Melting_points_of_the_elements_(data_page)),
[Boiling points](https://en.wikipedia.org/wiki/Boiling_points_of_the_elements_(data_page)),
[Vapor pressures](https://en.wikipedia.org/wiki/Vapor_pressures_of_the_elements_(data_page)) und
[Critical points of the elements](https://en.wikipedia.org/wiki/Critical_points_of_the_elements_(data_page)).
Wo das CRC keinen Wert nennt, ist die Ersatzquelle (Lange's Handbook, WebElements) im Tooltip angegeben.

## Modell und Grenzen

- Die Siede- bzw. Sublimationskurve wird zwischen den Messpunkten (1 Pa bis 100 kPa, Normalsiedepunkt,
  kritischer Punkt) nach Clausius-Clapeyron interpoliert; unterhalb des niedrigsten Messpunkts extrapoliert.
- Der Schmelzpunkt wird als druckunabhängig angenommen (bis 100 bar meist weniger als 1 °C Verschiebung).
- Oberhalb von 1 bar ist die Siedekurve nur für die 21 Elemente mit gemessenem kritischem Punkt bekannt;
  sonst ist der Zustand oberhalb des Normalsiedepunkts „unbekannt“.
- Kohlenstoff und Arsen sublimieren bei Normaldruck und werden erst oberhalb ihres Tripelpunkts flüssig.
- Promethium und Actinium: keine Dampfdruckmessung, Kurve aus dem Siedepunkt geschätzt (Trouton-Regel).
- Für Elemente ab Fermium (100) gibt es keine Messwerte; sie werden grau dargestellt.
- Geschätzte Werte sind mit „≈“ markiert bzw. in der Temperaturleiter schraffiert.
