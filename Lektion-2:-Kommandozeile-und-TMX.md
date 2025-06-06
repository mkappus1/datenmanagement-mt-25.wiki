

### Inhalte der Lektion

- Einführung in TMX (möglicherweise schon bekannt)
- Tool-Übersicht
- Manipulieren von TMX-Dateien mit Hilfe der Kommandozeile
- Exkurs: Exkurs: OPUS Corpora

#### Voraussetzungen für diese Lektion:

- Eine funktionierende Linux-Umgebung, z. B.:
  - WSL auf Windows
  - Terminal auf dem Mac
  - oder ein natives Linux

#### Motivation

In diesem Block beschäftigen wir uns mit dem Bearbeiten von Dateien in der Kommandozeile mit Hilfe verschiedenster Tools. Dabei wird der Fokus auf das TMX-Datei Format gelegt, da es:

- für viele Übersetzer:innen ein bekanntes und relevantes Format ist
  
- ein Format ist, das auch beim Training und bei der Feinanpassung von NMT-Systemen nützlich sein kann
  
- ein XML-Datei basiertes Format ist, und so viele Konzepte und Prozesse auch auf andere XML-basierte Formate übertragen werden können.
  

> **Hinweis:** Viele der hier gezeigten Befehl und Prozesse sind besonders im Umgang mit grossen Dateien sinnvoll. Aus Gründen der Anschaulichkeit wird in diesem Kurs immer wieder auch mit kleineren Dateien gearbeitet für dies möglicherweise effizientere Prozesse gibt als die hier gezeigten.

### Einführung TMX

**TMX (Translation Memory eXchange)** ist ein XML-basiertes Standardformat (**Exkurs XML Einführung**), das verwendet wird, um Übersetzungsspeicher (Translation Memories, TMs) auszutauschen. Es wurde von der **LISA (Localization Industry Standards Association)** entwickelt und ermöglicht den Austausch von TMs zwischen verschiedenen Übersetzungsprogrammen und -umgebungen.

**Hauptmerkmale des TMX-Formats:**

- **Struktur:** TMX-Dateien bestehen aus einer Hierarchie von XML-Tags, wobei `<tu>` (Translation Unit) einzelne Übersetzungseinheiten darstellt. Jede Einheit enthält `<tuv>` (Translation Unit Variant) für verschiedene Sprachvarianten.
- **Interoperabilität:** Da TMX plattform- und softwareunabhängig ist, können TMs aus einem CAT-Tool (z. B. SDL Trados, MemoQ) in ein anderes importiert werden.
- **Metadaten:** TMX kann auch Metadaten wie Erstellungsdatum, Bearbeiter oder Änderungen speichern.

**Bedeutung für die Übersetzung:**

- TMX als Format für Translation Memory Inhalte erleichtert die Wiederverwendung von bereits übersetzten Inhalten über verschiedene Werkzeuge hinweg, was die Konsistenz und Effizienz erhöht.

**Bedeutung für NMT (Neural Machine Translation):**

- TMX-Dateien stellen eine wertvolle Ressource für das Training von NMT-Systemen dar, da sie grosse Mengen an Satzpaaren in mehreren Sprachen enthalten.
- Saubere, gut gepflegte TMX-Dateien können die Qualität der maschinellen Übersetzung verbessern, indem sie als paralleles Korpus dienen.
- NMT-Systeme können spezifische TMs integrieren, um Übersetzungen an kundenspezifische Terminologien und Schreibweisen anzupassen.

Hier ein kleines Beispiel für eine TMX-Datei (kann hier heruntergeladen werden):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<tmx version="1.4">
  <header creationtool="ExampleTool" creationtoolversion="1.0" segtype="sentence" o-tmf="ExampleTMF" adminlang="en-US" srclang="en" datatype="PlainText"/>
  <body>
    <tu>
      <tuv xml:lang="en">
        <seg>Hello, world!</seg>
      </tuv>
      <tuv xml:lang="de">
        <seg>Hallo, Welt!</seg>
      </tuv>
    </tu>
    <tu>
      <tuv xml:lang="en">
        <seg>How are you?</seg>
      </tuv>
      <tuv xml:lang="de">
        <seg>Wie geht es dir?</seg>
      </tuv>
    </tu>
    <tu>
      <tuv xml:lang="en">
        <seg>Thank you!</seg>
      </tuv>
      <tuv xml:lang="de">
        <seg>Danke!</seg>
      </tuv>
    </tu>
  </body>
