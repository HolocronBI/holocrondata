---
layout: ../../layouts/BlogPost.astro
title: "Daten aus mehreren Quellen zusammenführen: Worauf es dabei ankommt"
excerpt: "Daten aus ERP, CRM und Tabellenkalkulation zu vereinen ist komplex. Wir zeigen, worauf es bei der Integration wirklich ankommt — und wo die größten Fehler entstehen."
date: 2026-12-07
tag: Daten bereinigen
readTime: 5
---

## Das Kernproblem: Daten liegen überall

In den meisten mittelständischen Unternehmen ist das Bild ähnlich: Der Vertrieb arbeitet mit seinem CRM, die Produktion nutzt das ERP-System, die Buchhaltung führt Listen in Excel, und der Kundenservice hat nochmal eine eigene Datenbank. Jede Abteilung hat ihre Wahrheit — und diese Wahrheiten widersprechen sich häufig.

Wir sehen in der Beratung immer wieder, dass Unternehmen irgendwann merken: Um überhaupt eine Aussage zu treffen — etwa über Kundenrentabilität, Lagerbestände oder Lieferperformance — müssen Daten zusammengezogen werden. Das klingt einfach, ist aber in der Praxis ein häufiger Auslöser für Frustration und zeitraubende manuelle Workarounds.

Die zentrale Frage lautet nicht: Können wir die Daten zusammenführen? Sondern eher: Wie machen wir es so, dass wir den Daten danach vertrauen können?

## Strukturelle Unterschiede erkennen

Bevor man eine Zeile Daten importiert, lohnt sich ein Blick auf die Struktur. Ein einfaches Beispiel: Im CRM speichert der Vertrieb Kundenbezeichnungen manchmal als "Acme GmbH", manchmal als "ACME GMBH", manchmal als "Acme GmbH (München)". Im ERP steht "Acme". Eine einfache Zusammenführung nach Kundennamen wird hier zu Duplikaten oder fehlenden Zuordnungen führen.

Wir empfehlen, vor jeder Integration ein Inventar zu machen: Welche Felder gibt es in jeder Quelle? Wie sind die Datentypen — Zahl, Text, Datum? Welche Besonderheiten hat jedes System? Das Ziel ist nicht Perfektion, sondern Klarheit über das, was anders ist.

Ein häufiges Problem ist auch die fehlende oder inkonsistente Verwendung von eindeutigen Schlüsseln. Ein Produkt kann in der einen Quelle über eine SKU identifiziert werden, in der anderen über einen Produktnamen. Wenn diese Zuordnung nicht dokumentiert ist, verliert man schnell den Überblick, welcher Datensatz welchem entspricht.

## Datenqualität vor Integration prüfen

Bevor Daten zusammenfließen, gehören sie gereinigt. Das ist nicht glamourös, aber es ist entscheidend. Leere Felder, Schreibfehler, Dezimaltrennzeichen-Chaos, Datumsformate die nicht standardisiert sind — das alles multipliziert sich, wenn mehrere Quellen kombiniert werden.

Wir empfehlen einen strukturierten Ansatz: Für jede Quelle einzeln durchgehen und die grundlegende Qualität prüfen. Wie viele Einträge haben leere Werte bei kritischen Feldern? Wie sieht die Verteilung aus — gibt es Ausreißer oder unplausible Werte? Wenn beispielsweise in einer Kundenliste die Rechnungsadresse in 30 Prozent der Fälle fehlt, ist das ein Problem, das vor der Integration gelöst werden muss.

Die gute Nachricht: Viele dieser Prüfungen lassen sich automatisieren und regelmäßig wiederholen. Das spart Zeit und verhindert, dass sich Fehler unbemerkt ins Gesamtbild einschleichen.

## Die richtige Zuordnungslogik finden

Wenn mehrere Systeme zusammengebracht werden, stellt sich die Frage: Wie wissen wir, welcher Datensatz in System A mit welchem in System B identisch ist?

