
# Was hat es mit der Zeichenkodierung auf sich – und warum ist das wichtig?

Wenn wir mehrsprachige Textdateien verarbeiten, begegnen wir immer wieder dem Begriff **Zeichenkodierung** (engl.: *character encoding*).

Die Zeichenkodierung legt fest, **wie Buchstaben, Zahlen und Sonderzeichen intern gespeichert werden** – als Zahlen im Computer.  
Typische Kodierungen sind:

- **UTF-8** → moderner Standard, unterstützt *alle* Sprachen

- **ISO-8859-1** → älter, nur für westeuropäische Sprachen

- **Windows-1252** → Windows-Variante, ähnlich wie ISO-8859-1

- **UTF-16** → u. a. bei Windows oder manchen XML-Tools

Probleme entstehen, wenn:

- eine Datei in einer Kodierung gespeichert ist,

- aber ein Tool sie in einer **anderen Kodierung** ausliest.

Das führt zu den typischen „kaputten Sonderzeichen“:

- `Ã¤` statt `ä`

- `Ã–` statt `Ö`

- `â€“` statt `–`

- `�` (schwarzer Diamant mit Fragezeichen)



Daher arbeiten wir nach Möglichkeit konsequent mit UTF-8. Wenn eine Datei nicht UTF-8 ist, wandeln wir sie um.

---

### Wie stellt man fest, in welcher Kodierung eine Datei vorliegt?

Es gibt zwei einfache Methoden (Befehle):

- `file -I` (auf dem Mac)` file -i `(in WSL)

- `nkf -g` (optional)

## **1.1. Methode A: `file -I`**

Der Befehl 'file'  ist WSL und auf dem Mac standardmässig verfügbar. Er ** zeigt an, in welcher Kodierung eine Datei gespeichert ist, aber der Parameter unterscheidet sich je nach System: Unter **WSL/Linux** heisst er `-i`, unter **macOS** dagegen `-I`. Beide Varianten liefern eine Ausgabe wie `charset=utf-8`, anhand derer man sofort erkennt, ob die Datei korrekt codiert ist.

