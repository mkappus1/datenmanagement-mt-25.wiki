# Installationsanleitung für Ubuntu 22.04 LTS

## Ubuntu 22.04 LTS installieren – Schritt für Schritt

Diese Anleitung zeigt Ihnen, wie Sie das kostenlose Betriebssystem **Ubuntu 22.04 LTS** auf einem älteren Rechner installieren. Ubuntu ist eine benutzerfreundliche und sichere Alternative zu Windows und eignet sich sehr gut für Internet, E-Mail, Textverarbeitung oder auch erste Schritte in der Programmierung.

---

### Was Sie benötigen

1. **Einen funktionierenden Computer mit Internetzugang**
   (damit erstellen Sie einen USB-Stick zur Installation)

2. **Einen USB-Stick mit mindestens 4 GB Speicherplatz**

3. **Den alten Rechner**, auf dem Sie Ubuntu installieren möchten
   (dieser sollte mindestens ein 64-Bit-Prozessor haben)

---

### Schritt 1: Ubuntu herunterladen

1. Öffnen Sie auf dem funktionierenden Computer einen Webbrowser (z. B. Firefox oder Chrome)
2. Besuchen Sie die offizielle Ubuntu-Website:
   &rarr; [https://ubuntu.com/download/desktop](https://ubuntu.com/download/desktop)
3. Klicken Sie auf **„Ubuntu 22.04.4 LTS herunterladen“** (oder die aktuelle Version)
4. Speichern Sie die **.iso-Datei** auf Ihrem Computer – diese Datei enthält das Ubuntu-System

---
## Schritt 2: Einen startfähigen USB-Stick erstellen

Damit Sie Ubuntu auf einem Rechner installieren können, benötigen Sie einen **USB-Stick**, von dem der Computer starten kann. Es reicht **nicht aus**, die heruntergeladene Ubuntu-Datei (`.iso`) einfach auf den Stick zu kopieren, sie benötigen - je nach Betriebssystem noch eines der beiden im folgendenbeschriebenen Hilfsprorgramme.

### Warum braucht man Programme wie Rufus oder Etcher?

Die heruntergeladene Ubuntu-Datei ist eine sogenannte **[ISO-Datei](https://www.ionos.de/digitalguide/server/knowhow/iso-datei/)**. Diese enthält das komplette Betriebssystem – aber in einem speziellen, komprimierten Format. Damit ein Computer vom USB-Stick starten kann, muss dieser Stick zuerst **bootfähig** gemacht werden.

**Programme wie [Rufus](https://rufus.ie/de/) (für Windows) oder [balenaEtcher](https://www.balena.io/etcher/) (für Windows/macOS/Linux)** übernehmen genau diese Aufgabe:

| Aufgabe                | Was das Programm macht                                                                 |
|------------------------|------------------------------------------------------------------------------------------|
|  ISO entpacken       | Die Inhalte der Ubuntu-Datei korrekt auf den USB-Stick schreiben                        |
|  Stick vorbereiten   | Den Stick so formatieren, dass der Computer ihn beim Start erkennt                      |
|  Bootfähig machen     | Einen sogenannten **Bootloader** einrichten, damit das System vom USB-Stick starten kann |

> **Kurz gesagt:** Ohne Rufus oder Etcher ist der USB-Stick wie ein leerer Fernseher – Sie brauchen erst das richtige Signal, damit er etwas anzeigt.

---

### Anleitung für Windows-Nutzer (Rufus)

1. Laden Sie **Rufus** herunter: &rarr; [https://rufus.ie/de/](https://rufus.ie/de/)
2. Öffnen Sie Rufus (keine Installation nötig)
3. Stecken Sie den USB-Stick in den Computer
4. Rufus erkennt den Stick automatisch
5. Wählen Sie unter **„Startfähiges Medium“** die zuvor heruntergeladene **Ubuntu-ISO-Datei**
6. Einstellungen:
   - Partitionsschema: `MBR` (für ältere BIOS-Rechner) oder `GPT` (für UEFI)
   - Dateisystem: `FAT32`
7. Klicken Sie auf **„Start“** und warten Sie, bis der Vorgang abgeschlossen ist

---

### Anleitung für macOS- oder Linux-Nutzer (balenaEtcher)

1. Laden Sie **balenaEtcher** herunter: &rarr; [https://www.balena.io/etcher/](https://www.balena.io/etcher/)
2. Öffnen Sie Etcher
3. Wählen Sie:
   - Die Ubuntu-ISO-Datei
   - Den USB-Stick
4. Klicken Sie auf **„Flash!“**
5. Warten Sie, bis die Erstellung abgeschlossen ist

---




### 🔁 Schritt 3: Den alten Rechner vom USB-Stick starten

1. Stecken Sie den vorbereiteten USB-Stick in den alten Rechner
2. Schalten Sie den Rechner ein
3. **Drücken Sie gleich beim Einschalten** mehrmals eine der folgenden Tasten (je nach Hersteller):

   * `F12`, `F2`, `ESC` oder `DEL`

&rarr; So gelangen Sie ins sogenannte „Boot-Menü“
4. Wählen Sie im Boot-Menü den **USB-Stick** als Startlaufwerk

Wenn alles klappt, erscheint ein Menü von Ubuntu auf dem Bildschirm.

---

### Schritt 4: Ubuntu installieren

1. Wählen Sie im Menü **„Ubuntu installieren“**

2. Sprache: z. B. „Deutsch“ → Klicken Sie auf **Weiter**

3. Tastatur: „Deutsch“ → Weiter

4. Netzwerkverbindung: WLAN oder LAN können Sie jetzt einrichten – oder diesen Schritt überspringen (damit Sie Beispieldateien und Skripte für den Kurs direkt auf den Linuy Rechner herunterladen können, sollten Sie eine Netzwerkverbindung einrichten). 

5. Installationstyp:

   * Wählen Sie „Normale Installation“
   * Setzen Sie ein Häkchen bei „Drittanbieter-Software installieren“ → Weiter

6. Speicherplatz:

   * Wenn Sie den Rechner komplett für Ubuntu nutzen möchten, wählen Sie:
     **„Festplatte löschen und Ubuntu installieren“**
   * Bestätigen Sie, dass alle bisherigen Daten gelöscht werden dürfen

7. Erstellen Sie ein Benutzerkonto:

   * Ihren Namen
   * Einen Benutzernamen
   * Ein sicheres Passwort (merken oder aufschreiben!)

8. Ubuntu wird nun installiert – das dauert etwa 10 bis 20 Minuten

---

### Schritt 5: Neustart und erste Schritte

1. Nach Abschluss der Installation werden Sie aufgefordert, den Rechner neu zu starten
2. Entfernen Sie den USB-Stick **nachdem** der Rechner herunterfährt
3. Beim Neustart startet Ubuntu automatisch
4. Melden Sie sich mit Ihrem gewählten Passwort an – fertig!

---

### Nach der Installation: System aktualisieren

1. Öffnen Sie das **Terminal** (Tippen Sie im Startmenü einfach „Terminal“ ein)

2. Geben Sie folgenden Befehl ein:

   ```bash
   sudo apt update && sudo apt upgrade
   ```

3. Drücken Sie **Enter**, geben Sie Ihr Passwort ein und bestätigen Sie mit `y`
   → So werden alle verfügbaren Updates installiert

---

### Hinweis für sehr alte Rechner

Falls Ubuntu zu langsam läuft, können Sie eine **leichtere Variante** installieren:

* **Xubuntu** ([https://xubuntu.org/download](https://xubuntu.org/download)) – ähnlich wie Ubuntu, aber schlanker
* **Lubuntu** ([https://lubuntu.me/downloads](https://lubuntu.me/downloads)) – besonders ressourcenschonend

Die Installation erfolgt genau gleich, nur mit einer anderen ISO-Datei.



