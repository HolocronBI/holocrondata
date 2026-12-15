---
layout: ../../layouts/BlogPost.astro
title: "Wie man erkennt, ob eine Datenquelle grundsätzlich unbrauchbar ist"
excerpt: "Nicht jede Datenquelle lohnt sich zu retten. Wir zeigen, woran Sie früh erkennen, ob eine Quelle grundsätzlich zu problematisch ist."
date: 2026-12-15
tag: Daten bereinigen
readTime: 5
---

## Wann lohnt sich die Bereinigung nicht mehr?

Bei der Arbeit mit Daten stellt sich immer wieder die gleiche Frage: Können wir diesen Datensatz noch retten, oder verschwenden wir nur Zeit und Budget? Es gibt Situationen, in denen eine Datenquelle so grundlegend fehlerhaft ist, dass selbst intensivste Bereinigung keinen brauchbaren Zustand herstellt. Wir zeigen, woran Sie diese Fälle frühzeitig erkennen.

## Das Problem der schleichenden Hoffnung

Ein häufiges Phänomen in Unternehmen ist die unterschätzte Hoffnung. Man hat eine Datenquelle identifiziert, die theoretisch wertvoll sein könnte. Sie enthält vielleicht Kundeninformationen oder Verkaufsdaten aus den letzten Jahren. Der erste Blick wirkt nicht hoffnungslos. Aber je tiefer man eindringt, desto deutlicher wird: Die Qualität ist so schlecht, dass Bereinigung allein nicht ausreicht.

Das Problem dabei ist, dass man oft erst nach Stunden oder Tagen der Analyse merkt, dass man auf einem Holzweg ist. Wir empfehlen daher, bereits bei der initialen Bewertung gezielt nach bestimmten Warnsignalen zu suchen. Das spart am Ende Zeit und Geld.

## Warnsignal 1: Strukturelle Unvollständigkeit

Manche Datenquellen sind schlicht nicht vollständig genug, um sie sinnvoll zu nutzen. Das ist nicht dasselbe wie fehlende einzelne Werte. Gemeint ist: Der Datenbestand hat grundlegend nicht die Struktur, die Sie benötigen.

Ein Beispiel: Sie möchten Kundenanalysen durchführen und haben eine alte Excelliste, in der Kundendaten gespeichert sind. Beim Durchsehen stellen Sie fest, dass die Spalte "Branche" komplett leer ist, die Spalte "Ansprechpartner" ist teilweise vorhanden, teilweise nicht, und es gibt keine durchgehende Kundennummer. Theoretisch könnten Sie diese Daten ergänzen. Aber wenn der Zustand über viele Jahre bestanden hat, was sagt das über die Zuverlässigkeit der übrigen Daten aus?

Wir sehen hier ein tieferes Problem: Wenn die organisatorische Struktur nicht vorhanden war, um vollständige Daten zu sammeln, wird Bereinigung nur Symptombekämpfung. Sie müssen dann entscheiden: Ist es sinnvoller, diese Quelle zu ignorieren oder komplett neu aufzubauen?

## Warnsignal 2: Mangelnde Nachvollziehbarkeit

Manche Datenquellen lassen sich nicht verstehen. Es gibt keine Dokumentation, niemand weiß mehr, wie die Daten entstanden sind, welche Transformationen durchgeführt wurden oder welche Geschäftslogik dahintersteckt.

Stellen Sie sich vor: Sie haben eine Datenbank, in der Produktpreise gespeichert sind. Es gibt Einträge von vor fünf Jahren, aber Sie wissen nicht, ob diese Preise noch aktuell sind, ob sie regelmäßig aktualisiert werden, oder ob die Datenbankabfrage selbst fehlerhaft war. Niemand im Unternehmen kann das erklären, weil derjenige, der das System aufgesetzt hat, längst weg ist.

In solchen Fällen ist jede Analyseergebnis fragwürdig. Sie können nicht sicher sein, was Sie überhaupt sehen. Eine Bereinigung würde hier nur Fassade spielen — Sie hätten saubere Daten mit unbekanntem Gehalt.