> **file** ist ein [Unix-Programm](https://de.wikipedia.org/wiki/Unix-Kommando "Unix-Kommando") zum Auslesen des Unix-Dateityps, des [Dateiformats](https://de.wikipedia.org/wiki/Dateiformat "Dateiformat") oder des [MIME-Typs](https://de.wikipedia.org/wiki/Internet_Media_Type "Internet Media Type") einer [Datei](https://de.wikipedia.org/wiki/Datei "Datei") sowie anderer Informationen über selbige. Dabei kann *file* lediglich jene Dateiformate und MIME-Typen korrekt ausgeben, die dem zugrundeliegenden Betriebssystem bekannt sind [Wikipedia]([file – Wikipedia](https://de.wikipedia.org/wiki/File))

Allerdings

**Beispiel:**

```bash
file -I encoding-test.txt
```

`file -i encoding-text.txt `

Typische Ausgabe:

```
encoding-test.txt: text/plain; charset=utf-8
```

oder:

```
encoding-test.txt: text/plain; charset=iso-8859-1
```

oder:

```
encoding-test.txt: text/xml; charset=utf-8
```

<img width="812" height="64" alt="image" src="https://github.com/user-attachments/assets/2a765aba-4484-4102-bd61-53c911601fe4" />


### **Wichtig:**

- Wenn ale Ergebnis `charset=utf-8` angezeigt wird ist im Prinzip alles in Ordnung

- Wenn **irgendetwas anderes** dort steht sollte die Datei umgewandelt werden

---

#### **1.2 Methode B optionale Alternative: `nkf -g`** (nur wenn installiert)

Installation:

**WSL:**

```bash
sudo apt install nkf
```

**macOS:**

```bash
brew install nkf
```

Verwendung:

```bash
nkf -g encoding-test.txt
```

Ausgabe ist sehr kurz:

```
UTF-8
```

oder:

```
ISO-8859-1
```

oder z. B.:

```
ASCII
```

---

### **2. Wie wandle ich eine Datei in UTF-8 um?**

Dafür nutzt man das Kommando **`iconv`**.  
Es ist fast überall bereits installiert.

Grundform:

```bash
iconv -f <alte-kodierung> -t utf-8 input.txt -o output.txt
```

---

## **2.1 Beispiel: Datei von ISO-8859-1 zu UTF-8 konvertieren**

Viele alte Webseiten, PDFs oder Tools produzieren ISO-8859-1.

```bash
iconv -f iso-8859-1 -t utf-8 alteDatei.txt -o neueDatei-utf8.txt
```

**Prüfen, ob es funktioniert hat:**

```bash
file -I neueDatei-utf8.txt
```

Der Befehl sollte folgendes Ergebnis zeigen:

```
charset=utf-8
```

**Beispiel**
Hier ein anderes Beispiel wie die Befehle und die Outputs aussehen könnten.

Die Datei _encoding-falsch.txt_ wird im Texteditor folgendermassen angezeigt:

<img width="806" height="213" alt="image" src="https://github.com/user-attachments/assets/44f97259-b578-48f5-87ac-8d6262c06bec" />

Mit dem Befehl `file -i encoding-falsch.txt`wird festgestellt, dass die Datei in *iso-8859-1* und nicht in *UTF-8* codiert ist. 

Mit dem Befehl `iconv -f iso-8859-1 -t utf-8 encoding-falsch.txt -o encoding-utf8.txt`wird einen neue Datei _encoding-utf8.txt_ mit der hoffentlich richtigen UTF-8 Codierung erzeugt.

Der Befehl  `file -i encoding-utf8.txt`zeigt _UTF-8_ als neue Codierung an.

<img width="802" height="129" alt="image" src="https://github.com/user-attachments/assets/4cd9e889-723b-4182-ac9e-5fcf548588f0" />

Die neue Datei _encoding-utf8.txt _ sieht im Editor dann folgendermassen aus:

<img width="803" height="257" alt="image" src="https://github.com/user-attachments/assets/6c0f5655-9480-4a21-851e-58467343394a" />

## **2.2 Beispiel: Windows-1252 → UTF-8**

Dies ist häufig bei Dateien, die aus Word kopiert wurden.

```bash
iconv -f windows-1252 -t utf-8 input.txt -o output.txt
```

---

## **2.3 Wenn man die alte Kodierung NICHT sicher kennt**

Vorgehen:

1. `file -I` ausführen

2. wenn unklar → testen:

```bash
iconv -f iso-8859-1 -t utf-8 input.txt > /dev/null
```

Wenn **kein Fehler** → korrekt.  
Wenn Fehlermeldung → andere Kodierung testen:

```bash
iconv -f windows-1252 -t utf-8 input.txt > /dev/null
```

---

### 3. TMX-Dateien: Spezialfall Encoding-Header

TMX-Dateien sind XML-Dateien.  
Sie enthalten selbst einen Kodierungshinweis:

```xml
<?xml version="1.0" encoding="UTF-8"?>
```

Wenn dort **nicht** UTF-8 steht, aber die Datei UTF-8 ist, kommt es zu Fehlern in:

- PoS-Tagging

- MT-Tools

- Alignment

- TMX-Viewern

---

#### 3.1 Header reparieren

Wenn der Header z. B. so aussieht:

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
```

dann kann man ihn mit `sed` korrigieren:

```bash
sed -i 's/ISO-8859-1/UTF-8/' datei.tmx
```

Oder, wenn er Windows-1252 behauptet:

```bash
sed -i 's/Windows-1252/UTF-8/' datei.tmx
```

---

#### 3.2 TMX + Inhalt konvertieren

Wenn die Datei tatsächlich NICHT UTF-8 ist, dann:

```bash
iconv -f iso-8859-1 -t utf-8 input.tmx -o output.tmx
```

Danach Header anpassen:

```bash
sed -i 's/ISO-8859-1/UTF-8/' output.tmx
```

---

### 4. Kontrolle nach der Umwandlung

#### 4.1 Datei-Inhalt im Terminal anzeigen

```bash
cat output.txt
```

Wenn Umlaute/Sonderzeichen **korrekt** erscheinen → gut.

---

#### 4.2  Grafischen Editor verwenden

Öffnen Sie die Datei in einem geeigneten Editor direkt in der grafischen Windows oder Mac Oberfläche (wie `notepad++`, `VS code,` ...)

Unten rechts zeigten die meisten Editoren die Kodierung an: 

<img width="803" height="311" alt="image" src="https://github.com/user-attachments/assets/d4e0bb5b-c35b-4f1c-8d3e-138026c8b32e" />
→ **UTF-8**



### 5. Zusammenfassung



#### **Kodierung prüfen:**

```bash
file -I datei.txt 
```

```
file -i datei.txt
```



#### **Umwandeln nach UTF-8:**

```bash
iconv -f iso-8859-1 -t utf-8 input.txt -o output.txt
```

#### **TMX-Header reparieren:**

```bash
sed -i 's/ISO-8859-1/UTF-8/' datei.tmx
```

#### **Kontrolle:**

```bash
file -I output.txt
```

oder in einem Editor öffnen.


