In dieser ersten Lektion lernen Sie, wie Sie sich eine Arbeitsumgebung auf der Kommandozeile (CLI) einrichten – eine wichtige Grundlage für den Kurs _Datenmanagement für die MT_. Die Kommandozeile mag auf den ersten Blick etwas technisch wirken, es handelt sich dabei aber um ein mächtiges Werkzeug, das Sie dabei unterstützt, effizient mit Daten, Dateien und Skripten zu arbeiten – in diesem Kurs insbesondere im Hinblick auf Projekte aus der Übersetzungs- und Sprachverarbeitungspraxis.

Was Sie in dieser Lektion tun:

* (Wenn nötig) Installation von WSL (Windows Subsystem for Linux) auf Windows-Systemen, um eine Linux-ähnliche Umgebung nutzen zu können.
* Ausprobieren einiger Kommandozeilen Tools z.B. eines benutzerfreundlichen Kommandozeileneditors (z. B. `micro`).
*  Kennenlernen der Verzeichnisstruktur und Navigation mit grundlegenden Befehlen wie `cd`, `ls`, `pwd`.

## 1.1 Kommandozeilenumgebung installieren/konfigurieren

### 1.1.1 Warum müssen wir mit einem Unix/Linux-Terminal und der Kommandozeile arbeiten?

Der erste Punkt, der einigen Teilnehmer:innen dieses Kurses möglicherweise Schwierigkeiten bereiten wird, ist die Notwendigkeit, viele (aber nicht alle) Aktionen in einem Unix-Kommandozeilenterminal (d.h. einem Linux- oder Mac-Terminal) durchzuführen. Hier einige der Hauptgründe dafür:

* Das Unix-Betriebssystem kann sehr effizient mit grossen Dateien umgehen und das Betriebssystem selbst verfügt über Befehle für die grundlegende Verarbeitung von Textdateien. Da die Dateien in echten Anwendungsfällen oft im Textformat vorliegen werden und **sehr gross** sein können, wird diese Option, grosse Dateien effizient zu verarbeiten, sehr nützlich sein.
* Die meisten der Tools, die wir verwenden werden, wurden in Linux-Umgebungen entwickelt und funktionieren gut unter diesem Betriebssystem. Viele der Tools (wenn auch nicht alle) funktionieren auch unter Windows oder Mac.
* Viele der Tools, die wir verwenden werden, haben keine grafische Benutzeroberfläche und funktionieren nur im Terminal (mit Kommandozeile). Dafür gibt es zwei Hauptgründe: 
    1. Die Entwicklung von grafischen Benutzeroberflächen ist sehr zeitaufwändig; 
    2. Terminalprogramme können leicht von anderen Skripten aus gestartet werden, was die Automatisierung von Aufgaben wesentlich erleichtert.
* In realen Umgebungen wird oft mit leistungsstarken Servern gearbeitet, mit denen wir uns von einem Terminal aus verbinden können, so dass unser Terminal zum eigenen Terminal des Servers wird.

Aber keine Sorge, der Umgang mit dem Terminal/der Kommandozeile und den grundlegenden Unix-Anweisungen ist leicht zu erlernen und damit werden wir in diesem Kurs beginnen. Am Ende des Seminars werden Sie ein:e Expert:in im Umgang mit einem Unix/Linux-Terminal sein.

### 1.1.2 Begriffsklärung UNIX/Linux/WSL/Terminal (Mac)


| Begriff   | Unterschied zu den anderen |
|-----------|-----------------------------|
| **UNIX**  | Ein echtes Betriebssystem, meist proprietär (z. B. AIX, Solaris). Wird heute selten direkt verwendet. |
| **Linux** | Open-Source, weit verbreitet, viele Distributionen (z. B. Ubuntu, Debian). Läuft direkt auf Hardware oder in der VM. |
| **WSL**   | Läuft **innerhalb von Windows** – kein eigenes Betriebssystem, sondern eine Kompatibilitätsschicht für Linux. |
| **Terminal** | Kein Betriebssystem! Sondern das **Fenster**, in dem man Befehle eintippt. Man kann also ein Terminal öffnen und sich z. B. mit WSL (Linux) verbinden. |

