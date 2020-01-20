## Export der XML Datei:
In der Disag Opticscore Software wird mittels der Funktion Ergbenisse -> XML Daten speichern das Ergebnis im XML Export Ordner abgelegt.
Bild007

Konvertierung:
Wenn ihr nun das Powershell Skript "DisagOSS_RwkXml_Converter.ps1" mittels Rechtsklick -> "Mit Powersehll" ausführt, werden die XML Dateien in das RWK Onlinemelder Format konvertiert.

Hinweis: Es werden nur die XML Dateien mit der Wettkampfart Rundenwettkampf, Ligawettkampf konvertiert. Andere XML Dateien werden bleiben im Verzeichnis.

Bild008

Das Skript legt nun einen Unterordnder mit der Bezeichnung "RWK_YY-MM-DD" und Datum an. Darin befindet sich einmal die XML Datei und konvertriete Datei mit der Endung .txt

## Ergebnis der Konvertierung:
Fehlerfall:
Gab es bei der Konvertierung einen Fehler besitzt die Datei den Prefix "Fehler_.txt" Öffnet man die Textdatei sieht man auch warum die Konvertierung fehlerhaft war. 

Erfolgsfall:
Gab es keine Problem besitzt die Datei den Name ".txt"

## Konvertierung automatisieren:
