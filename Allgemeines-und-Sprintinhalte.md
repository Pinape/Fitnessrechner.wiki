Welcome to the Fitnessrechner wiki!

## Planung des Projekts --> Grundlegendes, Status, etc...

**URL:** http://git.lisa-okezie.de/

**Besprechungen:** 2-3 mal wöchentlich (telefonieren oder persönlich)

**Allgemeine Aufgabenverteilung (Nicht wer programmiert hat und wer nicht)**
* _Design:_ Svenja + (Katharina)
* _Git + Deployment:_ Lisa
* _GitHub User-Stories / Wiki pflegen:_ Andrea
* _Kommunikation - E-mail-Verkehr:_ Katharina
* _Scrum-Chef:_ Johannes

## Status

Seite ist gestaltet, Dateien deployed und auf der Seite sichtbar.
Kalorienrechner ist implementiert und funktioniert.
Design ist fertig und Illustrationen ebenfalls eingefügt. Die wichtigsten Grundfunktionen sind alle erfolgreich getestet und Webpacks sind implementiert. Projekt ist fertig.


## Sprint #1 | Mi 20.11.19
1. _Design -->_ responsive HTML Seite mit Eingabefeldern 
2. _Deployment -->_ Seite ist unter URL abrufbar

## Sprint #2 | Mi 04.12.19
1. _Testing -->_ Formel testen; Tests fürs Frontend machen (Orientiert am Taschenrechner) 
2. _Funktionalitätsänderungen -->_
   - Bei herausgegebenen Werten "kcal" dahinterschreiben
   - Nicht auf berechnen klicken müssen, Ergebnis soll sofort erscheinen, sobald valide Werte eingegeben wurden
   - "e" als Eingabe unmöglich machen & sicher gehen, dass keine falschen Werte eingegeben werden können
3. Code --> 
   - PAL-Werte nicht mehr im Markup
      - In harrison.js = Objekt namens PAL anlegen, wo die Einträge dastehen (sitting, dahinter die werte)
      - harris.js = PAL an Window anhängen; String aus html geben lassen und konvertieren lassen

## Sprint #3 | Mi 18.12.19

- Dom Tests, Wasserrechner Tests
- Fehlermeldung kleiner machen
- Weniger Schriftarten
- Herausfinden, wieso Schriftarten Leistung fressen
- haben globale Variablen rausgenommen
- inputOhneE.js überarbeitet, disableInvalidKey-Funktion gebaut; Test dafür schreiben
- einen Bundler bauen --> Browserify oder Webpack, Tests werden leichter, über Require?, Schrittweise umbauen: 1. Schritt: Harris-Formel mit Require einbinden und testen, obs geht, dann Schritt für Schritt umbauen, dass es mit Require arbeitet
- evtl. Naming anpassen
- console.logs rausschmeißen und Code aufräumen
- mind. Berechnungsformeln testen; der Rest nur wenn wir es schaffen
- zum Background: nicht direkt Style modifizieren, lieber CSS-Klassen machen und zuweisen
- Bilder nicht über BG, sondern mit Div arbeiten (an die Stelle, wo das Bild hin soll)
