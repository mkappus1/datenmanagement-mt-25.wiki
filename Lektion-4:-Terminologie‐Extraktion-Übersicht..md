In dieser Übung lernen Sie, wie Sie mit einfachen Kommandozeilenbefehlen Termkandidaten aus einem Fachtext automatisch extrahieren können. Sie brauchen dafür keine Programmierkenntnisse – nur ein Terminal (macOS, Linux oder WSL auf Windows). Danach lernen Sie, wie Sie die Ergebnisse mit Hilfe einer sogenannten Stoppwortliste verfeinern könne und wie Sie auch Mehrwortbegriffe aus Texten extrahieren können.

- Was ist Terminologieextraktion? 
- Woran erkennt man Terminologie?
- Grundübung _automatische Term Extraktion mit den Befehlen `tr`, `sort`, `uniq`, `awk`_
- Eine eigene Stoppwortliste erstellen
- Termkandidaten mit Hilfe der Stoppwortliste bereinigen
- Bigramme erstellen & bewerten 

---

- Was ist Terminologieextraktion?
- Wie unterscheidet sich Terminologie von Nicht-Terminologie in einem Korpus? Mit anderen Worten, woran erkennt man Termkandidaten? 
---
### Einführung

Schauen Sie sich den englischen Text _fachtext_lang.txt_ (oder die Versionen auf Deutsch, Französisch oder Italienisch) an:

* `wget https://raw.githubusercontent.com/mkappus1/datenmanagement-mt-25/refs/heads/main/Lektion4/fachtext_en.txt`
* `wget https://raw.githubusercontent.com/mkappus1/datenmanagement-mt-25/refs/heads/main/Lektion4/fachtext_de.txt`
* `wget https://raw.githubusercontent.com/mkappus1/datenmanagement-mt-25/refs/heads/main/Lektion4/fachtext_fr.txt`
* `wget https://raw.githubusercontent.com/mkappus1/datenmanagement-mt-25/refs/heads/main/Lektion4/fachtext_it.txt`


Welche Eigenschaften machen aus einem Wort in diesem Text einen Termkandidaten? Machen Sie selbst ein Liste mit 3 oder 4 Kriterien bevor Sie sich die Lösung anzeigen lassen. Welche dieser Kriterien lassen sich vermutlich einfach maschinell prüfen?
<details>
<summary>Lösung anzeigen</summary>

- Fachspezifität (Domänenbezug): Fachwörter unterscheiden sich vom Alltagswortschatz und haben oft eine präzise, technische Bedeutung.
- Monoreferentialität (Eindeutigkeit im Kontext): Der Ausdruck bezeichnet genau eine Sache innerhalb des Fachgebiets.
- Wortlänge: Termini sind oft (aber nicht immer!) länger als Alltagswörter.
- morphologische Komplexität: Termini bestehen oft aus zusammengesetzten oder derivierten Wörtern.
- Häufigkeit (innerhalb eines Fachtexts): Wenn ein Begriff mehrfach innerhalb eines Dokuments oder Korpus vorkommt, ist er ein möglicher Termkandidat.

</details>

---
Im nächsten Abschnitt werden Sie sich mit der Frage befassen "[was ist Terminologieextraktion](https://github.com/mkappus1/datenmanagement-mt-25/wiki/4.1.-Was-ist-Terminologieextraktion%3F)?"