## Warnsignal 3: Systematische Messfehlschaltungen

Es gibt Datenquellen, in denen nicht zufällige Fehler vorliegen, sondern systematische Verfälschungen. Das ist besonders tückisch, weil die Daten oberflächlich korrekt aussehen können.

Ein Beispiel: Ein System erfasst Verkaufsabschlüsse, aber es wurde vor drei Jahren so umgebaut, dass plötzlich ein ganz anderer Datenfluss entstand. Alte und neue Daten sind strukturell nicht kompatibel. Oder ein Sensorsystem meldet Messwerte, aber es wurde zwischendurch einmal neu kalibriert, und niemand dokumentierte diese Änderung. Die Werte vor und nach diesem Datum sind daher nicht miteinander vergleichbar.

In solchen Fällen können Sie zwar einzelne Fehler bereinigen. Aber Sie bereinigen nicht das grundlegende Problem: Die Vergleichbarkeit der Daten ist kompromittiert. Jede Analyse, die Trends über mehrere Jahre zeigen soll, wird in die Irre gehen.

## Warnsignal 4: Extrem hohe Fehlerquoten bei Stichproben

Bevor Sie sich auf ein großes Bereinigungsprojekt einlassen, sollte eine erste Stichprobe durchgeführt werden. Sie schauen sich 50 oder 100 Datensätze an und prüfen, wie viele Probleme Sie finden.

Wenn Sie dabei feststellen, dass 30 oder 40 Prozent der Datensätze fundamental fehlerhaft sind — also nicht nur Tippfehler oder fehlende Werte, sondern logisch unmöglich oder völlig widersprüchlich — dann ist das ein starker Indikator. Eine Datenquelle mit solch hoher Fehlerquote wird nach einer Bereinigung möglicherweise konsistent aussehen, aber Sie können nicht darauf vertrauen, dass die bereinigten Daten korrekt sind. Sie würden Fehlern beseitigen, aber nicht die zugrundeliegenden Probleme beheben.

## Warnsignal 5: Unmögliche oder nicht dokumentierte Quellengeschichte

Manche Datenquellen sind älter als die Systeme, aus denen sie stammen. Es gibt Daten, die von Hand in Exceltabellen übertragen wurden, mehrfach zwischen verschiedenen Programmen exportiert und importiert, ohne dass je dokumentiert wurde, was dabei passierte.

In diesen Fällen ist die Datenqualität oft nicht zu retten, weil Sie nicht wissen, wo die Fehler entstanden sind. Es könnte der Export-Prozess gewesen sein. Es könnten Fehler bei der manuellen Übertragung sein. Es könnte eine veraltete Definition von Feldern sein. Sie sehen nur das Endergebnis, verstehen aber die Geschichte nicht.

## Die ehrliche Bestandsaufnahme

Wir empfehlen, bei Datenquellen früh eine ehrliche Bewertung durchzuführen. Nicht jeder Datensatz ist es wert, gerettet zu werden. Die Kosten für eine umfassende Bereinigung plus die Unsicherheitskosten, die von fehlerhaften Daten ausgehen, können schnell größer sein als der Nutzen.

Manchmal ist es sinnvoller, eine neue, kleinere Datenquelle aufzubauen, bei der Sie von Anfang an auf Qualität achten. Manchmal ist es klüger, sich auf Datenquellen zu konzentrieren, bei denen die Probleme lösbar sind.

Die Fähigkeit, unbrauchbare Datenquellen früh zu identifizieren, ist nicht pessimistisch — sie ist realistisch und wirtschaftlich sinnvoll.

## Nächste Schritte

Wenn Sie unsicher sind, ob eine Ihrer Datenquellen noch zu retten ist, helfen wir gerne bei einer ersten Einschätzung. Manchmal reicht ein externer Blick, um zu erkennen, wo noch Potenzial ist und wo die Zeit besser woanders investiert werden sollte.

[Kontakt aufnehmen](/kontakt) — wir beraten Sie unverbindlich.