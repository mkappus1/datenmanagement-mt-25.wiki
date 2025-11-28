### PDF in Text umwandeln: Warum ist das so schwierig?

PDF ist ursprünglich **kein Textformat**, sondern ein Format, das beschreibt:

- **wie** eine Seite aussieht,

- **wo** Buchstaben platziert werden,

- **welche Schriftart** verwendet wird,

- welche **Abstände**, **Positionen** und **Formen** sichtbar sind.

Ein PDF ist also eher wie ein Foto einer Seite – manchmal enthalten solche PDFs zwar *echten Text*, sehr oft jedoch nur *grafische Buchstaben*, und manchmal eine Mischung aus beidem.

Für unser Datenmanagement ist das ein Problem, denn:

> **Maschinen können nur mit echtem, sauberem Text arbeiten – nicht mit grafischen Buchstaben.**

Darum brauchen wir Tools, die den Text aus einem PDF möglichst **verlustfrei** und **kontrolliert** herausziehen.

---

#### **Warum pdftotext *oft* die beste Lösung ist**

Das Kommandozeilen-Tool **pdftotext** (aus *poppler-utils*) ist für PDFs mit *echtem Text* das **zuverlässigste und sauberste Werkzeug**:

- es extrahiert die Textdaten direkt aus dem PDF

- es verändert die Kodierung nicht

- es liefert standardmässig **UTF-8**, also perfekt für die Weiterverarbeitung

- es ist schnell, stabil und kompatibel mit WSL und macOS

- es zerlegt keine Zeichen oder Umlaute

- es ist unabhängig von Layoutproblemen im PDF-Viewer

Deshalb ist **pdftotext** die beste Wahl für:

- Online-Artikel

- wissenschaftliche PDFs

- Behörden- und Firmendokumente

- PDF-Dokumente aus TYPO3, WordPress, OpenOffice, MS Word Exporten

- EU- und UNO-Dokumente

- alles, was „digital erzeugt“ wurde

---

#### pdftotext installieren

**WSL / Linux**

```bash
sudo apt install poppler-utils
```

**macOS (mit Homebrew)**

```bash
brew install poppler
```

Nach der Installation steht der Befehl **pdftotext** zur Verfügung.

---

#### pdftotext richtig verwenden**

Der einfachste Befehl:

```bash
pdftotext eingabe.pdf
```

Das erzeugt eine Datei mit dem Namen:

```
eingabe.txt
```

Der Inhalt ist **UTF-8 Text**, meist geeignet für TMX-Erstellung, PoS-Tagging, Alignment usw.

---

#### Empfehlung: `-layout` verwenden

Viele PDFs enthalten zwei- oder mehrspaltige Layouts. Ohne Parameter schreibt pdftotext das Ergebnis „in Lesereihenfolge“ – das kann bei komplexen Layouts verwirren.

Darum empfiehlt es sich oft, die Option `-layout `zu verwenden:

```bash
pdftotext -layout eingabe.pdf ausgabe.txt
```

Dieses `-layout` versucht, das visuelle Layout etwas zu erhalten:

- Spalten bleiben erkennbar

- Tabellen werden weniger zerstört

- Überschriften bleiben an ihrem Platz

⚠️ Das ist meist nicht perfekt – aber deutlich besser als die Standardausgabe.

---

#### **Was pdftotext besonders gut macht**

**Umlaute bleiben korrekt**

Die Ausgabe ist automatisch **UTF-8**, sodass weder ä/ö/ü noch Akzente verloren gehen.

 **Keine „reparierten“ Zeichen**

Anders als:

- Copy/Paste aus dem PDF-Viewer

- Adobe Reader-Export

- Word „Save as txt“

verändert pdftotext **keine** Kodierung, ersetzt keine Sonderzeichen und macht keine stillen Korrekturen.

 **Keine Formatierungsartefakte**

PDF-Viewer erzeugen oft ungewollte:

- doppelte Leerzeichen

- „versteckte“ Zeilenumbrüche

- unlesbare Unicode-Schablonen

pdftotext extrahiert den Text so sauber wie möglich.

---

#### **Wie weiss ich, ob ein PDF echten Text enthält?**

Einfacher Test:

- Öffnen im PDF-Viewer

- Versuchen, **Text zu markieren**

Wenn das Markieren klappt ist der Text echt digital und  **pdftotext funktioniert. 

Wenn man nichts markieren kann, ist der Inhalt vermutlich gescannt und man braucht man braucht **OCR** 

---

#### **Nach der Umwandlung: Text überprüfen**

Im Terminal:

```bash
file -i ausgabe.txt
```

Sollte anzeigen:

```
charset=utf-8
```

Und einmal in einem Editor ansehen (VS Code, nano, etc.):

```bash
code ausgabe.txt
```

Wenn die Sonderzeichen gut aussehen ist alles soweit richtig.

---


**Zusammenfassung:**



> **pdftotext** ist in der Regel geeignetste Tool, um echten Text aus PDFs zuverlässig in sauberes UTF-8 zu verwandeln.  
> Es ist schnell, kostenlos, plattformübergreifend und bewahrt Sonderzeichen korrekt.  
> Für gescannte PDFs braucht man zusätzlich OCR – aber für digitale PDFs ist pdftotext die sicherste Option.


