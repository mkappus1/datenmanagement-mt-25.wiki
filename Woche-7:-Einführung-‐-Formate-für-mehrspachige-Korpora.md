In den vorherigen Lektionen haben Sie mit **wget**, **curl** und **trafilatura** gelernt,  
wie man **Webinhalte automatisiert herunterlädt und als Text speichert**.  
Diese Inhalte bilden nun die Grundlage für den nächsten Schritt: **Datenaufbereitung und Alignment**.

Oft sind die heruntergeladenen Texte **mehrsprachig** (z. B. von institutionellen oder EU-Webseiten)  
oder liegen **in parallelen Sprachversionen** vor.  Damit diese Texte für Übersetzungsforschung, Terminologiearbeit oder maschinelles Lernen genutzt werden können,  müssen sie in **strukturierte Formate** wie **TMX** oder **zweisprachige Tabellenformate** überführt werden.

Übersetzungsspeicher (Translation Memories, TMX-Dateien) sind ein zentraler Bestandteil professioneller Übersetzungsumgebungen. Sie speichern bereits übersetzte Segmente in einem standardisierten XML-Format, sodass sie in verschiedenen Tools weiterverwendet werden können.

Idiesem Kurs geht es nun darum, diese Daten auch ausserhalb klassischer CAT-Tools zu bearbeiten – etwa, um sie zu analysieren, zu überprüfen oder mit anderen Ressourcen zu kombinieren. Dazu lernen Sie, parallele einsprachige Dateipaare in zweisprachige tabellarisches Format umzuwandeln, TMX-Dateien in tabellarische Textformate zu überführen, tabellarische Paralleltexte in TMX umzuwandeln (mit der Kommandozeile und mit dem Tool LF Aligner).

Ziel ist, dass Sie am Ende der Lektion wissen, wie man mit offenen Werkzeugen und Kommandozeilen-Tools effizient zwischen den gängigen Austauschformaten wechselt.

1. TMX in tabellarische Textdateien umwandeln

In vielen Situationen ist es nützlich, Inhalte aus einer TMX-Datei in einer tabellarischen Form darzustellen – etwa, um sie in Excel, LibreOffice oder einem Statistiktool zu öffnen.
In diesem Abschnitt lernen Sie, wie Sie TMX-Dateien mit Tools wie dem translate-toolkit in CSV- oder TXT-Formate umwandeln. Sie erfahren, wie Sie die Spaltenstruktur (Quell- und Zieltext) anpassen können und wie sich diese Dateien weiterverarbeiten lassen, z. B. zur Qualitätskontrolle oder Datenaufbereitung.

2. Parallele Dateien in TMX umwandeln

Manchmal liegen Übersetzungen nicht als TMX-Dateien, sondern als zwei getrennte Textdateien vor – eine für die Ausgangs- und eine für die Zielsprache.
In diesem Abschnitt lernen Sie, wie Sie solche parallelen Textdateien mithilfe von Tools wie translate-toolkit oder LF Aligner in ein standardisiertes TMX-Format konvertieren können.
So können Sie bestehende Übersetzungen in CAT-Tools importieren oder mit anderen Datensätzen zusammenführen.

3. TMX-Erstellung über PO-Dateien und den LF Aligner

Neben der direkten Konvertierung bietet sich auch ein zweistufiger Ansatz an: Aus tabellarischen Dateien lassen sich zunächst PO-Dateien (Portable Object) erstellen, die sich anschliessend mit po2tmx in TMX umwandeln lassen.
Alternativ können Sie mit dem LF Aligner aus bestehenden Übersetzungen oder Dokumentpaaren direkt einen TMX-Speicher erzeugen. In diesem Abschnitt sehen Sie beide Wege im Vergleich und lernen, welche Optionen sich für verschiedene Datensituationen am besten eignen.