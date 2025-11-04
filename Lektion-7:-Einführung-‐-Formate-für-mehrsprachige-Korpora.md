In den vorherigen Lektionen haben Sie mit **wget**, **curl** und **trafilatura** gelernt, wie man **Webinhalte automatisiert herunterlädt und als Text speichert**.  
Diese Inhalte bilden nun die Grundlage für den nächsten Schritt: **Datenaufbereitung und Alignment**.

Oft sind die heruntergeladenen Texte **mehrsprachig** (z. B. von institutionellen oder EU-Webseiten)  
oder liegen **in parallelen Sprachversionen** vor.  Damit diese Texte für Übersetzungsforschung, Terminologiearbeit oder maschinelles Lernen genutzt werden können,  müssen sie in **strukturierte Formate** wie **TMX** oder **zweisprachige Tabellenformate** überführt werden.

Übersetzungsspeicher (Translation Memories, TMX-Dateien) sind ein zentraler Bestandteil professioneller Übersetzungsumgebungen. Sie speichern bereits übersetzte Segmente in einem standardisierten XML-Format, sodass sie in verschiedenen Tools weiterverwendet werden können.

In diesem Kurs geht es nun darum, diese Daten auch ausserhalb klassischer CAT-Tools zu bearbeiten – etwa, um sie zu analysieren, zu überprüfen oder mit anderen Ressourcen zu kombinieren. Dazu lernen Sie, parallele einsprachige Dateipaare in zweisprachige tabellarisches Format umzuwandeln, TMX-Dateien in tabellarische Textformate zu überführen, tabellarische Paralleltexte in TMX umzuwandeln (mit der Kommandozeile und mit dem Tool LF Aligner).

Ziel ist, dass Sie am Ende der Lektion wissen, wie man mit offenen Werkzeugen und Kommandozeilen-Tools effizient zwischen den gängigen Austauschformaten wechselt. Konkret werden Sie in dieser Lektion die folgenden Umwandlugsprozessen kennenlernen.

### 1. Parallele Dateien in ein zweisprachiges Tabellenformat umwandeln 

In den vorherigen Lektionen haben Sie gelernt, wie man mit `wget`, `curl` und `trafilatura` Webinhalte automatisiert herunterlädt und als Textdateien speichert. Dabei können Sie beispielsweise unterschiedliche Sprachversionen derselben Webseite erfassen – etwa eine deutsche und eine englische Version einer Institution, eines Unternehmens oder einer EU-Seite. Diese heruntergeladenen Dateien bilden die Grundlage für die nächste Phase der Datenaufbereitung:
Hier lernen Sie, wie Sie aus den einzelnen, einsprachigen Textdateien eine zweisprachige Tabelle erstellen, in der jedes Satzpaar nebeneinander steht. Mit einfachen Werkzeugen wie paste, PowerShell-Skripten oder Python lässt sich dieser Schritt leicht automatisieren – und er bildet die Brücke zwischen der Datenerhebung (Scraping) und der Datennutzung (Analyse, TMX-Erstellung, Korpusarbeit).

### 2. Parallele Dateien in TMX umwandeln

Manchmal liegen Übersetzungen nicht als TMX-Dateien, sondern als zwei getrennte Textdateien vor – eine für die Ausgangs- und eine für die Zielsprache.
In diesem Abschnitt lernen Sie, wie Sie solche parallelen Textdateien mithilfe von Tools wie _translate-toolkit_ über die Kommandozeile in ein standardisiertes TMX-Format konvertieren können. So können Sie bestehende Übersetzungen in CAT-Tools importieren oder mit anderen Datensätzen zusammenführen. Neben der direkten Konvertierung bietet sich auch ein zweistufiger Ansatz an: Aus tabellarischen Dateien lassen sich zunächst PO-Dateien (Portable Object) erstellen, die sich anschliessend mit po2tmx in TMX umwandeln lassen.


### 3. TMX in tabellarische Textdateien umwandeln

In vielen Situationen ist es nützlich, Inhalte aus einer TMX-Datei in einer tabellarischen Form darzustellen – etwa, um sie in Excel, LibreOffice oder einem Statistiktool zu öffnen.
In diesem Abschnitt lernen Sie, wie Sie TMX-Dateien mit Tools wie dem _translate-toolkit_ in CSV- oder TXT-Formate umwandeln. Sie erfahren, wie Sie die Spaltenstruktur (Quell- und Zieltext) anpassen können und wie sich diese Dateien weiterverarbeiten lassen, z. B. zur Qualitätskontrolle oder Datenaufbereitung.


### 4. TMX-Erstellung über den LF Aligner (Ailgnment)

⚠️ Erst in der nächsten Woche ⚠️ 
Alternativ können Sie mit dem LF Aligner aus bestehenden Übersetzungen oder Dokumentpaaren direkt einen TMX-Speicher erzeugen. Der LF Aligner ist ein frei verfügbares Desktop-Programm zur automatischen Ausrichtung zweisprachiger Texte.
Im Gegensatz zu Kommandozeilen-Tools wie paste, csv2po oder tmx2csv benötigt der LF Aligner keine Programmierkenntnisse und bietet eine grafische Benutzeroberfläche (GUI).
Er ist besonders nützlich, wenn: die beiden Textdateien nicht exakt satzweise parallel sind, oder wenn Sie längere Dokumente (z. B. Word-, PDF- oder HTML-Dateien) ausrichten möchten. Während Kommandozeilen-Tools einfach Zeile für Zeile zusammenführen, nutzt der LF-Aligner statistische und linguistische Methoden, um Sätze automatisch einander zuzuordnen.
Dadurch erkennt er z. B., wenn ein Satz in einer Sprache aus zwei kürzeren Sätzen in der anderen Sprache besteht.

---

Im nächste Abschnitt sehen Sie (noch einmal), wie Sie [parallele einsprachige Dateien in ein zweisprachiges tabellenförmiges Format umwandeln](https://github.com/mkappus1/datenmanagement-mt-25/wiki/7.1-Parallele-Dateien-in-ein-zweisprachiges-tabellenf%C3%B6rmiges-Format-umwandeln) können. 