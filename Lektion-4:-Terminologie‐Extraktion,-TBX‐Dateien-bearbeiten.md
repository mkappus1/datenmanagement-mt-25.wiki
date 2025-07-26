Inhalt:

    Was ist ein Term? Was ist keine Terminologie?

    Warum Terminologie für MT wichtig ist:

        Konsistenz der MT-Ausgabe

        Fehlerarten bei NMT (z. B. falsche Termersetzung)

        Terminologie als Ressource beim Postediting

    Wie kommt Terminologie in ein MT-System? (Vorschau auf spätere Sitzungen)

- Was ist terminologieextraktion?
- Wie unertschiedet sich terminologe von Nicht-Terminologi in einem Morpus? mit anderen Worten, woran erkenn mant einen termkandidaten? 
---
### praktische Übung zur Terminologieextraktion mit der Kommandozeile




#### 

In dieser Übung lernen Sie, wie Sie mithilfe der Linux-/WSL-Kommandozeile einfache Termkandidaten aus einem Fachtext extrahieren können. Diese Methode nutzt Standardtools, die auf fast jedem System verfügbar sind. Ziel ist es, einen ersten Einblick in die automatische Terminologiearbeit zu erhalten – ohne zusätzliche Software oder Programmierung.

---

## 📁 Ausgangsmaterial

Du arbeitest mit einer Textdatei `fachtext.txt`, die einen kurzen Fachtext aus dem medizinischen Bereich enthält. Der Text liegt im reinen `.txt`-Format vor, ohne Formatierungen.

Beispiel:
```text
In der modernen Medizin spielt die Bildgebung eine zentrale Rolle. Verfahren wie die Magnetresonanztomographie (MRT) oder die Computertomographie (CT) ermöglichen eine präzise Diagnostik ...
````

---

## 🧪 Schritte der Terminologieextraktion

---

### 🔹 **1. Wörter extrahieren (Tokenisierung + Normalisierung)**

Wir wollen den Text in einzelne Wörter („Tokens“) zerlegen und in Kleinbuchstaben umwandeln, damit z. B. „Tumor“ und „tumor“ nicht doppelt gezählt werden.

```bash
cat fachtext.txt | tr -sc '[:alpha:]' '\n' | tr '[:upper:]' '[:lower:]' > tokens.txt
```

🔍 **Was passiert hier?**

* `tr -sc '[:alpha:]' '\n'`: trennt alle alphabetischen Wörter (z. B. entfernt Satzzeichen)
* `tr '[:upper:]' '[:lower:]'`: wandelt Grossbuchstaben in Kleinbuchstaben um
* Ergebnis: eine Datei `tokens.txt` mit einem Wort pro Zeile

---

### 🔹 **2. Frequenzliste erstellen**

Wir zählen, wie oft jedes Wort im Text vorkommt.

```bash
sort tokens.txt | uniq -c | sort -nr > termkandidaten.txt
```

🔍 **Was passiert hier?**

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

### 🔹 **3. Fachwörter herausfiltern (optional)**

Viele häufige Wörter sind keine Terme. Wir filtern Wörter mit niedriger Frequenz und/oder zu kurzer Länge heraus.

```bash
awk '$1 > 2 && length($2) > 6' termkandidaten.txt > gefiltert.txt
```

🔍 **Was passiert hier?**

* `$1 > 2`: nur Wörter mit mindestens 3 Vorkommen
* `length($2) > 6`: nur Wörter mit mehr als 6 Buchstaben (typisch für Fachbegriffe)
* Ergebnis: Datei `gefiltert.txt` – eine erste Liste potenzieller Termkandidaten

---

## 🧠 Reflexionsfragen

1. Welche der extrahierten Begriffe sind deiner Meinung nach echte Fachbegriffe?
2. Welche Begriffe wären eher Stoppwörter oder zu allgemein?
3. Welche Nachteile hat diese einfache Methode? Was müsste verbessert werden?

---

## 🧩 Weiterführende Aufgaben (optional)

* Ergänze eine Stoppwortliste (`stopwords.txt`) und filtere sie mit `grep -v -f stopwords.txt`.
* Verwende zwei Texte aus verschiedenen Domänen (z. B. Medizin vs. Technik) und vergleiche die häufigsten Begriffe.
* Importiere die gefilterten Begriffe in Excel oder eine Terminologiedatenbank zur Weiterverarbeitung.

---

## 💬 Hinweis

Diese Methode ist ein einfacher Einstieg in die maschinelle Termextraktion. Für grössere Korpora oder genauere Ergebnisse gibt es spezialisierte Tools und statistische Verfahren – dazu mehr in den nächsten Sitzungen!

```

---

Wenn du möchtest, kann ich dieses Markdown-Dokument auch direkt als Datei exportieren oder als PDF umwandeln. Sollen wir das machen?
```



