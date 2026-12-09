# tog-decoder

Öltemperaturanzeige zum Nachrüsten für ältere Fahrzeuge des VW-Konzerns,
mit dem originalen VW-Sensor.

> Dies ist die öffentliche Kurzfassung des Projekts. Code und Messdaten
> sind nicht öffentlich.

## Worum geht es?

Bei frühen Baujahren (vor 2000) vieler Fahrzeuge des VW-Konzerns fehlt die
Öltemperaturanzeige, zum Beispiel bei:

- VW Golf 4
- VW Bora
- Audi A3 (8L)
- Audi TT (8N)
- und weiteren Modellen derselben Plattform

Der originale Öltemperatur-/Ölstandsgeber lässt sich zwar nachrüsten, das
Kombiinstrument dieser Fahrzeuge kann sein Signal aber nicht auswerten: Der Sensor
liefert keine einfache Spannung, sondern ein codiertes Pulssignal.

## Die Lösung

Eine kleine Mikrocontroller-Schaltung sitzt zwischen Sensor und Anzeige:

1. Sie liest das Pulssignal des Sensors und berechnet daraus die Öltemperatur.
2. Sie gibt den Wert als analoge Spannung (0–5 V) aus.
3. **FIS-Control** zeigt die Spannung als Öltemperatur im Kombiinstrument an.

So lässt sich der originale VW-Sensor auch in den frühen Baujahren nutzen.

## Schaltplan

Der aktuelle Versuchsaufbau auf dem Steckbrett, mit dem das Sensorsignal gemessen
und entschlüsselt wird. Das ist noch nicht die fertige Schaltung fürs Fahrzeug.

![Schaltplan des Versuchsaufbaus](docs/versuchsaufbau.svg)

## Temperaturkennlinie

Gemessen im Wasserbad: Eispunkt und Abkühlkurve. Oberhalb von 72 °C ist die Kurve
vorerst hochgerechnet.

![Temperaturkennlinie](docs/temperaturkurve.svg)

## Stand

- [x] Signal des Sensors zuverlässig gemessen und Aufbau entschlüsselt
- [x] Referenzfühler (DS18B20) eingebunden, Messwerte werden automatisch mitgeschrieben
- [x] Kalibrierung: Eispunkt (0 °C) gemessen
- [x] Kalibrierung: Abkühlkurve im Wasserbad 72 → 30 °C (Genauigkeit ca. ±1 K)
- [ ] Kennlinie über 72 °C: vorerst hochgerechnet, später Abgleich im Fahrzeug
- [ ] Umrechnung in °C auf dem Mikrocontroller
- [ ] Ausgabe als Spannung 0–5 V für FIS-Control
- [ ] Schaltung fürs Fahrzeug (Versorgung, Schutzbeschaltung)
- [ ] später: Ölstand auswerten

## Rechte

© 2026 FS03-AGZ. Alle Rechte vorbehalten.
