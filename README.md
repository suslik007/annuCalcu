# Annuitätenrechner

Aktuelle Version: 1.0.1 (wird in der Oberfläche angezeigt und bei jeder Änderung erhöht, Konstante `VERSION` in `index.html`).

Rein clientseitiger Rechner für Annuitätendarlehen (HTML, CSS, JavaScript, kein Backend, keine Abhängigkeiten).
Einfach `index.html` im Browser öffnen.

## Eingaben
- Darlehenssumme, Sollzins p.a., Zinsmethode (30/360 oder act/act je Monat; ein voller Monat zählt immer als 1/12 Jahr)
- Startdatum (Auszahlung) als exaktes Datum
- Ende als exaktes Datum oder als Dauer (Jahre/Monate)
- Monatliche Rate, eingezogen am Monatsultimo (optional aus Anfangstilgung berechnet)
- Sondertilgungen: einmalig (Betrag + Datum) oder regelmäßig (monatlich, vierteljährlich, halbjährlich, jährlich, optional bis Datum)

## Ausgaben
- Restschuld zum Enddatum bzw. Datum der vollständigen Tilgung, Zinsen gesamt, Raten, Sondertilgungen
- Diagramm der Restschuld und der Zinslast, umschaltbar monatlich / jährlich
- Tilgungsplan als Tabelle (monatlich / jährlich), Kopieren als CSV

## Rechenannahmen
- Zinsen laufen taggenau nach der gewählten Methode und werden mit jeder Rate am Monatsende fällig.
- Die erste Rate fällt am ersten Monatsultimo nach dem Startdatum (anteilige Zinsen).
- Deckt die Rate die Zinsen nicht, werden die offenen Zinsen der Restschuld zugeschlagen (Warnhinweis).
- Sondertilgungen mindern die Restschuld ab ihrem Datum; die letzte Rate ist bei vollständiger Tilgung kleiner.
- Eingaben werden im `localStorage` des Browsers gespeichert.
