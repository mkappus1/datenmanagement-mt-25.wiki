
## Was ist XML?

**XML** steht für **eXtensible Markup Language** und ist eine Auszeichnungssprache, die dazu dient, **Daten strukturiert und maschinenlesbar darzustellen**.

XML ist keine Programmiersprache, sondern ein **Format zur Beschreibung von Daten** – ähnlich wie HTML, aber ohne vordefinierte Tags.

---

## Warum XML?

XML wird verwendet, um:

* Daten zwischen Systemen auszutauschen (z. B. in Übersetzungs-Workflows, Korpusanalyse, Terminologieverwaltung).
* Texte mit **zusätzlicher Struktur und Information** zu versehen.
* **Metadaten** zu speichern (z. B. Autor, Sprache, Datum).
* Kompatibilität zwischen Programmen und Plattformen zu ermöglichen.

---

## Grundstruktur von XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<text>
  <title>Einleitung</title>
  <body>
    <p>Dies ist ein einfacher XML-Text.</p>
  </body>
</text>
```

🔍 Erläuterung:

* **Deklaration**: `<?xml ... ?>` gibt die Version und das Encoding an.
* **Tags**: `<text>`, `<title>`, `<body>`, `<p>` sind frei definierbar (anders als HTML). Wenn möglich sollten die namen der XML-tags "sprechend" (
also aussagekräftig) sein
* **Verschachtelung**: Tags müssen **klar und korrekt geschachtelt** werden.
* **Ein schliessendes Tag** (z. B. `</p>`) ist **obligatorisch**.

---

## 🔹 Regeln für XML

* **Es gibt genau ein Wurzelelement** (root), z. B. `<text>...</text>` am Beginn des Dokuments.
* Alle Elemente **müssen geschlossen** werden.
* Tags sind **case-sensitive**: `<Title>` ≠ `<title>`.
* Attributwerte **müssen in Anführungszeichen** stehen.

Beispiel mit Attributen:

```xml
<person name="Anna" role="Übersetzerin"/>
```

---

## XML in der Praxis (für MT / Übersetzung)

XML wird u. a. verwendet in:

* **XLIFF**: Austauschformat für Übersetzungsdaten.
* **TMX**: Translation Memory Exchange Format.
* **TEI**: für linguistische und literaturwissenschaftliche Texte.
* **Terminologie-Formate** wie TBX.

---

## Vorteile

* Plattformunabhängig
* Lesbar für Mensch und Maschine
* Gut geeignet für strukturierte Daten


## Tools und Verarbeitung

Man kann XML-Dateien mit jedem Texteditor bearbeiten, z. B.:

* Visual Studio Code
* Notepad++
* Oxygen XML Editor (für professionelle XML-Bearbeitung)

Für die automatische Verarbeitung:
* XML kann z. B. mit **Python** (Modul `xml.etree.ElementTree`) oder **XPath/XSLT** verarbeitet werden.

Hier gibt es eine **freiwillige** [Einstiegsübung XML](https://github.com/mkappus1/datenmanagement-mt-25/wiki/%C3%9Cbung:-XML%E2%80%90Bearbeitung-und-%E2%80%90Analyse-in-der-Kommandozeile).
