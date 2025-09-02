# ripgrep (rg) – Spickzettel (Cheatsheet)

### Grundsyntax
rg [OPTIONEN] "REGEX" [DATEI/VERZEICHNIS]

### Häufige Optionen
-n      Zeilennummern anzeigen
-o      Nur den Treffer selbst ausgeben (nicht die ganze Zeile)
-i      Gross-/Kleinschreibung ignorieren
-U      Mehrzeilen-Suche erlauben (DOTALL)
-P      PCRE2 aktivieren (Lookahead, Lookbehind, Lazy Matching)
--json  Ergebnisse im JSON-Format ausgeben

### Beispiele
### 1. Einfach suchen
rg "Patient" datei.txt

### 2. Nur Treffer anzeigen (alle Zahlen)
rg -o '\d+' regex_test.txt

### 3. Rekursiv in allen Dateien suchen
rg "error" logs/

### 4. Inhalte zwischen <seg> und </seg> extrahieren (Mehrzeilen)
rg -U -P '(?s)(?<=<seg>).*?(?=</seg>)' sample.tmx

### 5. Doppelte Wörter finden
rg -P '\b(\w+)\s+\1\b' text.txt

### 6. Case-Insensitive Suche
rg -i "verstehen" regex_test.txt
