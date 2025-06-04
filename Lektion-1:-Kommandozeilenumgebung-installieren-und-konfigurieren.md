## Kommandozeilenumgebung installieren/konfigurieren. 

### Erste Schritte in der Kommandozeile und im Linux-Datei System.

### Schritt-für-Schritt-Anleitung: Erste Schritte in der Kommandozeile

#### **Teil 1: Orientierung**

**Öffnen Sie dasTerminal (Mac) oder WSL (Windows)**

- Auf dem Mac: Öffnen Sie die App „Terminal“ (über Spotlight suchen oder unter Programme → Dienstprogramme).
  
- Auf Windows: Suchen Sie nach „WSL“ oder „Windows Terminal“ im Startmenü.
  

**Zeige das aktuelle Verzeichnis**

```bash
pwd
```

Das Terminal zeigt Ihnen den Pfad des Verzeichnisses, in dem Sie sich gerade befindeen.

**Zeigen Sie den Inhalt des aktuellen Verzeichnisses**

```bash
ls
```

💬 Hier siehst du die Dateien und Ordner in diesem Verzeichnis.

4️⃣ **Wechsle ins Home-Verzeichnis**

```bash
cd ~
```

💬 Das ist dein persönliches Verzeichnis.

5️⃣ **Erstelle einen neuen Ordner „Uebung“ und wechsle hinein**

```bash
mkdir Uebung
cd Uebung
```

💬 Jetzt bist du im neuen Ordner „Uebung“.

---

### 🔹 **Teil 2: Arbeiten mit Dateien**

1️⃣ **Erstelle eine leere Datei „test.txt“**

```bash
touch test.txt
```

💬 Die Datei „test.txt“ wurde im aktuellen Verzeichnis erstellt.

2️⃣ **Schreibe Text in die Datei**

```bash
echo "Hallo Welt!" > test.txt
```

💬 Der Text „Hallo Welt!“ wurde in die Datei geschrieben.

3️⃣ **Zeige den Inhalt der Datei an**

```bash
cat test.txt
```

💬 Das Terminal zeigt dir den Inhalt der Datei.

4️⃣ **Füge eine weitere Zeile Text an**

```bash
echo "Noch eine Zeile." >> test.txt
cat test.txt
```

💬 Nun siehst du beide Zeilen in der Datei.

---

### 🔹 **Teil 3: Navigation und Systeminfos**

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