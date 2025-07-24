


# 📥 GitHub-Dateien (und andere Dateien) über die Kommandozeile herunterladen

In diesem Tutorial lernen Sie, wie Sie eine einzelne Datei von **GitHub im Raw-Format** über die **Kommandozeile** (Terminal) herunterladen können – am Beispiel einer `.tmx`-Datei aus dem Kurs *Datenmanagement für die MT*.

>**Was sind RAW Dateien?** Wenn Sie auf GitHub eine Datei anzeigen lassen(z. B. ein XML-, TXT-, JSON-, Markdown- oder Python-Dokument), sehen Sie diese in einer HTML-Ansicht, die GitHub selbst erzeugt.Das „Raw“-Format bedeutet: Sie sehen den reinen Inhalt der Datei – genau so, wie er im Repository gespeichert ist. Keine Formatierung, kein GitHub-Interface, nur der „nackte“ Text. Der Raw-Link ist besonders nützlich, wenn Sie:
die Datei direkt herunterladen wollen (z. B. via `curl` oder `wget` in der Kommandozeile). Wenn es beim Doenlaod von Übungsdateien- oder Skripten mit den obengenannten Tools Probleme gibt, hat das oft damit zu tun, dass **nicht** die RAW-Dateien heruntergalden werden. 


---
Hier also die Anleitung, wie man Dateien von der Kommandozeile aus herunterladen kann. 

## Schritt 1: Raw-Link der Datei kopieren

1. Öffnen Sie die gewünschte Datei auf GitHub, z. B.  
   &rarr; `https://github.com/mkappus1/datenmanagement-mt-25/blob/main/Lektion2/Beispiel.tmx`

2. Klicken Sie auf **Raw** (oben rechts in der Dateiansicht).

   ![Screenshot Raw-Button](images/screenshot-raw-button.png)

3. Die Datei öffnet sich im Browser als reiner XML-Text.  
   Kopieren Sie nun die **Adresse aus der Adresszeile** Ihres Browsers.  
   Beispiel:

```

[https://raw.githubusercontent.com/mkappus1/datenmanagement-mt-25/main/Lektion2/Beispiel.tmx](https://raw.githubusercontent.com/mkappus1/datenmanagement-mt-25/main/Lektion2/Beispiel.tmx)

````

---

## Schritt 2: Terminal öffnen

Öffnen Sie die Kommandozeile Ihres Systems:

- **Windows**: PowerShell, Windows Terminal oder **WSL** (empfohlen)
- **macOS / Linux**: Terminal

![Screenshot Terminal öffnen](images/screenshot-terminal.png)

---

## Schritt 3: Datei mit `curl` oder `wget` herunterladen

### Variante A: Mit `curl`

```bash
curl -O https://raw.githubusercontent.com/mkappus1/datenmanagement-mt-25/main/Lektion2/Beispiel.tmx
````

> 💡 `-O` sorgt dafür, dass die Datei mit dem Originalnamen gespeichert wird.

### Variante B: Mit `wget`

```bash
wget https://raw.githubusercontent.com/mkappus1/datenmanagement-mt-25/main/Lektion2/Beispiel.tmx
```

> Hinweis: `wget` ist unter Windows evtl. nicht standardmässig installiert.

---

## Schritt 4: Datei überprüfen

Nach dem Download können Sie mit folgenden Befehlen prüfen, ob alles funktioniert hat:

```bash
ls
file Beispiel.tmx
head Beispiel.tmx
```

Beispielausgabe:

```bash
Beispiel.tmx: XML document text
```

![Screenshot Datei überprüfen](images/screenshot-head.png)

---

## Fazit

* Diese Methode eignet sich ideal, wenn Sie gezielt eine einzelne Datei aus einem GitHub-Projekt benötigen.
* Für grössere Projekte verwenden Sie besser: `git clone`