### 1.1.3. Wie kann ich ein Linux/Unix-Terminal auf meinem Computer verwenden?

Es gibt mehrere Möglichkeiten, wie Sie ein Linux/Unix-Terminal verfügbar machen können:

* Sie haben einen Computer mit installiertem **Linux** (s. Abschnitt 1.1.3.a)
* Sie haben einen **Mac-Computer** (s. Abschnitt 1.1.3.b)
* Unter **Windows** (10 oder höher) installieren Sie WSL - Windows Subsystem für Linux (s. Abschnitt 1.1.3.c).


Wir werden im Folgenden kurz auf jede dieser Optionen eingehen.

#### 1.1.3.a Computer mit installiertem Linux verwenden

Die beste Möglichkeit, ein Linux-Terminal zu verwenden, ist natürlich ein Computer mit installiertem Linux. Es ist möglich, Computer zu kaufen, auf denen Linux installiert ist (so sparen Sie etwas Geld für den Kauf des proprietären Betriebssystems). Es ist aber auch möglich, dass Sie Zugang zu einem veralteten Computer haben, den Sie nicht mehr benutzen und der einfach nur irgendwo in einer Ecke steht. Sie könnten diesen Computer verenden und darauf eine Linux-Distribution installieren. Je nachdem, wie alt der Computer  ist oder nicht, sich die beiden folgenden Optionen an. Aber jede Distribution ist ohne Probleme geeignet:
* Wenn der Computer nicht zu alt ist und mindestens 4 GB Ram hat, können Sie Ubuntu 22.04 installieren. Hier finden Sie eine [ausführliche Installationsanleitung für Ubuntu 22.04](https://github.com/mkappus1/datenmanagement-mt-25/wiki/Installationsanleitung-Ubuntu).
* Wenn der Computer schon etwas älter ist, können Sie eine leichtere Distribution wie Xubuntu installieren. Die Installation verläuft analog zur Installtion von Ubuntu 22.04. 

#### 1.1.3.b Einen Mac-Computer verwenden

Wenn Sie mit einem Mac-Computer arbeiten, können Sie das Programm _Terminal_ verwenden, das auf dem Mac zur Verfügung steht. Einige der Programme oder Bibliotheken sind möglicherweise nicht kompatibel oder werden anders installiert als in einer Linux-Umgebung. Eine gute Möglichkeit, Software auf dem Mac zu installieren, ist die Verwendung von Homebrew: https://brew.sh/es/. Dieser Link erklärt, wie man brew installiert und wie man Software mit brew installiert.

#### 1.1.3.c Installieren Sie WSL (Windows Subsystem für Linux) unter Windows (10 oder höher) .

Ab Windows Version 10 ist es möglich, ein Linux-Subsystem nativ zu installieren, als wäre es eine Anwendung aus dem Microsoft Store. Die Installation ist sehr einfach. Aber Achtung: Auf manchen Computern können Konfigurationsprobleme auftreten. Alle diese Probleme sind gut dokumentiert und eine Suche im Internet nach dem angezeigten Fehlercode reicht in der Regel aus, um alle Probleme zu lösen.

Es gibt zwei Möglichkeiten für die Installation:

* Suchen Sie im Microsoft Store nach einer Linux-Distribution, zum Beispiel Ubuntu 22.04. Wenn Sie den Microsoft Store zur Verfügung haben, nutzen Sie diese Option und installieren Sie es direkt von dort.
![Screenshot der Ubuntu App im Micrsosoft Store](https://github.com/mkappus1/DatenmanagementMTHS24/blob/main/Woche1/Bilder/MicrosoftStoreUbuntu2204.png)
* Wenn Sie den Microsoft Store nicht zur Verfügung haben, können Sie sich für eine manuelle Installation entscheiden. Folgen Sie den Anweisungen zur [Installation von Linux unter Windows mit WSL](https://learn.microsoft.com/de-de/windows/wsl/install).

Nach der Installation starten Sie WSL. Wenn alles funktioniert, werden Sie nach einem Administrator-Benutzernamen und einem Passwort gefragt. 
⚠️ Merken Sie sich diese Angaben, da Sie sie später immer wieder brauchen werden. ⚠️ Wenn Sie das Kennwort eingeben, erscheint nichts auf dem Bildschirm, wenn Sie tippen. Dann werden Sie aufgefordert, das Kennwort zu wiederholen.

Sobald das System installiert ist, verfügen Sie über ein Linux-System mit einem Linux-Verzeichnissystem. Es ist jedoch auch möglich, auf die Windows-Systemlaufwerke zuzugreifen, da diese bei jedem Start des Linux-Subsystems automatisch eingebunden werden. Wenn wir auf das Windows-Laufwerk C zugreifen möchten, können wir Folgendes tun:

`cd /mnt/c`

Wenn wir ein Windows-Laufwerk verwenden, während wir mit dem Linux-Subsystem arbeiten, können wir die üblichen Dateioperationen sowohl von Linux als auch von Windows aus durchführen. Wenn wir beispielsweise ein Verzeichnis erstellen möchten und uns nicht mehr an den Linux-Befehl erinnern, können wir den Windows File Explorer öffnen und das Unterverzeichnis mit dieser Anwendung erstellen. Wir können die Dateien auch mit unserem bevorzugten Windows-Editor bearbeiten.

Eine weitere  "Schritt-für-Schritt-Anleitung (die mit Hilfe von generativer KI erstellt wurde) finden Sie hier.

#### 1.1.3.d Virtuelle Maschinen verwenden ⚠️(Für fortgeschrittene Nutzer:innen) ⚠️

Um virtuelle Maschinen nutzen zu können, müssen Sie ein spezielles Programm installieren. Es gibt mehrere Möglichkeiten und für diesen Kurs schlagen wir die Verwendung von VirtualBox vor (das für Windows, Linux und Mac verfügbar ist). Der Prozess des Erwerbs und der Installation wird unter folgendem Link ausführlich erklärt: [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

Ein sehr wichtiger Aspekt, den Sie berücksichtigen müssen, ist, ob Ihr Computer 32-Bit oder 64-Bit ist und ob das Betriebssyste, (unabhängig davon, ob es sich um Windows, Linux oder Mac handelt) 32-Bit oder 64-Bit ist. Wenn es sich um ein 32-Bit-Betriebssystem handelt, können Sie nur virtuelle 32-Bit-Maschinen verwenden. Wenn es sich um ein 64-Bit-Betriebssystem handelt, können Sie sowohl virtuelle 32-Bit- als auch 64-Bit-Maschinen verwenden. Prüfen Sie, ob auf Ihrem Computer ein 32-Bit- oder ein 64-Bit-Betriebssystem läuft. Die *meisten* aktuellen Systeme sind 64-Bit-Systeme.

Wenn VirtualBox bei Ihnen nicht funktioniert, ist es möglich, dass die Möglichkeit zur Virtualisierung im Bios deaktiviert ist. Um dieses Problem zu lösen, müssen Sie die folgenden Schritte ausführen:

1. Rufen Sie das Bios des Systems auf. Dazu muss der Computer neu gebootet werden und während des Neustarts müssen Sie eine bestimmte Taste drücken. Diese Taste kann je nach Computerhersteller variieren. Normalerweise sind es die folgenden (Liste von [https://www.tomshardware.com/reviews/bios-keys-to-access-your-firmware,5732.html)](https://www.tomshardware.com/reviews/bios-keys-to-access-your-firmware,5732.html)))

    * ASRock: F2 oder DEL
    * ASUS: F2 für alle PCs, F2 oder DEL für Motherboards
    * Acer: F2 oder DEL
    * Dell: F2 oder F12
    * ECS: DEL
    * Gigabyte / Aorus: F2 oder DEL
    * HP: F10
    * Lenovo (Laptops für Endverbraucher): F2 oder Fn + F2
    * Lenovo (Desktops): F1
    * Lenovo (ThinkPads): Enter und dann F1.
    * MSI: DEL für Motherboards und PCs
    * Microsoft Surface Tablets: Drücken und halten Sie die Lautstärketaste nach oben.
    * Origin PC: F2
    * Samsung: F2
    * Toshiba: F2
    * Zotac: DEL
    * Zotac: DEL
 2. Sobald Sie im Bios sind, müssen Sie die Virtualisierung aktivieren. Gehen Sie dazu in das entsprechende Menü und aktivieren Sie die entsprechende Option. Sie finden diese Optionen, indem Sie eine Google-Suche durchführen, die "activate virtualization bios" und die Marke und das Modell Ihres Computers enthält. Wenn Sie z.B. nach "enable virtualization hp pavilion" suchen, finden Sie die Seite [https://support.hp.com/us-en/document/c04760917], auf der Sie alle Details finden.

Wenn Sie mit diesen Schritten Ihre Virtualisierungsprobleme immer noch nicht lösen konnten, können Sie den [folgenden Forumsbeitrag](https://forums.virtualbox.org/viewtopic.php?f=6&t=63029) lesen oder Ihren Lehrer fragen.

**Importieren einer virtuellen Maschine**

Sie können die folgende virtuelle Maschine herunterladen und installieren:

    * [http://lpg.uoc.edu/MT-course/UbuntuServer-20.04.ova](http://lpg.uoc.edu/MT-course/UbuntuServer-20.04.ova)

die im .ova-Format vorliegt.

Um eine virtuelle Maschine zu importieren, gehen Sie wie folgt vor:

* Laden Sie die virtuelle Maschine herunter
* Öffnen Sie Virtual Box und gehen Sie zu Datei > Appliance importieren
* In wenigen Minuten wird die virtuelle Maschine verfügbar sein

**Zugriff der virtuellen Maschine auf das Netzwerk**

Es ist wichtig, dass unser Netzwerk der Maschine eine gültige IP-Adresse zuweist, die es uns ermöglicht, Dateien von der virtuellen Maschine zu senden und abzurufen und der Maschine bei Bedarf einen Internetzugang zu gewähren.

Um dies zu erreichen, müssen wir vor dem Start der virtuellen Maschine die Maschine auswählen und unter **Einstellungen > Netzwerk** die Option **Angeschlossen an - Bridged Adapter** wählen. Wählen Sie unter Name entweder ethX oder wlanX, je nachdem, ob Sie über Kabel oder WLAN mit dem Netzwerk verbunden sind. Der Konfigurationsbildschirm sollte in etwa so aussehen wie in der folgenden Abbildung gezeigt:
![Screenshot der Netzwerkeinstellungen](https://github.com/aoliverg/imageswiki/raw/main/MVnetwork.png)


## 1.2. Arbeiten mit der Kommandozeile und im Linux-Datei System.

### 1.2.1 Eine allererste Schritt-für-Schritt-Anleitung

#### Teil 1: Orientierung

**Öffnen Sie das Terminal (Mac) oder WSL (Windows)**

- Auf dem Mac: Öffnen Sie die App „Terminal“ (über Spotlight suchen oder unter Programme → Dienstprogramme). 
- Auf Windows: Suchen Sie nach „WSL“ oder „Windows Terminal“ im Startmenü.
  

**mit dem Befehl `pwd`können Sie sich das aktuelle Verzeichnis anzeigen lassen**

```bash
pwd
```
Das Terminal zeigt Ihnen den Pfad des Verzeichnisses, in dem Sie sich gerade befinden.

<img width="369" height="63" alt="image" src="https://github.com/user-attachments/assets/98a02d20-cd4c-4d81-b0b4-169022bde9f2" />


**Der Befehl `ls` zeigt den Inhalt des aktuellen Verzeichnisses an**

```bash
ls
```
Im Terminal werden die Dateien und Ordner in diesem Verzeichnis angezeigt.

<img width="861" height="83" alt="image" src="https://github.com/user-attachments/assets/42338291-39b4-4c46-9c5d-37d3679f0ad4" />

**Mit dem Befehl `cd` kann man das Verzeichnis wechseln . Mit dem Parameter `~`wechselt man ins sogenannte Home-Verzeichnis**




```
bash
cd ~
```

<img width="553" height="73" alt="image" src="https://github.com/user-attachments/assets/6b761b3b-0002-40dd-91ba-96c844e24cb9" />

Das _Home-Verzeichnis_ ist Ihr persönliches Verzeichnis. Darunter sollten Sie Ihre Dateien in geeigneten Verzeichnissen ablegen und organisieren. 

**Erstellen Sie einen neuen Ordner „Uebung“ (mit dem Befehl `mkdir`) und wechseln Sie dorthinein**

```bash
mkdir Uebung
cd Uebung
```
<img width="647" height="89" alt="image" src="https://github.com/user-attachments/assets/d5bf2898-a50b-423c-956e-0657dd38d608" />

Jetzt befinden Sie sich im neuen Ordner „Uebung“.

<img width="622" height="98" alt="image" src="https://github.com/user-attachments/assets/0c98b8c1-c000-4f04-bde5-cd4ca228e47b" />

---

#### Teil 2: Arbeiten mit Dateien

**Erstellen Sie mit dem Befehl `touch` eine leere Datei „test.txt“**

```bash
touch test.txt
```
Lassen Sie sich den Inhalt des Verzeichnisses mit dem Befehl `ls` anzeigen. Die Datei „test.txt“ wurde im aktuellen Verzeichnis erstellt.

<img width="772" height="70" alt="image" src="https://github.com/user-attachments/assets/06602a4e-8f78-4251-ae81-a26e53480847" />

**Schreiben Sie mit dem Befehl `echo` Text in die neu erstellte Datei**

```bash
echo "Hallo Welt!" > test.txt
```
<img width="1006" height="68" alt="image" src="https://github.com/user-attachments/assets/e763d3a6-5f04-4b59-bb8b-c427448d34a2" />


Der Text „Hallo Welt!“ wurde in die Datei geschrieben.

> Der Befehl echo in Unix gibt Text in der Kommandozeile aus – er wird oft verwendet, um einfache Meldungen anzuzeigen oder Inhalte in Dateien zu schreiben. Der Befehl echo `"Hallo Welt!" > Test.txt schreibt den Text _Hallo Welt!_ in eine Datei namens _Test.txt_. Falls die Datei bereits existiert, wird ihr Inhalt überschrieben. Wenn sie noch nicht existiert, wird sie neu erstellt.

**Lassen Sie sich den Inhalt der Datei mit dem Befehl `cat` anzeigen**

```bash
cat test.txt
```
Das Terminal zeigt Ihnen den Inhalt der Datei an. 

<img width="785" height="62" alt="image" src="https://github.com/user-attachments/assets/79245678-aa8c-4a17-8781-b50659c03c53" />

Detailliertere Informationen zum Befehl `cat` erhalten Sie in der nächsten Lektion. 

**Fügen Sie der Datei eine weitere Zeile Text hinzu**

```bash
echo "Noch eine Zeile." >> test.txt
cat test.txt
```

Nun sehen Sie beide Zeilen in der Datei.

<img width="736" height="92" alt="image" src="https://github.com/user-attachments/assets/d1018f0b-3e7f-4a46-80f2-dfaa8239bd21" />


---

#### Teil 3: Navigation und Systeminfos

**Lassen Sie sich mit dem Befehl `whoami` den aktuellen Benutzer anzeigen, mit dem Sie angemeldet sind**

```bash
whoami
```
<img width="687" height="57" alt="image" src="https://github.com/user-attachments/assets/47fa98c6-ce30-479b-8797-67b5af08757e" />

**Lassen Sie sich mit dem Befehl `uname` und dem parameter `-a  Informationen über das System `anzeigen (Betriebssystem, Version, Kernel)**

```bash
uname -a
```
<img width="881" height="86" alt="image" src="https://github.com/user-attachments/assets/2b998108-f2f7-4364-b7ed-70c8eaf28ace" />

**Lassen Sie sich mt dem Befehl `df` und dem Parameter `-h` den verfügbaren Speicherplatz anzeigen**

```bash
df -h
```

<img width="771" height="502" alt="image" src="https://github.com/user-attachments/assets/52999797-a662-4de0-b814-cc5c33e6cbe3" />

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