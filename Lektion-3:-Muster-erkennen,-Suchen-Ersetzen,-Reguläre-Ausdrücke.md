## Lektion 3: Muster erkennen, Suchen Ersetzen, Reguläre Ausdrücke

- Warum werden reguläre Ausdrücke benötigt? 
- Was ist ein regulärer Ausdruck?
- Werkzeuge für reguläre Ausdrücke
- Praktische Anwendungen

---
### 3.1 Warum werden reguläre Ausdrücke benötigt? 

Manuell Änderungen in grosse Dateien vorzunehmen, kann aus verschiedenen Gründen sehr aufwändig sein. Computer und digitale Tools sind in der Regel sehr gut darin, in grossen Datenmengen vordefinierte Muster zu finden und diese dann gegebenenfalls entsprechend anzupassen. Sowohl bei der Vorbereitung von (mehrsprachigen) Daten für das Training von NMT-Systemen aber auch beim Bereinigen von vorliegenden Sprachressourcen gibt es immer wieder Änderungen

- die sich einigermassen gut formalisieren lassen 
- die auf viele Elemente in den Daten angewendet werden sollen

In dieser Lektion werden sogenannte _reguläre Ausdrücke_ vorgestellt, die bei solchen Änderungen sehr hilfreich sein können.

#### Warum nicht nur Suchen/Ersetzen?

In vielen Software Anwendungen findet man eine klassische "Suchen/Ersetzen" Funktion, die eine vorgegebene Zeichenkette durch eine andere ersetzt. Warum benötigen wir über diese "Suchen/Ersetzen" Funktionalität hinaus noch andere Werkzeuge für die Manipulation von Texten? 

Gerade im **Datenmanagement für die MT (Maschinelle Übersetzung)** gibt es viele praxisnahe Szenarien, in denen ein simples „Suchen/Ersetzen“ nicht ausreicht und man **reguläre Ausdrücke (kurz RegEx)** braucht.

Hier einige typische Beispiele aus dem Bereich **Textverarbeitung, Translation Memories, Korpora-Bereinigung und Preprocessing**, bei denen RegEx viel mehr Flexibilität bietet als einfache Suchen-Ersetzen-Operationen. 

### 3.2 Was ist ein regulärer Ausdruck?

Was macht reguläre Ausdrücke regulär
> Reguläre Ausdrücke heissen so, weil sie ursprünglich aus der **mathematischen Beschreibung regulärer Sprachen** stammen – also aus der **formalen Sprachtheorie**. Heute sind sie ein praktisches Werkzeug zur **Mustersuche in Texten**, mit Wurzeln in der Mathematik.