</tmx>
```

Hier einige Fragen zur Struktur dieser TMX Datei?

- Wie werden Ausgangs- und Zielsprache in der TMX Datei nagegeben?
  
- Wie kann man den Unterschied zwischen den Tags `<tu>` und `<tuv>` beschrieben?
  

### Tool Übersicht

TMX-Dateien dienen hauptsächlich als Austauschformat und sind nicht dafür gedacht, von Menschen gelesen oder manuell verarbeitet zu werden. Die Inhalte eines Translation Memories (TM), die dann im TMX-Format exportiert werden können, kann man im jeweiligen CAT-Tool anschauen und in gewissem Mass auch bearbeiten. Es gibt ausserdem einige wenige **dedizierte TMX-Editoren**, mit denen man TMX-Dateien bearbeiten kann.

LINK LISTE TMX-EDITOREN

TMX-Dateien lassen sich aber auch mit normalen **Texteditoren** bearbeiten. Dabei empfehlen sich Editoren, die die Bearbeitung von XML unterstützen (z. B. mit Syntaxhervorhebung). Zum Beispiel ermöglichen die Texteditoren **Notepad++**, **Sublime Text** und **Visual Studio Code** das direkte Bearbeiten von XML.

Diese Werkzeuge eignen sich in der Regel nur für TMX-Dateien bis zu einer bestimmten Grösse. Bei grösseren Dateien, wie sie z.B. für NMT-Systeme benötigt werden, ist die Arbeit mit diesen Werkzeuge oft mühsam, da die Werkzeuge bei grossen Dateien nur sehr langsam reagieren.

Grössere (TMX-) Dateien lassen sich oft besser mit Kommandozeilentools zur Manipulation von Dateien bearbeite, wie sie in Linux (und ähnlichen Umgebungen) standardmässig zur Verfügung gestellt werden. Darüber hinaus gibt es spezielle Kommandozeilen-Tools, mit deren Hilfe man TMX-Dateien (bzw. XML-Dateien im allgemeinen) bearbeiten kann. Die bekanntesten sind wahrscheinlich:

- **xmllint** (Kommandozeile) – zum Prüfen und Formatieren von TMX.
  
- **xmlstarlet** – vielseitiges Tool zum Bearbeiten, Extrahieren und Transformieren von XML.
  

Darüber hinaus lassen sich TMX-Dateien auch mit Hilfe von Python-Skripten manipulieren. Dazu sollte man sogenannte Bibliotheken für die Verarbeitung von XML-Dateien (**xml.etree.ElementTree** oder **lxml**) in Python importieren. Mehr dazu später in diesem Kurs.

Gerade kleinere TMX-Dateien können im CAT-Tool, mit TMX-Editoren oder normalen Texteditoren einigermassen effizient bearbeitet werden. Bei grösseren TMX-Dateien empfiehlt es sich jedoch, direkt in der Kommandozeile oder mit (Python-)Skripten zu arbeiten.

> Hier ein kleines Quiz zum Thema TMX

### Praktische Übungen

Laden Sie die Dateien `TMX-klein.tmx` und `TMX-gross.tmx` herunter und speichern Sie sie in einem neuen Verzeichnis ab.

#### Inhalte einer TMX-Datei anzeigen lassen

Mit den Befehlen **`cat`, `more`, `less`** lassen sich Inhalte von (grossen) TMX-Dateien schnell anzeigen: Inhalte grosser TMX-Dateien schnell auf dem Bildschirm anzeigen.

> Exkurs: Die Befehle cat, more und less.
> 
> ### Der Befehl **`cat`** („concatenate“)
> 
> **Verwendung:** Zeigt den Inhalt einer Datei an oder verbindet mehrere Dateien.
> 
> **Beispiel:**
> 
> `cat datei.txt` zeigt den Inhalt der Datei *datei.txt* an.
> 
> Mit dem Befehl `cat datei1.txt datei2.txt > zusammen.txt` werden die Inhalte der Dateien datei1.txt und datei2 zusammengeführt und in eine neue Datei mit dem Namen *zusammen.txt* geschrieben. Ohne den Zusatz `> zusammen.txt `würden die Inhalte der beiden Dateien einfach am Bildschirm zusammengefügt und angezeigt.
> 
> Führen Sie die Befehle die folgenden Befehle nacheinander aus und notieren Sie die Ergebnisse (also was passiert). Gibt es Probleme mit der Nützlichkeit des Befehls `cat`?

- `cat tmx-klein1.tmx`
  
- `cat tmx-gross.tmx`
  
- `cat tmx-klein1.tmx tmx-klein2.tmx `
  
- `cat tmx-klein1.tmx tmx-klein2.tmx > tmx-neu.tmx`
  
- `cat tmx-neu.tmx`
  

##### Der Befehl **`less`**

**Verwendung:** Anzeige von Textdateien seitenweise mit der Möglichkeit zu scrollen. Praktischer als `cat` bei grossen Dateien.

`less grosse_datei.txt`

Mit den Pfeiltasten und den Tasten Bild hoch/runter kann man zur vorherigen/nächsten Seite navigieren. Mit der Taste`q` kann less beendet werden.

&rarr; Texteditoren aus dem letzen Jahr.

Der Befehl **`nano`** in Unix (inklusive Linux und WSL) startet einen einfachen, textbasierten Texteditor direkt im Terminal. Mit **`nano`** können Sie Textdateien anzeigen und bearbeiten. Es ist ein beliebter Editor, da er im Vergleich zu anderen Unix-Editoren wie **`vim`** oder **`emacs`** als sehr benutzerfreundlich gilt.

### 3. Grundlegende Nutzung von `nano`:

1. **Öffnen einer Datei**:  
  Sie können eine Datei mit `nano` öffnen, indem Sie den Befehl zusammen mit dem Dateinamen eingeben:
  
  ```bash
  nano dateiname.txt
  ```
  
  Wenn die Datei nicht existiert, wird sie automatisch erstellt.
  
2. **Bearbeiten von Dateien**:  
  Sobald die Datei geöffnet ist, können Sie den Text direkt bearbeiten. Die Navigation erfolgt über die Pfeiltasten.
  
3. **Speichern von Änderungen**:  
  Um die Änderungen zu speichern, drücken Sie **`Ctrl + O`** (das bedeutet, dass Sie gleichzeitig die **`Ctrl`**-Taste und die **`O`**-Taste drücken). Anschließend können Sie den Dateinamen bestätigen oder ändern, indem Sie die **Enter**-Taste drücken.
  
4. **Beenden des Editors**:  
  Um den Editor zu schließen, drücken Sie **`Ctrl + X`**. Falls Sie die Datei nicht gespeichert haben, fragt `nano`, ob Sie Ihre Änderungen speichern möchten.
  

### Nützliche Tastenkombinationen in `nano`:

- **`Ctrl + G`**: Hilfemenü anzeigen.
- **`Ctrl + W`**: In der Datei nach einem Textabschnitt suchen.
- **`Ctrl + K`**: Eine Zeile ausschneiden.
- **`Ctrl + U`**: Ausgeschnittenen oder kopierten Text einfügen.
- **`Ctrl + C`**: Aktuelle Cursorposition anzeigen.

### Beispiel für den Befehl:

```bash
nano /home/user/dokument.txt
```

Dies öffnet die Datei `dokument.txt` zur Bearbeitung. Wenn die Datei nicht existiert, wird sie neu erstellt.

**`nano`** ist ideal für schnelle Änderungen an Konfigurationsdateien oder zum Erstellen und Bearbeiten einfacher Textdateien in einer Unix-Umgebung.

#### Nach bestimmten Begriffen oder Tags innerhalb einer TMX-Datei suchen.

Mit Hilfe der Befehl `**grep**` oder `**findstr**` Kann man nach bestimmten Begriffen oder Tags innerhalb einer (TMX)-Datei suchen.

> **Exkurs**: Was machen die Befehle **grep** und **`findstr`**:

Zum Beispiel:

```bash
grep -i "<seg>" beispiel.tmx
```

- Wie kann man die Segmente, die einen bestimmtem Begriff enthalten in eine neue Date schreiben (also "filtern")?
  
- **`wc -l`**: Zählen, wie viele Zeilen die Datei hat – als erste Schätzung der Grösse.
  

**Hier die Befehle sort, ... aus dem letzten Jahr vorstellen

#### TMX-Dateien konvertieren oder splitten

Mit dem Befehl `split` können grosse TMX-Dateien in kleinere Portionen aufgeteilt werden, um sie für Tests oder Analysen vorzubereiten

### **`split`**

**Verwendung:** Der Befehl split teilt grosse Dateien in kleinere Stücke.

**Beispiel: **

`split -l 1000 grosse_datei.txt teil_`

Diese Anweisung teilt `grosse_datei.txt` in Dateien mit je 1000 Zeilen. Die erzeugten Dateien heissen `teil_aa`, `teil_ab`, `teil_ac`, ...

### Exkurs: OPUS Corpora

Bisher haben wir mit relativ kleinen dateien gearbeitet. Um NMT-Systeme zu trainieren, werden aber grössere parallele Korpor von ausreichender Grösse benötigt. Diese können theoretisch selbst erstellt werden (einige der dafür benötigten Methoden werden im späteren Verlauf des Kurses vorgestellt), es gibt im Internet aber auch mehrere Repositories, aus denen wir parallele Korpora für verschiedene Sprachpaare und Fachgebiete beziehen können. Ein Repository sticht dabei besonders hervor: [Opus Corpora](https://opus.nlpl.eu/). 

Rufen Sie diese Ressource auf und sehen Sie sie sich genau an. Auf der Webseite gibt es eine Suchmaschine, in die Sie die gewünschte Ausgangs- und Zielsprache eingeben können. Wenn Sie Englisch als Ausgangssprache und Deutsch als Zielsprache eingeben, werden Sie sehen, dass Ihnen ihnen viele Korpora in dieser Sprachrichtung angezeigt werden.
![Auswahl der Sprachen in OPUS](https://github.com/mkappus1/DatenmanagementMTHS24/blob/main/Woche1/Bilder/Opus1.png)

Sie sehen eine Tabelle mit grundlegenden Statistiken jedes Korpus mit der Anzahl der Segmente und der Token. 
![Liste der Korpora in OPUS](https://github.com/mkappus1/DatenmanagementMTHS24/blob/main/Woche1/Bilder/Opus2.png)
Jeder Korpusname auf der Webseite ist ein Link. Wenn Sie darauf klicken, gelangen Sie auf eine Seite, auf der die Details des angegebenen Korpus erklärt werden.

Eine Eigenschaft dieser Korpora ist, dass die Ausgangssprache des Korpus nicht unbedingt die eigentliche Originalsprache und die Zielsprache die Übersetzung sein muss. In einem englisch-deutschen Korpus kann es beispielsweise sein, dass in einem Segment Englisch das Original und Deutsch die Übersetzung ist, in einem anderen Segment kann es aber auch umgekehrt sein. Es ist sogar möglich, dass die beiden Sprachen in Wirklichkeit die Übersetzung aus einer dritten Sprache sind, die dann das Original wäre. Wenn wir uns die detaillierte Beschreibung des Korpus ansehen, können wir herausfinden, oder zumindest erahnen, ob es sich tatsächlich um die Originale handelt oder nicht.

Ein weiterer wichitger Punkt ist, dass einige der Korpora wirklich riesig sind und das Herunterladen sehr viel Zeit und Speicherplatz auf Ihrem Computer erfordert.

Laden Sie nun ein (relariv) kleines Korpus herunter, z.B. das EMEA mit etwas mehr als 1 Mio. Segmenten (laden Sie jetzt nicht das ELRC-EMEA herunter, das viel grösser ist. 
![Auswahl der Sprachen in OPUS](https://github.com/mkappus1/DatenmanagementMTHS24/blob/main/Woche1/Bilder/Opus3.png)

Sie werden sehen, dass Sie es im Moses-Format und im TMX-Format herunterladen können. 
![Formate für den Dwonload](https://github.com/mkappus1/DatenmanagementMTHS24/blob/main/Woche1/Bilder/Opus4.png)

Laden Sie beide Formate herunter, entpacken Sie die Dateien, falls nötig, und sehen Sie sie sich an, indem Sie sie in einem guten Texteditor öffnen (ich gebe Ihnen weiter unten einige Tipps, welche Texteditoren geeignet sind). Verwenden Sie **keine Korpora** mit mehr als 1 Mio. Segmenten, da der Editor sonst wahrscheinlich abstürzen wird.

##### Aufgabe: Beschreiben Sie den Aufbau des Moses Dateiformats in wenigen Worten. Wie unterscheidet sich das Format vom TMX Format?
