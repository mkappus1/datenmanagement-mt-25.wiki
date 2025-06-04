## Kommandozeilenumgebung installieren/konfigurieren. 

### Erste Schritte in der Kommandozeile und im Linux-Datei System.

### Schritt-für-Schritt-Anleitung

#### Teil 1: Orientierung

**Öffnen Sie dasTerminal (Mac) oder WSL (Windows)**

- Auf dem Mac: Öffnen Sie die App „Terminal“ (über Spotlight suchen oder unter Programme → Dienstprogramme). 
- Auf Windows: Suchen Sie nach „WSL“ oder „Windows Terminal“ im Startmenü.
  

**mit dem Befehl `pwd`können Sie sich das aktuelle Verzeichnis anzeigen lassen**

```bash
pwd
```
Das Terminal zeigt Ihnen den Pfad des Verzeichnisses, in dem Sie sich gerade befinden.

**Der Befehl `ls` zeigt den Inhalt des aktuellen Verzeichnisses an **

```bash
ls
```
Im Terminal werden die Dateien und Ordner in diesem Verzeichnis angezeigt.

**Mit dem Befehl `cd`kann man das Verzeichni wechseln`. Mit dem Parameter `~`wechslet man ins sogenannte Home-Verzeichnis**

```bash
cd ~
```
Das Home-Verzeichnis ist Ihr persönliches Verzeichnis. Darunter sollten Sie Ihre Dateien in geeigneten Verzeichnissen ablegen und organisieren. 

**Erstellen Sie einen neuen Ordner „Uebung“ (mit dem Befehl `mkdir`und wechseln Sie dorthinein**

```bash
mkdir Uebung
cd Uebung
```

Jetzt befinden Sie sich im neuen Ordner „Uebung“.

---

#### Teil 2: Arbeiten mit Dateien

**Erstellen Sie mit dem Befehl `touch` eine leere Datei „test.txt“**

```bash
touch test.txt
```
Lassen Sie sich den Inhalt des Verzeichnisses mit dem Befehl `ls` anzeigen. Die Datei „test.txt“ wurde im aktuellen Verzeichnis erstellt.

**Schreiben Sie mit dem Befehl `echo` Text in die neu erstellte Datei**

```bash
echo "Hallo Welt!" > test.txt
```
Der Text „Hallo Welt!“ wurde in die Datei geschrieben.

**Lassen Sie sich den Inhalt der Datei mit dem Befehl `cat` anzigen**

```bash
cat test.txt
```
Das Terminal zeigt Ihnen den Inhalt der Datei an. Detailliertere Informationen zum Befehl `cat` erhalten Sie in der nächsten Lektion. 

**Fügen Sie der Datei eine weitere Zeile Text hinzu**

```bash
echo "Noch eine Zeile." >> test.txt
cat test.txt
```

Nun sehen Sie beide Zeilen in der Datei.
---

#### Teil 3: Navigation und Systeminfos

1️⃣ **Zeige den aktuellen Benutzer (wer du bist)**

```bash
whoami
```

2️⃣ **Zeige Informationen über das System (Betriebssystem, Version, Kernel)**

```bash
uname -a
```

3️⃣ **Zeige den verfügbaren Speicherplatz**

```bash
df -h
```

---