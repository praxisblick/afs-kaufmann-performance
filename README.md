# AFS-Kaufmann X6 – Datumsabhängige Wartezeit im Arbeitsablauf

## Beobachtung

Die Hänger in AFS-Kaufmann X6 traten schon deutlich vor der
Untersuchung im August 2026 auf. Die Wartezeit wurde von Monat
zu Monat länger. Bei Aufträgen, Angeboten und Rechnungen trat
die Verzögerung bei jedem beobachteten Vorgang auf. Bei Artikeln
passierte es nach meiner Erinnerung ungefähr bei jedem fünften.

## Untersuchung mit WinDbg

Bei der Untersuchung im August 2026 stand der betroffene Thread
während eines Hängers in einem `Sleep`-Aufruf mit 30.800 Millisekunden.
Im untersuchten Codepfad wurden das aktuelle Jahr und der Monat
ausgelesen. Die Berechnung ergab mit jedem weiteren Monat einen
höheren Wert für den `Sleep`-Aufruf.

Seit die Wartezeit testweise entfernt wurde, ist der untersuchte
Hänger in der verwendeten Version nicht mehr aufgetreten.

## Rückmeldung des Herstellers

AFS bot nach der Meldung ein Upgrade auf eine neuere Version an,
das das Problem beheben sollte. Die technische Frage blieb offen:
Welchen Zweck erfüllt die aus Jahr und Monat berechnete Wartezeit
mitten in einem normalen Arbeitsvorgang?

## Beobachtungen aus anderen Installationen

Wer dasselbe Verhalten beobachtet, kann einen Issue mit der
eingesetzten Programmversion, dem betroffenen Arbeitsvorgang
und der gemessenen Dauer eröffnen. Für einen Vergleich ist
auch interessant, ob der Vorgang nach einem Upgrade ohne
Wartezeit abläuft.
