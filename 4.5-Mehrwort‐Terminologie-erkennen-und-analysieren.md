##  Mehrwort-Terminologie erkennen und analysieren (optional)


In dieser Übung lernen Sie:

- wie Sie **Mehrwortausdrücke (Bigrams, Trigrams)** automatisch aus einem Text erzeugen können
- wie Sie mit einfachen Befehlen der Kommandozeile **potenzielle Terminologiekandidaten** finden
- und wie Sie die Ergebnisse interpretieren können.

---

## 🪶 Ausgangstext (englisch)

Erstellen Sie eine Datei mit dem Namen `text.txt` und kopieren Sie folgenden Text hinein:

```
The company has implemented an environmental management system based on ISO 14001. 
This system focuses on reducing greenhouse gas emissions, improving energy efficiency, 
and ensuring sustainable production processes. 
Effective waste management and renewable energy use are essential parts of the strategy. 
In addition, the organization promotes continuous improvement in its environmental performance 
through regular monitoring and internal audits. 
Employees receive training on sustainability practices, 
and suppliers are encouraged to follow the same environmental standards. 
By integrating environmental protection into all stages of production and logistics, 
the company aims to reduce its ecological footprint and strengthen its corporate responsibility. 
Long-term goals include achieving carbon neutrality and developing innovative solutions 
for clean energy and resource efficiency.
```

---



### 1. Schritt:  Text vorbereiten (Tokenisierung)

Ziel: **Den Text in einzelne Wörter zerlegen**, damit jedes Wort in einer eigenen Zeile steht.  
Das erleichtert die spätere Kombination. Siese Vorgehen kenn Sie schon aus dem Abschnitt [4.3. Automatische Termkandidaten‐Extraktion mit der Kommandozeile](https://github.com/mkappus1/datenmanagement-mt-25/wiki/4.3-Automatische-Termkandidaten%E2%80%90Extraktion-mit-der-Kommandozeile). Hier können sie den mit der _pipe_ kombinierten Befehl verwenden, der direkt mehrere Schritte nacheinander ausführt. 

**Befehl:**

```bash
tr -sc '[:alpha:]' '\n' < text.txt | tr '[:upper:]' '[:lower:]' > tokens.txt
```

**Erläuterung:**

- `tr -sc '[:alpha:]' '\n'` ersetzt alles, was **kein Buchstabe** ist (Satzzeichen, Leerzeichen etc.), durch einen Zeilenumbruch.  
  → Ergebnis: Ein Wort pro Zeile.
- `tr '[:upper:]' '[:lower:]'` wandelt alles in Kleinbuchstaben um.
- Die Ausgabe wird in `tokens.txt` gespeichert.

**Überprüfen Sie das Ergebnis:**

```bash
more tokens.txt
```

Beispielausgabe:

```
the
company
has
implemented
an
environmental
management
system
based
on
```

---

### Bigrams erzeugen (zwei aufeinanderfolgende Wörter)

Nun wollen wir **Wortpaare** bilden – also Kombinationen aus zwei aufeinanderfolgenden Wörtern (z. B. *environmental management*, *management system*).

**Befehl:**

```bash
awk 'NR>1{print prev, $1} {prev=$1}' tokens.txt | sort | uniq -c | sort -nr > bigrams.txt
```

**Schritt-für-Schritt-Erklärung:**

- `awk 'NR>1{print prev, $1} {prev=$1}' tokens.txt`  
  liest jede Zeile (jedes Wort) und gibt jeweils das **vorherige** (`prev`) und das **aktuelle** (`$1`) Wort aus.  
  → Dadurch entstehen Kombinationen wie „environmental management“, „management system“, usw.
- `sort` sortiert die Kombinationen alphabetisch.
- `uniq -c` zählt, wie oft jede Kombination vorkommt.
- `sort -nr` sortiert die Ergebnisse nach Häufigkeit (häufigste Kombinationen zuerst).
- `> bigrams.txt` schreibt die Ausgabe in eine neue Datei.

**Ergebnis prüfen:**

```bash
head bigrams.txt
```

Beispiel:

```
2 renewable energy
2 energy efficiency
1 environmental management
1 waste management
1 management system
```

---

### Trigrams erzeugen (drei aufeinanderfolgende Wörter)

Um längere Ausdrücke zu finden (z. B. *environmental management system*), erstellen Sie **Dreierkombinationen**.

**Befehl:**

```bash
awk 'NR>2{print preprev, prev, $1} {preprev=prev; prev=$1}' tokens.txt | sort | uniq -c | sort -nr > trigrams.txt
```

**Erläuterung:**

- Das Skript merkt sich die letzten zwei Wörter (`preprev` und `prev`) und kombiniert sie mit dem aktuellen.
- Das Prinzip ist dasselbe wie bei den Bigrams.

**Ergebnis prüfen:**

```bash
head trigrams.txt
```

Beispiel:

```
1 environmental management system
1 renewable energy use
1 waste management and
1 energy efficiency and
```

---

### Mehrwortkandidaten filtern

Nun haben Sie alle möglichen Kombinationen.  
Um die **relevanten Terminologiekandidaten** zu isolieren, können Sie nach inhaltlich interessanten Begriffen suchen – z. B. solche, die auf *energy*, *management* oder *system* enden.

**Beispiele:**

```bash
grep "management" bigrams.txt
grep "energy" bigrams.txt
grep "system" trigrams.txt
```

Oder, um nur häufiger vorkommende Kombinationen zu behalten:

```bash
awk '$1 > 1 {print $0}' bigrams.txt > frequent_bigrams.txt
```

---

### Ergebnisse interpretieren

Öffnen Sie die Datei `bigrams.txt` oder `trigrams.txt` und diskutieren Sie:

1. Welche Mehrwortausdrücke sind **inhaltlich relevant** (z. B. *renewable energy*, *environmental management*)?
2. Welche Kombinationen sind **zufällig** (z. B. *based on*, *of the*)?
3. Welche der relevanten Ausdrücke könnten **Terminologiekandidaten** sein?
4. Woran erkennt man, dass ein Ausdruck eher **fachsprachlich** ist?

---

## 💬 Erweiterung: Stoppwörter entfernen

Häufige Funktionswörter wie *the*, *of*, *and*, *on* stören die Analyse.  
Erstellen Sie eine einfache **Stoppliste** (z. B. `stopwords.txt`) und entfernen Sie diese Wörter vor der Kombination:

```bash
grep -vwF -f stopwords.txt tokens.txt > tokens_clean.txt
```

Dann wiederholen Sie die Schritte 2 und 3 mit `tokens_clean.txt`.

---

## 🧠 Reflexion

Nach der Übung sollten Sie:

- verstehen, wie sich **n-Gramme** (Wortfolgen) mit einfachen Tools erzeugen lassen,
- erkennen, dass **Fachterminologie oft mehrteilig** ist,
- und eine Vorstellung entwickeln, wie diese Methode in der **Terminologieextraktion** oder **Korpusarbeit** eingesetzt werden kann.

