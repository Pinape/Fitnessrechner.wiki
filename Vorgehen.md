


### Anfangsphase

Bevor wir überhaupt das richtige Arbeiten an dem Projekt angefangen haben, haben wir uns zunächst als Gruppe organisiert, um das untereinander besser zu regeln und jedem eine allgemeine Aufgabe zugewiesen. Johannes haben wir als Scrum-Chef gewählt, damit einer das große Ganze im Blick hat. Für das grundlegende Design sind Svenja und Katharina als Zuständige ausgesucht wurden. Um Git und das Deployment des Projekts kümmert sich Lisa, den E-Mail-Verkehr übernimmt Katharina und Andrea pflegt die User-Stories und das Wiki.

Zusätzlich zu den Sprint-Reviews haben wir uns auch entschlossen Eigenständig zwischendurch kleine Call-Runden zu machen, um einfach eventuelle Fragen untereinander, Schwierigkeiten und einfach den aktuellen Stand zu besprechen.

### Arbeit am Projekt

Als erstes haben wir natürlich erstmal besprochen welche Grundfunktionen wir in unserem Fitnessrechner haben wollen und haben recherchiert, was unsere Möglichkeiten so sind. Dabei sind wir auf die Harris-Benedict-Formel gestoßen, womit man seinen Grund- und Leistungsumsatz ausrechnen kann. Ideal als Fitnessrechner. Dazu haben wir noch einen Wasserbedarfsrechner genommen, uns aber gegen einen BMI-Rechner entschieden, da das schon ein sehr veraltetes Konzept ist.

Auf dieser Grundlage haben wir dann die Harris-Benedict-Formel genauer unter die Lupe genommen und recherchiert, welche Werte sinnvoll sind, ab wann Werte nicht mehr valide sind, etc. 

Bevor wir dann mit Java-Script überhaupt angefangen haben, wurde erstmal der Grundriss, den wir uns vorgestellt haben, grob in XD erstellt, dann in HTML und CSS umgesetzt und ein Deployment-Script geschrieben. Danach haben wir unsere User-Stories angelegt und mit Java-Script für den Kalorienrechner angefangen.

Nachdem die Tests nicht so liefen, wie sie sollten, musste der Code für den Kalorienrechner erstmal umgeschrieben werden. Daraufhin haben wir die Funktionen ausgelagert, weshalb die Tests wieder nicht richtig funktionierten. Nach der Vorlesung am 12. Dezember wurden nochmal geklärt, was genau gemacht werden musste, woraufhin der Code noch einmal angepasst wurde, um die Tests beim Kalorienrechner zum laufen zu bringen. 

Auf Grundlage des Kalorienrechners wurde dann auch der Wasserrechner angelegt und die Tests dafür geschrieben. Bis auf einen Test funktionierten hier alle. 

Nachdem die Funktionen nun alle an sich richtig funktionierten, machten wir uns daran, das Design zu verbessern. Dafür wurden Illustrationen für die Startseite (ein Apfel für den Kalorienrechner und Wasserflaschen für den Wasserbedarfsrechner) und die Aktivitätslevel (für jedes Geschlecht und Level jeweils eine Illustration) im Dropdownmenü des Kalorienrechners. Die Bilder der Startseite wurden via Javascript eingefügt, die Bilder für die Aktivitätslevel ebenfalls über eine Javascript-Funktion, die die Source der Bilder im HTML-Code je nach Auswahl austauscht. 

Der Letzte Schritt unserer Arbeit am Fitnessrechner waren nun noch die Frontendtests und die Einbindung des Webpacks.