Das ist nicht immer trivial. Ein Kunde kann im CRM unter drei verschiedenen Kontakten gespeichert sein, obwohl es sich um dieselbe Person handelt. Eine Bestellung kann in einem System mit Auftragsnummer referenziert werden, in einem anderen nur mit Kundennamen und Datum.

Wir empfehlen, diese Zuordnungslogik explizit zu dokumentieren — am besten in einem Mapping-Dokument. Beispiel: "Ein Kunde wird als identisch betrachtet, wenn Kundennummer gleich UND Firmenname (normalisiert) gleich." Oder: "Ein Produkt wird über die SKU verknüpft; bei fehlender SKU nutzen wir die Kombination aus Kategorie und Produktname."

Diese Regeln sollten bewusst gewählt sein, nicht zufällig entstehen. Manchmal zeigt sich erst während der Implementierung, dass die Logik nicht aufgeht — dann ist es wichtig, rechtzeitig nachjustieren zu können.

## Duplikate und Konflikte handhaben

Selbst mit guter Logik werden sich Duplikate zeigen. Ein Kunde, der in mehreren Systemen mit leicht unterschiedlichen Daten erfasst ist. Eine Transaktion, die zwei verschiedene Datumsangaben hat.

Hier braucht es Regeln: Welche Quelle ist autoritativ? Oder wird der aktuellste Wert genommen? Werden Datensätze zusammengeführt oder bleibt eine Trennung bestehen? Das klingt technisch, ist aber ein strategisches Thema. Wenn beispielsweise das CRM die neuere Adresse eines Kunden hat als das ERP, aber das ERP für die Abrechnung maßgeblich ist, muss das bewusst entschieden werden.

Wir empfehlen, auch hier transparent zu sein: Dokumentieren, welche Konflikte es gab, wie sie gelöst wurden. Das hilft später bei der Interpretation von Zahlen und bei der Fehlerbehebung.

## Kontinuierliche Synchronisation denken

Es ist ein großer Unterschied, ob Daten einmalig zusammengezogen werden oder ob dies regelmäßig geschieht. Einmalig ist einfacher, aber schnell veraltet. Regelmäßig ist aufwendiger, aber ermöglicht aktuelle Erkenntnisse.

Wir sehen hier oft einen pragmatischen Weg: Kritische Daten werden täglich oder wöchentlich synchronisiert, weniger kritische monatlich. Die Regeln für diese Synchronisation sollten so einfach wie möglich sein — wenn die Integration zu komplex wird, bricht sie irgendwann zusammen.

## Die menschliche Komponente nicht vergessen

Letztlich braucht es auch Menschen, die diese Integrationsprozesse verstehen, überwachen und anpassen. Wer ist verantwortlich, wenn Zahlen nicht stimmen? Wer überprüft regelmäßig, ob die Datenzusammenführung noch wie geplant läuft?

Wir empfehlen, diese Verantwortung klar zuzuweisen — oft ist das ein Datenmanager oder eine BI-Rolle. Diese Person sollte die Zuordnungsregeln kennen, die Qualitätsprüfungen durchführen und das System im Blick behalten.

## Fazit: Struktur schafft Vertrauen

Daten aus mehreren Quellen zusammenführen ist kein rein technisches Problem. Es geht darum, Klarheit zu schaffen: Welche Daten haben wir? Wie unterscheiden sie sich? Welche Regeln folgen wir bei der Zusammenführung? Wie stellen wir sicher, dass die Qualität stimmt?

Wer diese Fragen beantwortet und dokumentiert, hat eine solide Grundlage. Die Ergebnisse werden nachvollziehbar, die Fehlerquote sinkt, und das Vertrauen in die Daten wächst.

Wenn Sie unsicher sind, wie Sie diesen Weg strukturiert angehen — oder wenn Sie bereits versucht haben, Daten zusammenzubringen, und es ist schiefgelaufen — sprechen Sie mit uns. Wir helfen dabei, klare Regeln zu definieren und die Integration so zu gestalten, dass sie hält.

[Kontakt aufnehmen](/kontakt)