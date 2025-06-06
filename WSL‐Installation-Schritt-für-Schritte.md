<html>
<body>
<!--StartFragment--><h2 id="🏗️-empfohlene-reihenfolge-fur-die-wsl-installation" class="atx">🏗️ <strong>Empfohlene Reihenfolge für die WSL-Installation</strong></h2>
<hr>
<h3 id="🏁-schritt-1-windows-version-prufen" class="atx">🏁 <strong>Schritt 1: Windows-Version prüfen</strong></h3>
<ul>
<li><p>Öffne <strong>Einstellungen &gt; System &gt; Info</strong> und prüfe, ob dein Windows mindestens <strong>Windows 10 Version 2004 (Build 19041)</strong> oder neuer ist (besser noch <strong>Windows 11</strong>).</p>
</li>
<li><p><strong>WSL 2</strong> funktioniert nur mit diesen Versionen oder höher.</p>
</li>
</ul>
<hr>
<h3 id="🏗️-schritt-2-windows-features-manuell-aktivieren-optional-aber-empfohlen" class="atx">🏗️ <strong>Schritt 2: Windows-Features manuell aktivieren (optional, aber empfohlen)</strong></h3>
<p>1️⃣ Öffne „<strong>Windows-Features aktivieren oder deaktivieren</strong>“.<br>2️⃣ Setze Häkchen bei:<br>    ✅ <strong>Windows-Subsystem für Linux</strong><br>    ✅ <strong>Virtuelle Maschine-Plattform</strong><br>(Optional: ✅ <strong>Hyper-V</strong> für erweiterte Virtualisierung)<br>3️⃣ Bestätige und <strong>starte den PC neu</strong>.</p>
<hr>
<h3 id="💻-schritt-3-wsl-installation" class="atx">💻 <strong>Schritt 3: WSL-Installation</strong></h3>
<ul>
<li><p>Öffne <strong>PowerShell oder Eingabeaufforderung als Administrator</strong>.</p>
</li>
<li><p>Installiere WSL mit dem Standardbefehl:</p>
<pre><code class="fenced-code-block language-powershell">wsl --install</code></pre>
</li>
<li><p>(Optional) Installiere eine bestimmte Distribution, z. B.:</p>
<pre><code class="fenced-code-block language-powershell">wsl --install -d Ubuntu-22.04</code></pre>
</li>
<li><p>(Optional) Wenn du sicherstellen willst, dass <strong>WSL 2</strong> verwendet wird:</p>
<pre><code class="fenced-code-block language-powershell">wsl --set-default-version 2</code></pre>
</li>
</ul>
<hr>
<h3 id="🛠️-schritt-4-wsl-kernel-auf-den-neuesten-stand-bringen" class="atx">🛠️ <strong>Schritt 4: WSL-Kernel auf den neuesten Stand bringen</strong></h3>
<ul>
<li><p>Aktualisiere den WSL-Kernel mit:</p>
<pre><code class="fenced-code-block language-powershell">wsl --update</code></pre>
</li>
</ul>
<hr>
<h3 id="📦-schritt-5-distribution-starten-und-einrichten" class="atx">📦 <strong>Schritt 5: Distribution starten und einrichten</strong></h3>
<ul>
<li><p>Starte deine Distribution (z. B. <strong>Ubuntu</strong>) über das Startmenü.</p>
</li>
<li><p>Richte deinen Benutzer und dein Passwort ein.</p>
</li>
</ul>
<hr>
<h3 id="📑-zusammenfassung" class="atx">📑 <strong>Zusammenfassung</strong></h3>

Schritt | Was wird gemacht?
-- | --
1️⃣ | Windows-Version prüfen
2️⃣ | Optional: Windows-Features aktivieren
3️⃣ | WSL installieren (mit/ohne bestimmte Distribution)
4️⃣ | WSL-Kernel aktualisieren
5️⃣ | Distribution starten und einrichten


<hr>
<p>💡 <strong>Bonus-Tipp</strong>:<br>Wenn du dir den Aufwand sparen möchtest, kannst du auch einfach <code>wsl --install</code> nutzen – Windows erledigt die Features-Aktivierung automatisch (aber ich empfehle die manuelle Aktivierung, um sicher zu sein, dass alles sauber läuft). 😉</p>
<hr>
<p>Möchtest du, dass ich dir dazu ein <strong>komplettes WSL-Setup-Skript (PowerShell)</strong> zum Kopieren und Ausführen erstelle? 😊</p>
<!--EndFragment-->
</body>
</html>