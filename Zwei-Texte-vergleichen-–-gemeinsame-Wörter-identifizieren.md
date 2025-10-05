# Zwei Texte vergleichen – gemeinsame Wörter identifizieren

In dieser Übung lernen Sie, mit einfachen Kommandozeilenbefehlen zwei Texte systematisch zu vergleichen.  
Ziel ist es, **gemeinsame Wörter** zu identifizieren und dadurch zu verstehen, wie sich Fachsprache von Allgemeinsprache unterscheidet.

Am Beispiel zweier Texte (ein Allgemeintext und ein Fachtext) üben Sie:

- Textaufbereitung und Tokenisierung mit `tr`, `sort` und `uniq`
- den Vergleich zweier Wortlisten mit `comm`
- einfache linguistische Interpretation der Ergebnisse

---

## Materialien

Sie benötigen zwei Textdateien:

1. **allgemein.txt**
  
  ```
In recent years, awareness of environmental issues has increased significantly. More and more people are trying to make their everyday lives more sustainable, for example by avoiding plastic, using public transport, or consuming regional products. Companies are also increasingly focusing on environmentally friendly production processes and renewable energy sources. Nevertheless, climate change remains one of the greatest challenges of our time, which can only be overcome through collective action.
  ```
  
2. **fachtext1.txt**
  
  ```
  Das betriebliche Umweltmanagement befasst sich mit der systematischen Planung, Umsetzung und Kontrolle von Massnahmen zum Schutz der Umwelt. Ein zentrales Ziel ist die Reduktion von Emissionen und Abfällen durch effizientere Produktionsprozesse und den Einsatz erneuerbarer Energien. Umweltmanagementsysteme wie ISO 14001 helfen Unternehmen, Nachhaltigkeit strategisch zu verankern und gesetzliche Anforderungen einzuhalten. Dabei spielt auch die Kommunikation mit Stakeholdern eine wichtige Rolle, um Transparenz und Glaubwürdigkeit zu sichern.
  ```
  

Speichern Sie beide Texte in je einer Textdatei an einem Spiechrto, wo Sie sie wiederfinden 😃 

---

## Arbeitsschritte

### Texte vorbereiten und Tokenlisten erstellen

Zuerst wandeln Sie die Texte in Listen einzelner Wörter um, wie Sie das . Dabei sollen Gross- und Kleinschreibung vereinheitlicht werden.

```bash
tr -sc '[:alpha:]' '\n' < allgemein.txt | tr '[:upper:]' '[:lower:]' | sort -u > allgemein_tokens.txt
tr -sc '[:alpha:]' '\n' < fachtext.txt | tr '[:upper:]' '[:lower:]' | sort -u > fach_tokens.txt
```

**Erläuterung:**

- `tr -sc '[:alpha:]' '\n'` trennt den Text in Wörter (ein Wort pro Zeile).
- `tr '[:upper:]' '[:lower:]'` wandelt alle Buchstaben in Kleinbuchstaben um.
- `sort -u` sortiert alphabetisch und entfernt doppelte Einträge.

Ergebnis: zwei saubere Wortlisten (`allgemein_tokens.txt` und `fach_tokens.txt`).

---

### Gemeinsame Wörter identifizieren

Jetzt vergleichen Sie die beiden Wortlisten miteinander und speichern die **Schnittmenge** (also Wörter, die in beiden vorkommen).

```bash
comm -12 allgemein_tokens.txt fach_tokens.txt > gemeinsame_woerter.txt
```

**Erläuterung:**

- `comm` vergleicht zwei sortierte Dateien zeilenweise.
- Die Option `-12` blendet Einträge ein, die nur in einer der beiden Dateien vorkommen.
- Das Ergebnis enthält ausschliesslich Wörter, die **in beiden Texten vorkommen**.

---

### 3️⃣ Ergebnis analysieren

Öffnen Sie die Datei `gemeinsame_woerter.txt`:

```bash
cat gemeinsame_woerter.txt
```

Beantworten Sie folgende Fragen:

1. Welche Wörter kommen in beiden Texten vor?
2. Welche davon sind eher **fachsprachlich**, welche **allgemeinspachlich**?
3. Welche thematischen Schwerpunkte lassen sich erkennen (z. B. Umwelt, Energie, Produktion)?
4. Gibt es Wörter, die in beiden Kontexten vorkommen, aber **unterschiedlich verwendet** werden könnten?

---

### 4️⃣ (Optional) Häufigkeiten zählen

Wenn Sie zusätzlich die Häufigkeit einzelner Wörter in den Originaltexten untersuchen möchten, können Sie wie folgt vorgehen:

```bash
tr -sc '[:alpha:]' '\n' < allgemein.txt | tr '[:upper:]' '[:lower:]' | sort | uniq -c > allgemein_freq.txt
tr -sc '[:alpha:]' '\n' < fachtext.txt | tr '[:upper:]' '[:lower:]' | sort | uniq -c > fach_freq.txt
```

- `uniq -c` zählt, wie oft jedes Wort vorkommt.
- Sie können dann mit `grep` gezielt prüfen, wie oft ein gemeinsames Wort jeweils auftritt:
  
  ```bash
  grep "unternehmen" allgemein_freq.txt
  grep "unternehmen" fach_freq.txt
  ```
  

---

## Interpretation und Reflexion

**Aufgabe zur Diskussion:**

- Welche Arten von Wörtern sind in beiden Texten gleich?
- Welche Wörter fehlen im Fachtext oder im Allgemeintext – und warum?
- Was sagt das über **Fachkommunikation** und **Begriffssysteme** aus?
- Welche Wörter könnten als **Terminologiekandidaten** gelten?

---

## Erweiterungsideen

- Vergleichen Sie einen weiteren Fachtext aus einem anderen Themenbereich (z. B. Medizin, Informatik).
- Visualisieren Sie die Schnittmenge z. B. als Wortwolke oder Venn-Diagramm (Python, R, oder Online-Tools).
- Erstellen Sie mit `diff` oder `comm -3` eine Liste der Wörter, die **nur** im Fachtext vorkommen.
- Diskutieren Sie, welche dieser Fachbegriffe in Übersetzungen besondere Aufmerksamkeit erfordern.

---

## Lernreflexion

Am Ende der Übung sollten Sie:

- die Funktionsweise grundlegender UNIX-Textbefehle verstanden haben,
- den Unterschied zwischen allgemeinen und fachsprachlichen Wortschätzen erkennen,
- einfache Textvergleiche als Vorbereitung für **Terminologieextraktion** oder **Korpusanalysen** durchführen können.

