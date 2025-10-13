### 5. Einführung Webscraping

In den vorherigen Abschnitten haben Sie gesehen, wie Sie (mehrsprachige) Daten bearbeiten und manipulieren können. Aber woher bekommt man solche Daten? Im [Abschnitt 2.5 ]([[2.5 OPUS Corpora ‐ eine wichtige Quelle für mehrsprachige Korpora · mkappus1/datenmanagement-mt-25 Wiki · GitHub](https://github.com/mkappus1/datenmanagement-mt-25/wiki/2.5-OPUS-Corpora-%E2%80%90-eine-wichtige-Quelle-f%C3%BCr-mehrsprachige-Korpora)](https://github.com/mkappus1/datenmanagement-mt-25/wiki/2.5-OPUS-Corpora-%E2%80%90-eine-wichtige-Quelle-f%C3%BCr-mehrsprachige-Korpora))haben Sie schon eine wichtige Quelle kennengelernt, das Korpus Repository OPUS. Eine andere offensichtliche Quelle sind parallele mehrsprachige Webseiten, in den nächsten Abschnitten werden Sie Methoden kennen lernen, mit denen Sie Daten von solchen Webseiten effizient herunterladen können. 

> Diese Methoden können Sie natürlich im Zusammenhang mit Übersetzungstechnologien anwenden sondern auch für die Erstellung von Korpora für andere Forschungs- und Analyseprojekte.

Viele dieser Methoden fallen unter das sogenannte _Webscrpaing_

> Webscraping bezeichnet das automatisierte Herunterladen und Extrahieren von Inhalten aus Webseiten, um diese Daten für weitere Verarbeitungsschritte nutzbar zu machen. Im Datenmanagement für die maschinelle Übersetzung (MT) bedeutet das konkret, dass Texte oder Terminologien aus öffentlich zugänglichen Webseiten gesammelt werden, um Textkorpora, Terminologielisten oder Übersetzungsbeispiele zu erstellen.


Dabei werden wir nacheinander folgende Schritte und Methoden unter die Lupe nehmen 🔍 

- Download einzelner Seiten mit "Bordmitteln"
- Umwandeln der Inhalte ins Textformat
- Exkurs: Installieren von Python im Terminal (MAc) und unter WSL
- Herunterladen von mehreren Seiten 
  - Sitemaps
  - verschiedene Scraping Algorithmen und Anwendungen.
    

Als Anwendungsbeispiel für diesen Abschnitt stellen Sie sich vor, Sie sollten ein zwei- oder mehrsprachiges Korpus zum Thema _Gesundheit_ (mit Fokus auf die Schweiz erstellen). Die Inhalte sollen später als Grundlage für TMs, für Trainingsdaten für MT-Systeme oder für die Termextraktion verwendet werden können. Ein geeignetes Basisformat dafür könnten Textdateien sein, bei denen jeder Satz, jedes Segment auf einer eigene Ziele erscheint.

Eine erste Adresse für solche Daten könnte in der Schweiz das [[Bundesamt für Gesundheit BAG](https://www.bag.admin.ch/de)](https://www.bag.admin.ch/de) sein, das auf seiner Webseite Inhalte in den drei "grossen" Landessprachen und in geringerem Umfang auch auf Englisch bereitstellt.

[Download einzelner Seiten mit Bordmitteln]()