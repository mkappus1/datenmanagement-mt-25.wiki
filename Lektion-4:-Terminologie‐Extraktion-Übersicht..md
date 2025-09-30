In dieser Lektion lernen Sie In dieser Übung lernen Sie, wie Sie mit einfachen Kommandozeilenbefehlen Termkandidaten aus einem Fachtext automatisch extrahieren können. Sie brauchen dafür keine Programmierkenntnisse – nur ein Terminal (macOS, Linux oder WSL auf Windows). Danach lernen Sie, wie Sie die Ergebnisse mit Hilfe einer sogenannten Stoppwortliste verfeinern könne und wie Sie auch Mehrwortbegriffe aus Texten extrahieren können.

- Was ist Terminologieextraktion? 
- Woran erkennt man Terminologie?
- Grundübung _automatische Term Extraktion mit den Befehlen `tr`, `sort`, `uniq`, `awk`_
- Eine eigene Stoppwortliste erstellen
- Termkandidaten mit Hilfe der Stoppwortliste bereinigen
- Bigramme erstellen & bewerten 

---

- Was ist Terminologieextraktion?
- Wie unterscheidet sich Terminologie von Nicht-Terminologie in einem Korpus? mit anderen Worten, woran erkennt man Termkandidaten? 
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

Sie arbeiten mit einer Textdatei `fachtext.txt`, die einen kurzen Fachtext aus dem medizinischen Bereich enthält.
 
<img width="577" height="64" alt="image" src="https://github.com/user-attachments/assets/b54edb22-56f2-4b4e-92c7-6e8aa4ec7990" />

Der Text liegt im reinen `.txt`-Format vor, ohne Formatierungen.

Beispiel:
```text
Rheumatoid arthritis (RA) is a chronic autoimmune disorder characterized by persistent synovial inflammation and progressive joint destruction. One of the key pathological features of RA is the overproduction of pro-inflammatory cytokines, including tumor necrosis factor-alpha (TNF-alpha), interleukin-1 (IL-1), and interleukin-6 (IL-6). These cytokines play a central role in amplifying the inflammatory response and promoting tissue damage ...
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

<img width="744" height="538" alt="image" src="https://github.com/user-attachments/assets/a039552d-b890-46a3-baa1-25c2d1747f10" />

Schauen Sie sich die Datei `tokens.txt` an und überlegen Sie, welche Schritte noch notwendig sind um daraus sinnvolle Termkandidaten zu erstellen. 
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

<img width="813" height="616" alt="image" src="https://github.com/user-attachments/assets/5f934b91-8463-4d9c-8019-9c7da0d3f616" />

Schauen Sie sich die Datei `termkandidaten.txt` an und überlegen Sie, welche Schritte noch notwendig wären um die Liste auf sinnvolle Termkandidaten zu verkürzen. 
---

##### **3. Fachwörter herausfiltern**

Viele häufige Wörter sind keine Terme. Wir filtern Wörter mit niedriger Frequenz und/oder zu kurzer Länge heraus.

```bash
awk '$1 > 2 && length($2) > 6' termkandidaten.txt > gefiltert.txt
```

**Was passiert hier?**

* `$1 > 2`: nur Wörter mit mindestens 3 Vorkommen (mehr als 2)
* `length($2) > 6`: nur Wörter mit mehr als 6 Buchstaben (typisch für Fachbegriffe)
* Ergebnis: Datei `gefiltert.txt` – eine erste Liste potenzieller Termkandidaten

<img width="706" height="66" alt="image" src="https://github.com/user-attachments/assets/9b738562-d3de-4952-aa18-f07383064a8d" />

---

##### Reflexionsfragen

1. Welche der extrahierten Begriffe sind Ihrer Meinung nach echte Fachbegriffe?
2. Welchen Parameter könnte man hier anpassen um ein besseres Ergebnis zu erzielen? Vergelichen Sie dazu die Datei `termkandidaten.txt` und `gefiltert.txt`
3. Welche Nachteile hat diese einfache Methode? Was müsste verbessert werden?

---

##### Weiterführende Aufgaben (teils optional)

* Führen Sie den gleichen Prozess an einem englischsprachigen Fachtext Ihrer Wahl (ca. 200 Wörter, wichtig der Text muss im .txt Format vorliegen) mindestens noch einmal durch. Machen Sie weitere Durchläufe, in denen Sie die Parameter (Wortlänge, Häufigkeit) anpassen.
Ergänzen Sie eine Stoppwortliste (`stopwords.txt`) und filtern Sie sie mit `grep -v -f stopwords.txt`. **(optional)**
* Verwenden Sie zwei englischsprachige Texte aus verschiedenen Domänen (z. B. Medizin vs. Technik) und vergleichen Sie die häufigsten Begriffe. **(optional)**
* Importieren Sie die gefilterten Begriffe in Excel oder eine Terminologiedatenbank zur Weiterverarbeitung. **(optional)**
* Testen Sie den Workflow mit einem Text auf Deutsch Französisch oder Italienisch? was sin die Herausforderungen? **(optional)**


---

##### Hinweis

Diese Methode ist ein einfacher Einstieg in die maschinelle Termextraktion und dient in erster Linie dazu einige wichtige Konzepte im Hinblick auf Terminologie einzuführen bzw. aufzufrischen. Für grössere Korpora oder genauere Ergebnisse gibt es spezialisierte Tools und statistische Verfahren – dazu mehr in den nächsten Sitzungen!

```





