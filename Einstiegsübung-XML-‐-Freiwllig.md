


# Übung: XML-Bearbeitung und -Analyse in der Kommandozeile

**Ziel:** Sie lernen, wie man eine XML-Datei in der Kommandozeile erstellt, bearbeitet, validiert, formatiert und analysiert.

---

##  Vorbereitung

### Voraussetzungen:
* Betriebssystem: Linux, WSL oder macOS-Terminal
* Es werden einige zusätzliche Tools benötigt
> > * * micro (Texteditor)
> > * * libxml2-untils (), libxml2 ist eine weitverbreitete C-Bibliothek zur Verarbeitung von XML, und das Paket libxml2-utils bringt u. a. das Tool xmllint mit – ein Validator und Formatierer für XML.
🧠 Hauptfunktionen:

    Prüfung auf Wohlgeformtheit

    Validierung gegen DTD/XML Schema

    Formatierung von XML-Dateien (pretty print)

    Kompaktierung von XML-Dateien (remove whitespace)
> > * * xmlstartlet ist ein Kommandozeilen-Tool zur Verarbeitung von XML-Dokumenten. Es ist sehr mächtig und kann: Inhalte extrahieren, filtern, sortieren (XPath), XML-Dateien transformieren (mit XSLT), XML Dateien Validieren und prüfen, XML-Daten ändern, einfügen oder löschen



Diese Tools können folgerndermassen installiert werden können:

  ```bash
  sudo apt install micro libxml2-utils xmlstarlet
````

---

## Übung 1: Eine XML-Datei erstellen und bearbeiten

1. Erstellen Sie mit Hilfe des textestors _micro_ eine neue, leere XML Datei mit dem Namen `book_catalog.xml`:

   ```bash
   micro book_catalog.xml
   ```

2. Fügen Sie den folgenden Inhalt in die Datei ein:

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <catalog>
     <book id="b1">
       <title>Einführung in XML</title>
       <author>Anna Müller</author>
       <price>39.90</price>
       <language>de</language>
     </book>
     <book id="b2">
       <title>XML für Fortgeschrittene</title>
       <author>Peter Meier</author>
       <price>49.50</price>
       <language>de</language>
     </book>
   </catalog>
   ```

3. Speichern Sie die Datei mit `Ctrl-S` und verlassen Sie den Editor mit `Ctrl-Q`.

---

## Übung 2: XML-Datei validieren und formatieren

> Eine XML-Datei zu validieren bedeutet, zu prüfen, ob sie nicht nur wohlgeformt, sondern auch strukturell korrekt ist – also ob sie den Regeln eines vorgegebenen Schemas (z. B. DTD oder XML Schema) entspricht. Dabei wird kontrolliert, ob alle Elemente, Attribute und deren Reihenfolge so verwendet werden, wie es das Schema erlaubt.

4. Prüfen Sie, ob die Datei **wohlgeformt** ist:

   ```bash
   xmllint --noout book_catalog.xml
   ```
Was ist das Ergebnis?
Machen Sie Änderungen in Ihrer XML datei und prüfen Sie die date erneut. 
5. Formatieren Sie die Datei leserlich und speichern Sie sie neu:

   ```bash
   xmllint --format book_catalog.xml > book_catalog_formatted.xml
   ```

6. Schauen Sie sich die formatierte Version an:

   ```bash
   micro book_catalog_formatted.xml
   ```

---

## Teil 3: Inhalte analysieren mit _xmlstarlet_

7. Gib alle Buchtitel aus:

   ```bash
   xmlstarlet sel -t -m "//book" -v "title" -n book_catalog.xml
   ```

8. Welche Bücher kosten mehr als 40 Franken?

   ```bash
   xmlstarlet sel -t -m "//book[price>40]" -v "title" -n book_catalog.xml
   ```

---

## ✏️ Teil 4: Kleine Aufgabe

### 📚 Aufgabe:

Erweitere die Datei `book_catalog.xml` um ein drittes Buch mit folgenden Daten:

* **Titel**: *Grundkurs maschinelle Übersetzung*
* **Autorin**: *Claudia Huber*
* **Preis**: *34.80*
* **Sprache**: *de*

👉 Tipp: Bearbeite die Datei mit `micro`:

```bash
micro book_catalog.xml
```

🔍 **Kontrolliere anschliessend mit `xmllint`**, ob die Datei immer noch wohlgeformt ist.

---

### ➕ Bonus:

Lass dir mit `xmlstarlet` alle Autor\:innen-Namen ausgeben:

```bash
xmlstarlet sel -t -m "//author" -v "." -n book_catalog.xml
```

---

## 🏁 Ergebnis prüfen

✅ Wenn du alles richtig gemacht hast, sollte deine Datei drei Bücher enthalten, korrekt formatiert und wohlgeformt sein. Du solltest ausserdem in der Lage sein, mit `xmlstarlet` gezielt Informationen zu extrahieren.

```

---

Wenn du möchtest, kann ich dir diese Markdown-Datei auch direkt als Datei exportieren (.md) oder eine Lösungsversion ergänzen. Sag einfach Bescheid!
```
