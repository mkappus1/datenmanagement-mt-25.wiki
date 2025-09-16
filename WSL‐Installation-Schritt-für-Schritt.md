## **Empfohlene Reihenfolge für die WSL-Installation**

---

Diese Anleitung wurde mit Hilfe von generativer KI erstellt 

---

### **Schritt 1: Windows-Version prüfen**

- Öffnen Sie **Einstellungen > System > Info** und prüfen Sie, ob Ihre Windows Version mindestens **Windows 10 Version 2004 (Build 19041)** oder neuer ist (besser noch **Windows 11**).

- **WSL 2** funktioniert nur mit diesen Versionen oder höher.

---

### **Schritt 2: Windows-Features manuell aktivieren (optional, aber empfohlen)**

1️⃣ Öffnen Sie „**Windows-Features aktivieren oder deaktivieren**“ in der Systemsteuerung.

<img width="431" height="1013" alt="e3f9bfc3-1ab1-4d0e-b213-c50590efc346" src="https://github.com/user-attachments/assets/68c584e2-668f-4ec1-b31e-16eaf2571183" />

2️⃣ Setzen Sie Häkchen bei:  
    ✅ **Windows-Subsystem für Linux**  
    ✅ **Virtuelle Maschine-Plattform**  
(Optional: ✅ **Hyper-V** für erweiterte Virtualisierung) 


<img width="416" height="369" alt="2025-09-16-09-44-31-1e7b6871-d760-4a81-ba1e-c5389e0e69f4" src="https://github.com/user-attachments/assets/4b487d1d-2981-4365-8dc4-c55d3699051e" />

3️⃣ Bestätigen Sie und **starten Sie den PC neu**.

---

### 💻 **Schritt 3: WSL-Installation**

- Öffnen Sie die **PowerShell oder Eingabeaufforderung als Administrator**.

- Installieren Sie WSL mit dem Standardbefehl:
  
  ```powershell
  wsl --install
  ```

- Optional können sie eine bestimmte Linux-Distribution installieren, z. B.:
  
  ```powershell
  wsl --install -d Ubuntu-22.04
  ```

- (Optional aber empfohlen) Wenn Sie sicherstellen wollen, dass **WSL 2** verwendet wird:
  
  ```powershell
  wsl --set-default-version 2
  ```

---

### **Schritt 4: WSL-Kernel auf den neuesten Stand bringen**

- Aktualisiere den WSL-Kernel mit:
  
  ```powershell
  wsl --update
  ```

---

### **Schritt 5: Distribution starten und einrichten**

- Starten Sie Ihre Distribution (z. B. **Ubuntu**) über das Startmenü.

- Richten Sie Ihren Benutzer und Ihr Passwort ein.

---

### **Zusammenfassung**

| Schritt | Was wird gemacht?                                  |
| ------- | -------------------------------------------------- |
| 1️⃣     | Windows-Version prüfen                             |
| 2️⃣     | Optional: Windows-Features aktivieren              |
| 3️⃣     | WSL installieren (mit/ohne bestimmte Distribution) |
| 4️⃣     | WSL-Kernel aktualisieren                           |
| 5️⃣     | Distribution starten und einrichten                |

---

**Tipp**:  
Wenn man sich den Aufwand sparen möchte, kann man auch einfach `wsl --install` nutzen – Windows erledigt die Features-Aktivierung automatisch (aber ich empfehle die manuelle Aktivierung, um sicher zu sein, dass alles sauber läuft). 😉
