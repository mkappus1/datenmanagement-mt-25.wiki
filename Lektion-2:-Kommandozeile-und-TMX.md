Der Befehl **`nano`** in Unix (inklusive Linux und WSL) startet einen einfachen, textbasierten Texteditor direkt im Terminal. Mit **`nano`** können Sie Textdateien anzeigen und bearbeiten. Es ist ein beliebter Editor, da er im Vergleich zu anderen Unix-Editoren wie **`vim`** oder **`emacs`** als sehr benutzerfreundlich gilt.

### 3. Grundlegende Nutzung von `nano`:
1. **Öffnen einer Datei**:  
   Sie können eine Datei mit `nano` öffnen, indem Sie den Befehl zusammen mit dem Dateinamen eingeben:
   ```bash
   nano dateiname.txt
   ```
   Wenn die Datei nicht existiert, wird sie automatisch erstellt.

2. **Bearbeiten von Dateien**:  
   Sobald die Datei geöffnet ist, können Sie den Text direkt bearbeiten. Die Navigation erfolgt über die Pfeiltasten.

3. **Speichern von Änderungen**:  
   Um die Änderungen zu speichern, drücken Sie **`Ctrl + O`** (das bedeutet, dass Sie gleichzeitig die **`Ctrl`**-Taste und die **`O`**-Taste drücken). Anschließend können Sie den Dateinamen bestätigen oder ändern, indem Sie die **Enter**-Taste drücken.

4. **Beenden des Editors**:  
   Um den Editor zu schließen, drücken Sie **`Ctrl + X`**. Falls Sie die Datei nicht gespeichert haben, fragt `nano`, ob Sie Ihre Änderungen speichern möchten.

### Nützliche Tastenkombinationen in `nano`:
- **`Ctrl + G`**: Hilfemenü anzeigen.
- **`Ctrl + W`**: In der Datei nach einem Textabschnitt suchen.
- **`Ctrl + K`**: Eine Zeile ausschneiden.
- **`Ctrl + U`**: Ausgeschnittenen oder kopierten Text einfügen.
- **`Ctrl + C`**: Aktuelle Cursorposition anzeigen.

### Beispiel für den Befehl:
```bash
nano /home/user/dokument.txt
```
Dies öffnet die Datei `dokument.txt` zur Bearbeitung. Wenn die Datei nicht existiert, wird sie neu erstellt.

**`nano`** ist ideal für schnelle Änderungen an Konfigurationsdateien oder zum Erstellen und Bearbeiten einfacher Textdateien in einer Unix-Umgebung.