> The name "regular expression" originates from the mathematical concept of [regular languages](https://en.wikipedia.org/wiki/Regular_language), which were first studied by mathematicians in the field of [formal language theory](https://en.wikipedia.org/wiki/Formal_language). Regular expressions are a way to describe and match patterns in strings of characters, hence the name "regular" expressions.
> [Introduction and History of Regular Expression - DEV Community](https://dev.to/tbhaxor/motivation-for-inventing-regular-expression-1kib)

#### **Anschauliche Erklärung**
 
Ein regulärer Ausdruck ist ein Suchmuster für Text – ein bisschen wie eine „intelligente Suchfunktion“.

Ein **regulärer Ausdruck** (engl. _regular expression_, kurz **Regex**) ist ein **Muster**, mit dem man Text durchsuchen, analysieren oder verändern kann.

Stellen Sie sich vor, Sie möchten in einem grossen Text:

- alle Telefonnummern finden
- alle Wörter zählen, die mit „ver“ beginnen
- alle E-Mail-Adressen extrahieren

Das geht mit regulären Ausdrücken – **intelligenten Suchmustern**, die weit mehr können als „Strg+F“.

**Beispiel:**

- Suchen Sie alle Wörter, die mit "ver" beginnen: `\bver\w+`
- Finden Sie alle Zahlen: `\d+`

Hier eine Tabelle mit einigen Beispielen. In der Spalte _Ziel_ finden Sie die Fragestellung für das wonach gesucht werden soll (in natürlicher Sprache ausgedrückt). Unter _Suchwort_ finden Sie Beispiele dafür, was gefunden werden soll. Und in der Spalte _regulärer Ausdruck_ sehen Sie, wie dieser Suchausdruck in der Regex Notation aussehen kann (es gibt oft mehrere Reguläre ausrücke, die die gleichen Muster finden.

| **Ziel**                        | **Suchwort**     | **Regulärer Ausdruck** |
| ------------------------------- | ---------------- | ---------------------- |
| Alle Wörter mit „ver“ am Anfang | `ver`            | `\bver\w+`             |
| Alle Zahlen im Text             | `123` (Beispiel) | `\d+`                  |
| E-Mail-Adressen finden          | `info@domain.de` | `\w+@\w+\.\w+`         |
| Wörter mit genau 5 Buchstaben   | —                | `\b\w{5}\b`            |
| Alle Satzzeichen                | —                | `[                     |


> **Hinweis:** Ein regulärer Ausdruck ist **kein konkreter Text**, sondern eine **Beschreibung von möglichen Texten**.

---

#### **Einige wichtige Bausteine regulärer Ausdrücke**

| Symbol  | Bedeutung                                    | Beispiel                       |
| ------- | -------------------------------------------- | ------------------------------ |
| `\b`    | Wortgrenze                                   | `\bver\w+`                     |
| `\w`    | Beliebiger Buchstabe oder Ziffer (alphanum.) | `\w+`                          |
| `\d`    | Beliebige Ziffer (digit)                     | `\d+`                          |
| `+`     | „einmal oder mehr“                           | `\d+` = eine oder mehr Ziffern |
| `{5}`   | Genau 5 Wiederholungen                       | `\w{5}`                        |
| `[...]` | Eine Auswahl von Zeichen                     | `[aeiou]` = ein Vokal          |

---


💡 **Aufgabe (Live oder Hausaufgabe):**

> Was findet der folgende reguläre Ausdruck?  
> `\b[A-Z][a-z]+`

🔍 **Tipp:** Beginnt mit einem Grossbuchstaben, gefolgt von Kleinbuchstaben – also z. B. Eigennamen oder Nomen!

---
### 3.3 Reguläre Ausdrücke testen – Tools wie [regex101.com](https://regex101.com)

#### Lernziele diesers Abschnitts Einheit. Sie sollten:

* einfache bis mittelschwere Regex-Ausdrücke formulieren können,
* typische Fehler (z. B. Greedy vs. Lazy Matching) erkennen,
* Regex interaktiv testen, analysieren und debuggen,
* Tools wie **regex101.com** und **regexr.com** souverän nutzen.

---
Wenn Sie mit regulären Ausdrücken (Regex) arbeiten – etwa um bestimmte Textmuster zu finden, Daten zu extrahieren oder Inhalte in Übersetzungsdateien zu überprüfen –, empfiehlt es sich, Ihre Ausdrücke zunächst in einem spezialisierten Testwerkzeug auszuprobieren. Tools wie _[Regex101](https://regex101.com/)_ und _[RegExr](https://regexr.com/)_ bieten eine interaktive Umgebung, in der Sie reguläre Ausdrücke schreiben, testen und schrittweise analysieren können.

Solche Tools bestehen in der Regel aus mehreren Komponenten:

* Regex-Eingabefeld: Hier geben Sie den regulären Ausdruck ein, den Sie testen möchten.
* Testtext-Bereich: Dort fügen Sie einen Beispieltext ein, an dem der Ausdruck überprüft wird.
* Match-Anzeige: Die Tools heben alle Treffer (farblich) hervor, damit Sie die Wirkung Ihres Ausdrucks sofort sehen.
* Erklärung oder Analyse: Eine Beschreibung zeigt Ihnen, wie der Ausdruck aufgebaut ist, welche Gruppen erkannt werden und ob Syntaxfehler vorliegen.
* Hilfsfunktionen: Integrierte Cheatsheets, Syntaxhilfen oder Community-Beispiele unterstützen Sie beim Lernen und Anwenden.

Ob Sie einfache Begriffe suchen, Daten extrahieren oder strukturierten Text analysieren möchten – mit diesen Tools können Sie Ihre regulären Ausdrücke gezielt entwickeln und verbessern, bevor Sie sie in einem grösseren Projekt oder in einem CAT-Tool einsetzen.

Hier ein kleines Anwendungsbeispiel.

* Aufgabe: Finde alle `<tu>`-Elemente in einem TMX-Schnipsel
* Kann der vorgeschlagene Regex: `<tu\b[^>]*>.*?</tu>` das leisten?
* Unten sehen Sie, wie das in den beidne Toosl jeweels aussieht. 



#### Regex101 (https://regex101.com)

Regex101 ist ein Online-Tool zur Entwicklung, Analyse und Fehlersuche von regulären Ausdrücken. Es unterstützt verschiedene Regex-Dialekte, darunter Python, JavaScript, PHP und PCRE – das lässt sich oben im Dropdown-Menü auswählen. Besonders hilfreich ist die automatische Erklärung jedes Teils des Ausdrucks, die direkt unter dem Eingabefeld angezeigt wird. Zusätzlich zeigt Regex101 an:
* ob ein Ausdruck gültig ist
* wo Fehler liegen
* welche Gruppen gematcht wurden.

Es gibt auch eine praktische Funktion zur Erstellung von Testfällen und ein „Explain Mode“, um komplexe Muster besser zu verstehen. Die Oberfläche ist technisch, aber sehr präzise und für tiefergehendes Arbeiten mit Regex sehr gut geeignet.

<img width="1269" height="808" alt="grafik" src="https://github.com/user-attachments/assets/fca3db7b-dbfd-4d7b-8d15-e971300632db" />

#### RegExr (https://regexr.com)

RegExr ist ein visuell orientiertes Lern- und Testtool für reguläre Ausdrücke, das sich besonders für Einsteiger:innen eignet. Die Oberfläche ist intuitiv aufgebaut und zeigt Matches im Testtext farblich hervorgehoben an. Praktisch ist die integrierte Live-Erklärung für jedes verwendete Symbol sowie ein interaktives Regex-Cheatsheet mit Beispielen. RegExr eignet sich gut für schnelle Experimente und einfache Muster, z. B. für Suchfunktionen oder Texterkennung. Man kann eigene Beispiele speichern oder öffentliche Regex-Snippets durchsuchen. Im Vergleich zu Regex101 ist RegExr etwas spielerischer und zugänglicher, dafür aber weniger technisch detailliert.

<img width="1266" height="694" alt="grafik" src="https://github.com/user-attachments/assets/f69c3f6c-36ff-4b22-99e3-bcd2cba64e7f" />

---

### 3.4 Ersten Praktische Übungen: Reguläre Ausdrücke mit RegExr oder Regex101

Nachdem Sie RegExr und Regex101 kennengelernt haben, sollen Sie nun selbst einige Muster ausprobieren.  
Laden Sie dazu die Datei **regex_test.txt** aus dem Kursmaterial herunter und öffnen Sie eine der beiden Webseiten:

- [RegExr](https://regexr.com/)  
- [Regex101](https://regex101.com/)  

Kopieren Sie den Text aus der Datei https://raw.githubusercontent.com/mkappus1/datenmanagement-mt-25/refs/heads/main/Lektion%203/Lektion3_regex_test1.txt in das grosse Eingabefeld.  
Im oberen Bereich können Sie nun Ihre regulären Ausdrücke eingeben und sehen sofort die Treffer im Text.

---

#### Aufgabe 1: Wörter mit „ver“ am Anfang

- Markieren Sie alle Wörter, die mit **ver…** beginnen.  
- Welche unterschiedlichen Formen finden Sie?  


#### Aufgabe 2: Alle Zahlen im Text

- Finden Sie alle **Zahlen** (z. B. 123, 007, 2024).  
- Beachten Sie: Auch die Ziffern in 3.1415 werden markiert – warum?  

#### Aufgabe 3: E-Mail-Adressen
- Finden Sie alle **E-Mail-Adressen**.  
- Welche „falschen“ Adressen im Text werden trotzdem erkannt?  
- Überlegen Sie, wie man das Muster verbessern könnte.

#### Aufgabe 4: Wörter mit genau 5 Buchstaben

- Finden Sie alle Wörter mit **genau fünf Buchstaben**.  
- Welche typischen Beispiele liefert die Datei? 

#### Aufgabe 5: Satzzeichen
- Markieren Sie alle **Satzzeichen** im Text.  
- Probieren Sie, ob die `[:punct:]`-Schreibweise in beiden Tools gleich funktioniert.  
 

---

### 3.5 Praktische Übungen mit TMX Dateien


| Aufgabe                                              | Beschreibung                                                                                         |
| ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| 1. Zahlen extrahieren                                | Finde alle Zahlen in einem Text (`\d+`)                                                              |
| 2. E-Mail-Adressen                                   | Erkenne E-Mail-Adressen im Format `name@domain.tld`                                                  |
| 3. Glossarzeilen                                     | Markiere Zeilen wie `Begriff – Definition`                                                           |
| 4. TMX-Elemente                                      | Extrahiere alle Inhalte zwischen `<seg>` und `</seg>`                                                |
| 5. Doppelte Wörter                                   | Finde Wiederholungen wie „sehr sehr gut“                                                             |
| 6. Nicht schliessende Tags                           | Test: finde `<tu>` ohne entsprechendes `</tu>`                                                       |


---



---

## Materialien & Links

* [https://regex101.com/](https://regex101.com) (sehr technisch, dafür mit Explain-Feature)
* [https://regexr.com/](https://regexr.com) (visueller, besser für Einsteiger\:innen)
* Regex-Cheatsheet: [https://www.debuggex.com/cheatsheet/regex/python](https://www.debuggex.com/cheatsheet/regex/python)

---


### **Nächste Schritte (Vorschau):**
- Reguläre Ausdrücke in Python oder anderen Tools anwenden (z. B. Notepad++, grep, Excel, o. Ä.)
- Häufige Muster in der Textverarbeitung (z. B. Daten extrahieren, Texte bereinigen)

