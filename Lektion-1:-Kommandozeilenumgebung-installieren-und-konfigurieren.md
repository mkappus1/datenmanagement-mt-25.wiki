## 1.1 Kommandozeilenumgebung installieren/konfigurieren. 

### 1.1.1 Warum müssen wir mit einem Unix/Linux-Terminal und der Kommandoziele arbeiten?

Der erste Punkt, der einigen Teilnehmer:innen dieses Kurses möglicherweise Schwierigkeiten bereiten wird, ist die Notwendigkeit, viele (aber nicht alle) Aktionen in einem Unix-Kommandozeilenterminal (d.h. einem Linux- oder Mac-Terminal) durchzuführen. Hier einige der Hauptgründe dafür:

- Das Unix-Betriebssystem kann sehr effizient mit grossen Dateien umgehen und das Betriebssystem selbst verfügt über Befehle für die grundlegende Verarbeitung von Textdateien. Da die Dateien in echten Anwendugsfällen , im Textformat vorliegen werden und **sehr gross** sein können, wird diese Option, grosse Dateien effizient zu verarbeiten, sehr nützlich sein.
- Die meisten der Tools, die wir verwenden werden, wurden in Linux-Umgebungen entwickelt und funktionieren gut unter diesem Betriebssystem. Viele der Tools (wenn auch nicht alle) funktionieren auch unter Windows oder Mac.
- Die meisten der Tools, die wir verwenden werden, haben keine grafische Benutzeroberfläche und funktionieren nur im Terminal. Dafür gibt es zwei Hauptgründe: 
    1. Die Entwicklung von grafischen Benutzeroberflächen ist sehr zeitaufwändig; 
    2. Terminalprogramme können leicht von anderen Skripten aus gestartet werden, was die Automatisierung von Aufgaben wesentlich erleichtert.
- In realen Umgebungen wird oft mit leistungsstarken Servern gearbeitet, mit denen wir uns von einem Terminal aus verbinden können, so dass unser Terminal zum eigenen Terminal des Servers wird.

Aber keine Sorge, der Umgang mit dem Terminal/der Kommandozeile und den grundlegenden Unix-Anweisungen ist leicht zu erlernen und damit werden wir in diesem Kurs beginnen. Am Ende des Seminars werden Sie ein:e Expert:in im Umgang mit einem Unix/Linux-Terminal sein.

1.1.2 Begriffsklärung UNIX/Linux/WSL/Terminal (Mac)


| Begriff   | Unterschied zu den anderen |
|-----------|-----------------------------|
| **UNIX**  | Ein echtes Betriebssystem, meist proprietär (z. B. AIX, Solaris). Wird heute selten direkt verwendet. |
| **Linux** | Open-Source, weit verbreitet, viele Distributionen (z. B. Ubuntu, Debian). Läuft direkt auf Hardware oder in der VM. |
| **WSL**   | Läuft **innerhalb von Windows** – kein eigenes Betriebssystem, sondern eine Kompatibilitätsschicht für Linux. |
| **Terminal** | Kein Betriebssystem! Sondern das **Fenster**, in dem man Befehle eintippt. Man kann also ein Terminal öffnen und sich z. B. mit WSL (Linux) verbinden. |


## 1.2.Arbeiten mit der Kommandozeile und im Linux-Datei System.

### 1.2.1 Eine allererste Schritt-für-Schritt-Anleitung

#### Teil 1: Orientierung

**Öffnen Sie dasTerminal (Mac) oder WSL (Windows)**

- Auf dem Mac: Öffnen Sie die App „Terminal“ (über Spotlight suchen oder unter Programme → Dienstprogramme). 
- Auf Windows: Suchen Sie nach „WSL“ oder „Windows Terminal“ im Startmenü.
  

**mit dem Befehl `pwd`können Sie sich das aktuelle Verzeichnis anzeigen lassen**

```bash
pwd
```
Das Terminal zeigt Ihnen den Pfad des Verzeichnisses, in dem Sie sich gerade befinden.

**Der Befehl `ls` zeigt den Inhalt des aktuellen Verzeichnisses an**

```bash
ls
```
Im Terminal werden die Dateien und Ordner in diesem Verzeichnis angezeigt.

**Mit dem Befehl `cd` kann man das Verzeichnis wechseln . Mit dem Parameter `~`wechselt man ins sogenannte Home-Verzeichnis**

```
bash
cd ~
```
Das _Home-Verzeichnis_ ist Ihr persönliches Verzeichnis. Darunter sollten Sie Ihre Dateien in geeigneten Verzeichnissen ablegen und organisieren. 

**Erstellen Sie einen neuen Ordner „Uebung“ (mit dem Befehl `mkdir`) und wechseln Sie dorthinein**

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

**Lassen Sie sich den Inhalt der Datei mit dem Befehl `cat` anzeigen**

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

**Lassen Sie sich mit dem Befehl `whoami` den aktuellen Benutzer anzeigen, mit dem Sie angemeldet sind**

```bash
whoami
```

**Lassen Sie sich mit dem Befehl `uname` und dem parameter `-a  Informationen über das System `anzeigen (Betriebssystem, Version, Kernel)**

