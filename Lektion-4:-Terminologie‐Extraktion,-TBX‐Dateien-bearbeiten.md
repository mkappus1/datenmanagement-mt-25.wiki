* Was ist ein Term? Was ist keine Terminologie?
* Warum Terminologie für MT wichtig ist:
* Konsistenz der MT-Ausgabe
* Fehlerarten bei NMT (z. B. falsche Termersetzung)
* Terminologie als Ressource beim Postediting
* Wie kommt Terminologie in ein MT-System? (Vorschau auf spätere Sitzungen)

---

- Was ist Terminologieextraktion?
- Wie unterscheidet sich Terminologie von Nicht-Terminologi in einem Korpus? mit anderen Worten, woran erkennt man Termkandidaten? 
---
### Einführung

Schauen Sie sich den Text _fachtext_lang.txt_ an. Welche Eigenschaften machen aus einem Wort in diesem Text einen Termkandidaten? Machen Sie selbst ein Liste mit 3 oder 4 Kriterien bevor Sie sich die Lösung anzeigen lassen. Welche dieser Kriterien lassen sich vermutlich einfach maschinell prüfen?
<details>
<summary>Lösung anzeigen</summary>

- Fachspezifität (Domänenbezug): Fachwörter unterscheiden sich vom Alltagswortschatz und haben oft eine präzise, technische Bedeutung.
- Monoreferentialität (Eindeutigkeit im Kontext): Der Ausdruck bezeichnet genau eine Sache innerhalb des Fachgebiets.
- Wortlänge: Termini sind oft (aber nicht immer!) länger als Alltagswörter.
- morphologische Komplexität: Termini bestehen oft aus zusammengesetzten oder derivierten Wörtern.
- Häufigkeit (innerhalb eines Fachtexts): Wenn ein Begriff mehrfach innerhalb eines Dokuments oder Korpus vorkommt, ist er ein möglicher Termkandidat.

</details>


### praktische Übung zur Terminologieextraktion mit der Kommandozeile

In dieser Übung lernen Sie, wie Sie mithilfe der Linux-/WSL-Kommandozeile einfache Termkandidaten aus einem Fachtext extrahieren können. Diese Methode nutzt Standardtools, die auf fast jedem System verfügbar sind. Ziel ist es, einen ersten Einblick in die automatische Terminologiearbeit zu erhalten – ohne zusätzliche Software oder Programmierung.


#### Ausgangsmaterial

Sie arbeiten mit einer Textdatei `fachtext.txt`, die einen kurzen Fachtext aus dem medizinischen Bereich enthält. Der Text liegt im reinen `.txt`-Format vor, ohne Formatierungen.

Beispiel:
```text
In der modernen Medizin spielt die Bildgebung eine zentrale Rolle. Verfahren wie die Magnetresonanztomographie (MRT) oder die Computertomographie (CT) ermöglichen eine präzise Diagnostik ...
````

---

#### Schritte der Terminologieextraktion

---

##### **1. Wörter extrahieren (Tokenisierung + Normalisierung)**

Wir wollen den Text in einzelne Wörter („Tokens“) zerlegen und in Kleinbuchstaben umwandeln, damit z. B. „Tumor“ und „tumor“ nicht doppelt gezählt werden.

```bash
cat fachtext.txt | tr -sc '[:alpha:]' '\n' | tr '[:upper:]' '[:lower:]' > tokens.txt
```

**Was passiert hier?**

* `tr -sc '[:alpha:]' '\n'`: trennt alle alphabetischen Wörter (z. B. entfernt Satzzeichen)
* `tr '[:upper:]' '[:lower:]'`: wandelt Grossbuchstaben in Kleinbuchstaben um
* Ergebnis: eine Datei `tokens.txt` mit einem Wort pro Zeile

---

##### **2. Frequenzliste erstellen**

Wir zählen, wie oft jedes Wort im Text vorkommt.

```bash
sort tokens.txt | uniq -c | sort -nr > termkandidaten.txt
```

**Was passiert hier?**

* `sort`: sortiert die Wörter alphabetisch
* `uniq -c`: zählt die Häufigkeit jedes Worts
* `sort -nr`: sortiert die Liste nach Häufigkeit, absteigend
* Ergebnis: Datei `termkandidaten.txt` mit Häufigkeit + Wort

Beispielausgabe:

```
5 medizin
3 diagnose
2 tomographie
...
```

---

##### **3. Fachwörter herausfiltern**

Viele häufige Wörter sind keine Terme. Wir filtern Wörter mit niedriger Frequenz und/oder zu kurzer Länge heraus.

```bash
awk '$1 > 2 && length($2) > 6' termkandidaten.txt > gefiltert.txt
```

**Was passiert hier?**

* `$1 > 2`: nur Wörter mit mindestens 3 Vorkommen
* `length($2) > 6`: nur Wörter mit mehr als 6 Buchstaben (typisch für Fachbegriffe)
* Ergebnis: Datei `gefiltert.txt` – eine erste Liste potenzieller Termkandidaten

---

##### Reflexionsfragen

1. Welche der extrahierten Begriffe sind Ihrer Meinung nach echte Fachbegriffe?
2. Welche Begriffe wären eher Stoppwörter oder zu allgemein?
3. Welche Nachteile hat diese einfache Methode? Was müsste verbessert werden?

---

##### Weiterführende Aufgaben (teils optional)

* Führen Sie den gleichen Prozess an einem Fachtext Ihrer Wahl (ca. 200 Wörter, wichtig der Text muss im .txt Format vorliegen) mindestens noch einmal durch. Machen Sie weitere Durchläufe, in denen Sie die Parameter (Wortlänge, Häufigkeit) anpassen.
Ergänzen Sie eine Stoppwortliste (`stopwords.txt`) und filtern Sie sie mit `grep -v -f stopwords.txt`.
* Verwenden Sie zwei Texte aus verschiedenen Domänen (z. B. Medizin vs. Technik) und vergleichen Sie die häufigsten Begriffe.
* Importieren Sie die gefilterten Begriffe in Excel oder eine Terminologiedatenbank zur Weiterverarbeitung.

---

##### Hinweis

Diese Methode ist ein einfacher Einstieg in die maschinelle Termextraktion und dient in erster Linie dazu einige wichitge Konzepte im Hinblick auf Terminologie einzuführen bzw. aufzufrischen. Für grössere Korpora oder genauere Ergebnisse gibt es spezialisierte Tools und statistische Verfahren – dazu mehr in den nächsten Sitzungen!

```





