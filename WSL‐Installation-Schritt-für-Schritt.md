## 🏗️ **Empfohlene Reihenfolge für die WSL-Installation**
---
Diese Anleitung wurde mit Hilfe von generativer KI erstellt 
---

### 🏁 **Schritt 1: Windows-Version prüfen**

- Öffnen Sie **Einstellungen > System > Info** und prüfen Sie, ob Ihre Windows Version mindestens **Windows 10 Version 2004 (Build 19041)** oder neuer ist (besser noch **Windows 11**).

- **WSL 2** funktioniert nur mit diesen Versionen oder höher.

---

### 🏗️ **Schritt 2: Windows-Features manuell aktivieren (optional, aber empfohlen)**

1️⃣ Öffnen Sie „**Windows-Features aktivieren oder deaktivieren**“ in der Systemsteuerung.
 
![grafik](https://github.com/user-attachments/assets/e3f9bfc3-1ab1-4d0e-b213-c50590efc346)

2️⃣ Setze Häkchen bei:  
    ✅ **Windows-Subsystem für Linux**  
    ✅ **Virtuelle Maschine-Plattform**  
(Optional: ✅ **Hyper-V** für erweiterte Virtualisierung)  
3️⃣ Bestätige und **starte den PC neu**.

---

### 💻 **Schritt 3: WSL-Installation**

- Öffne **PowerShell oder Eingabeaufforderung als Administrator**.

- Installiere WSL mit dem Standardbefehl:
  
  ```powershell
  wsl --install
  ```

- (Optional) Installiere eine bestimmte Distribution, z. B.:
  
  ```powershell
  wsl --install -d Ubuntu-22.04
  ```

- (Optional) Wenn du sicherstellen willst, dass **WSL 2** verwendet wird:
  
  ```powershell
  wsl --set-default-version 2
  ```

---

### 🛠️ **Schritt 4: WSL-Kernel auf den neuesten Stand bringen**

- Aktualisiere den WSL-Kernel mit:
  
  ```powershell
  wsl --update
  ```

---

### 📦 **Schritt 5: Distribution starten und einrichten**

- Starte deine Distribution (z. B. **Ubuntu**) über das Startmenü.

- Richte deinen Benutzer und dein Passwort ein.

---

### 📑 **Zusammenfassung**

| Schritt | Was wird gemacht?                                  |
| ------- | -------------------------------------------------- |
| 1️⃣     | Windows-Version prüfen                             |
| 2️⃣     | Optional: Windows-Features aktivieren              |
| 3️⃣     | WSL installieren (mit/ohne bestimmte Distribution) |
| 4️⃣     | WSL-Kernel aktualisieren                           |
| 5️⃣     | Distribution starten und einrichten                |

---

💡 **Bonus-Tipp**:  
Wenn du dir den Aufwand sparen möchtest, kannst du auch einfach `wsl --install` nutzen – Windows erledigt die Features-Aktivierung automatisch (aber ich empfehle die manuelle Aktivierung, um sicher zu sein, dass alles sauber läuft). 😉

---

Möchtest du, dass ich dir dazu ein **komplettes WSL-Setup-Skript (PowerShell)** zum Kopieren und Ausführen erstelle? 😊
