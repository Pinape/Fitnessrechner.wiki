Dieses Projekt war für uns alle das erste Mal, dass wir mit Javascript gearbeitet haben, daher sind während der Arbeit daran natürlich auch einige Probleme aufgetreten, die es zu lösen galt. 

## Generelles

Ein generelles Problem war einfach das reinkommen in Javascript, da wir noch nie damit gearbeitet haben. Auch sich erneut in die allgemeine Programmierlogik sich reinzufuchsen und wieder ein Verständnis für die Struktur zu bekommen, da das auch lange kein Thema mehr in unseren Kursen war, war anfangs nicht ganz leicht.

In dem Zusammenhang zu recherchieren war nicht ganz einfach. Wenn man eine Funktion gebraucht hat oder irgendwas machen will, aber nicht genau weiß, wie es machbar ist oder es schon eine bestimmte Funktion dafür gibt, war oft zeitaufwendig und schwierig. Erstmal etwas zu finden was klappt, war problematisch. Oft waren die Lösungen veraltet oder einfach unschön. Generell auch überhaupt erstmal herausfinden, nach was genau man suchen muss oder wo, um eine Lösung zu finden, war auch nicht selten eine Herausforderung.

## Testing

Eine große Hürde war insgesamt auch das Testing. Das und die Mechanik dahinter erstmal zu verstehen, was man da machen muss und wie man Fehler ausgibt war ziemlich problematisch. Hier war dann auch die Fehlersuche oft schwierig, warum ein Fehler ausgegeben wir und wie man ihn behebt. 

## Design

Designtechnisch stellte sich die Herausforderung, dass nicht alle CSS-Anweisungen auch von allen Browsern übernommen werden, weshalb wir mit Webkits arbeiten mussten. Auch dass der Blur-Effekt beim Hovern auf der Index-Seite die Inhalte zunächst verschoben hat, war nicht einfach zu lösen. Den Transition-Effekt der Hintergrundbilder, je nachdem über welches Element man auf der Index-Seite hovert, korrekt darzustellen erwies sich als eine größere Hürde als erwartet. 
Auf der Kalorienrechner-Seite erwies sich auch das einbinden der Illustrationen für die Aktivitätslevel als überaus problematisch und wir haben lange daran gearbeitet, bis wir schließlich den Dozenten für Hilfe kontaktieren mussten. Danach war das Problem recht schnell und einfach gelöst.

##  InputOhneE

Beim Formular, sowohl beim Kalorien- als auch beim Wasserbedarfsrechner, ist es zum Problem gekommen, dass es zusätzlich zu den Zahlen auch "E" als einen Zahlen-Input sieht und dies mit einer extra Javascript-Datei gelöst werden musste. Hier musste jeweils für den Kalorienrechner und den Wasserbedarfsrechner eine Datei angelegt werden, damit es funktioniert. Diese Funktion sehr schwierig zu testen ist, haben wir dies nicht gemacht.