```bash
uname -a
```

**Lassen Sie sich mt dem Befehl `ff`und dem Parameter `-h`den verfügbaren Speicherplatz anzeigen**

```bash
df -h
```
---
### 1.2.2 Eine etwas ausführlichere Einführung

In diesem Anhang stellen wir Ihnen die grundlegenden Unix-Befehle vor, die Sie kennen müssen, wenn Sie ein Programm oder Skript im Terminal ausführen möchten. Dieser Anhang kann als grundlegendes Unix-"Überlebenshandbuch" betrachtet werden. Die Verwendung des Linux- oder Mac-Terminals ist der Verwendung der Windows-Eingabeaufforderung sehr ähnlich, aber einige Anweisungen sind anders.

Zunächst präsentieren wir eine kurze schriftliche Einführung in die grundlegenden Befehle und am Ende eine [Videozusammenfassung](https://moodle.zhaw.ch/mod/kalvidres/view.php?id=1410494) sowie eine Aufgabe. 

### Terminal starten

Wo man die Terminal Anwendung findet, hängt davon ab, ob Sie mit einem Mac oder Linux arbeiten und von der jeweiligen Linux-Distribution. Aber in allen Fällen heisst die Anwendung Terminal und Sie können sie dort suchen, wo sich alle Anwendungen befinden.
Auf Windows heisst die Anwendung WSL.

#### Wo bin ich?

Wenn Sie Terminal starten, sehen Sie in etwa Folgendes:

`user@computer:~$`

Dabei steht `user` für Ihren Benutzernamen und `computer` für den Namen Ihres Rechners. Wenn dem Rechner kein Name zugewiesen ist, sehen Sie möglicherweise die dem Rechner zugewiesene IP. Es gibt keine Informationen über das aktuelle Verzeichnis, da Sie sich im "Home"-Verzeichnis des betreffenden Benutzers befinden. Wenn Sie sich später durch die Verzeichnisse bewegen, wird zumindest ein Teil des Verzeichnisses angezeigt, in dem Sie sich befinden.

Wenn Sie wissen wollen, in welchem Verzeichnis Sie sich befinden, können Sie jederzeit Folgendes eingeben:

`pwd`

und der Name des Verzeichnisses wird angezeigt:

`/home/user`

![Bild1](https://github.com/user-attachments/assets/876ce3c0-a053-4307-860f-1547e40ff6b2)


#### Wie kann ich mich in der Verzeichnisstruktur bewegen?

Hier ist es wichtig, daran zu denken, dass die Struktur der Laufwerke und Verzeichnisse nicht mit der Struktur von Windows-Systemen identisch ist. Unter Linux oder Mac hängt alles am Stammverzeichnis, das symbolisiert wird durch:

`/`

Benutzer haben volle Rechte auf ihr Home-Verzeichnis (wobei Benutzer der Name des Benutzers ist):

`/home/user`

Auch wenn der Computer über mehr als ein Laufwerk verfügt, wird jedes Laufwerk als ein Verzeichnis im Stammverzeichnis dargestellt. Um das Verzeichnis zu wechseln, verwenden Sie den Befehl

`cd`

> cd steht für change directory

Um zum Beispiel in ein Verzeichnis mit dem Namen `/home/user/übersetzungen` zu gelangen, würden wir eingeben:

`cd /home/benutzername/übersetzungen`

Wenn wir in ein Unterverzeichnis des Verzeichnisses wechseln wollen, in dem wir uns gerade befinden, müssen wir nur `cd` und den Namen des Unterverzeichnisses einzugeben. Wenn wir uns zum Beispiel im Verzeichnis _translations_ befinden und in ein Unterverzeichnis namens _Medizin_ wechseln möchten, können wir Folgendes eingeben:

`cd Medizin`

![Bild2](https://github.com/user-attachments/assets/54aab812-5131-47a9-a363-4c61657e877b)

Wenn wir in das Verzeichnis unmittelbar über dem Verzeichnis, in dem wir uns gerade befinden, wechseln wollen, müssen wir einfach nur folgendes eingeben:

`cd ..`

(Achtung, es muss ein Leerzeichen zwischen cd und .. stehen).

![Bild3](https://github.com/user-attachments/assets/7b3ff4ae-cad7-441e-8425-d8dbf5258188)

#### Den Inhalt eines Verzeichnisses sehen

Um herauszufinden, was sich in dem Verzeichnis befindet, in dem wir uns gerade befinden, können wir Folgendes eingeben:

`ls`

> ls steht für list

und alle Dateien und Unterverzeichnisse werden angezeigt.

![Bild4](https://github.com/user-attachments/assets/f1f8171b-f21d-4d31-a41f-d98b0bb64446)

#### Erstellen von Verzeichnissen, Kopieren, Löschen von Verzeichnissen und Dateien

Um ein neues Verzeichnis unterhalb unserer aktuellen Position zu erstellen, müssen wir (wenn das Verzeichnis _Informatik_ heissen soll) Folgendes eingeben:

`mkdir Informatik`

![Bild5](https://github.com/user-attachments/assets/8e709e90-7239-447c-a5e3-e3cab733b0e7)

Wenn wir ein Verzeichnis löschen wollen (das leer sein muss) geht das mit dem Befehl `rmdir`:

So löscht der Befehl `rmdir Medizin`  das Verzeichnis _Medizin_ im aktuellen Ordner. 

![Bild6](https://github.com/user-attachments/assets/db4e1888-9173-4d5e-bc57-c10bd908efa0)

Um Dateien zu kopieren, wird der Befehl `cp`(für _copy_) verwendet:

`cp doc1.txt copy.txt` 

Dieser Befehl erstellt eine Kopie der Datei `doc1.txt` im gleichen Verzeichnis unter dem Namen `copy.txt`. Im Beispiel im Screenshot wird die Datei `Text1.txt` in das Verzeichnis `Recht` kopiert, dabei wird der gesamte Pfad des Verzeichnisses angegeben,in das die Datei kopiert werden soll. Der Name der Datei wird hier beibehalten. 

![Bild7](https://github.com/user-attachments/assets/90381ce7-a091-4d49-8866-d1aa37231e87) 

Um eine Datei zu löschen, kann der Befehl `rm`(für _remove_)

So löscht der Befehl

`rm copy.txt`

die Datei _copy.txt_ im aktuellen Verzeichnis.

![Bild8](https://github.com/user-attachments/assets/6c8885f8-a823-476a-a75e-ee663937cb4b)

#### Platzhalter

Die folgenden Platzhalter können unter Unix verwendet werden (sie sind dieselben wie unter MS-DOS):

* `*` (Sternchen): bedeutet alle (ein oder mehrere Zeichen)
* `?` (Fragezeichen): bedeutet ein beliebiges Zeichen

**Beispiel:** Die beiden Befehle

`rm *.*`

oder

`rm *`

löschen den gesamten Inhalt des aktuellen Verzeichnisses - **seien Sie vorsichtig**, die Inhalte werden wirklich gelöscht und es gibt keinen Papierkorb, aus dem man die Dateien wiederherstellen kann!

Der Befehl `cp doc?.txt /home/benutzer/uebersetzungen/medizin`

Kopiert alle Dateien, deren Name mit _doc_ beginnt und ein weiteres Zeichen enthält und die Erweiterung _txt_ haben (_doc1.txt, doca.txt, ..._), in das angegebene Verzeichnis.
Im Beispiel im Screenshot werden alle Dateien mit der Dateiendung _.txt_ im aktuellen Verzeichnis gelöscht. 

![Bild10](https://github.com/user-attachments/assets/effeb2b7-34e5-426b-8016-11f1bf4f4790)

#### Ich habe es satt, soviel zu tippen

Auf den ersten Blick sieht es so aus, als müsste man im Terminal viel schreiben, aber das ist nicht in dem Masse der Fall wie es erscheint, denn es gibt eine Reihe von Funktionen, die sehr hilfreich sein können:

* Die Pfeiltaste nach oben `&uarr; wiederholt den letzten Befehl (und wenn wir sie weiter drücken, erscheinen die vorherigen Befehle der gleichen Sitzung), so dass wir diese Befehl wiederverwenden oder anpassen können. 
* Die Tabulatortaste vervollständigt automatisch, d.h. sie tippt automatisch die möglichen Endungen dessen ein, was wir zu tippen begonnen haben. In Terminal wird so lange automatisch vervollständigt, bis es keine Optionen mehr gibt. Wenn die automatische Vervollständigung nicht funktioniert, können Sie zweimal die Tabulatortaste drücken, um alle Optionen anzuzeigen.
* `Strg+R` durchsucht den Befehlsverlauf und ruft frühere Befehle ab ein paar Buchstaben Übereinstimmung auf. Wenn es mehrere Übereinstimmungen gibt, blättern Sie mit `Strg+R` durch die möglichen Befehle.

#### Ich kann mir nicht so viele Anweisungen merken

Es gibt viele Unix-Tutorials und -Hilfen im Internet (eine Zusammenfassung der am häufigsten verwendeten Anweisungen finden Sie [hier](https://www.ionos.de/digitalguide/server/konfiguration/linux-befehle-terminal-kommandos-im-ueberblick/)), und auch vom Terminal selbst aus können wir Hilfe anfordern:

* `man`, gefolgt von der Anweisung, erklärt die Anweisung oder das Programm im Detail.
* `whatis`, gefolgt von der Anweisung, erklärt die Anweisung oder das Programm kurz.
* `apropos` kann nach Anweisungen oder Programmen anhand bestimmter Wörter suchen.

***
#### Erläuterndes Video
Auf Moodle finden Sie eine [Videozusammenfassung](https://moodle.zhaw.ch/mod/kalvidres/view.php?id=1410494) dieser Anleitung.
***
Nun können Sie die folgende Aufgabe bearbeiten und die Lösung auf Moodle abgeben:
#### [Aufgabe: Grundlegende UNIX/Linux Befehle](1-Aufgabe-UNIX-Befehle)