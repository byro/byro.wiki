# Kontenplanplanung

Status quo und Ideen zur Kontoführung in byro. 
(_This page is in German because it's mostly German centered and Habensaldoübertragsbuchung is awkward in English ;-) ._)

## Status quo

Es gibt zwei Standard-Konten Spendenkonto und Beitragskonto. Kontobewegungen haben ein Feld mit dem sie Mitgliedern zugeordnet werden können.
Der effektive Mitgliedssaldo ergibt sich aus Eingehend - Ausgehend für alle Beitragskonten für alle Buchungen die dem Mitglied zugeordnet sind.

Die regelmäßigen automatischen Beitragsbuchungen werden dargestellt als

    x EUR von Beitragskonto nach "nichts", zugeordnet zu Mitglied y

Ein eingehender Mitgliedsbeitrag auf dem Bankkonto können verbucht werden als

    x EUR von "nichts" nach Beitragskonto, zugeordnet zu Mitglied y

Die Summe der Ausgehend-Einträge im Mitgliedskonto entspricht den Beiträgen die gezahlt werden sollten. Die Summe der Eingehend-Einträge im Mitgliedskonto entspricht den Beiträgen die erhalten wurden.

## Weiterentwicklung

In doppelter Buchführung mit Bankkonto würde man mindestens drei Konten haben:
* Mitgliedsbeiträge, Erfolg/Ertrag
* Ausstehende Mitgliedsbeiträge, Bestand/Aktiva/Forderungen
* Bankkonto, Bestand/Aktiva/Bank

Die regelmäßigen Beitragsbuchungen wären dann

    Ausstehende Mitgliedsbeiträge (Soll) an Mitgliedsbeiträge (Haben), x EUR, zugeordnet zu Mitglied y

Eine eingehende Zahlung auf dem Bankkonto wäre dann

    Bankkonto (Soll) an Ausstehende Mitgliedsbeiträge (Haben), x EUR, zugeordnet zu Mitglied y

"Mitgliedsbeiträge" zeigt im Haben die Menge an Mitgliedsbeiträgen die der Verein insgesamt 'verdient' hat. Es gibt quasi keine Soll-Buchungen hier, ausser evt. Korrekturen/Rückbuchungen.

"Ausstehende Mitgliedsbeiträge" ist ein Forderungskonto. Ausstehende Beiträge stehen im Soll, gezahlte Beiträge im Haben.

"Bankkonto" ist ein normales Aktivkonto.