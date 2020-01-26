## Export der XML Datei:
In der Disag Opticscore Software wird mittels der Funktion Ergbenisse -> XML Daten speichern das Ergebnis im XML Export Ordner abgelegt.

![](https://i.ibb.co/n32B8FM/007.png)

### Konvertierung:
Wenn ihr nun das Powershell Skript "DisagOSS_RwkXml_Converter.ps1" mittels Rechtsklick -> "Mit Powershell" ausführt, werden die XML Dateien in das RWK Onlinemelder Format konvertiert.

**Hinweis:** Es werden nur die XML Dateien mit der Wettkampfart Rundenwettkampf, Ligawettkampf konvertiert. Andere XML Dateien werden bleiben im Verzeichnis.

![](https://i.ibb.co/SPDCbqn/008.png)


Das Skript legt nun einen Unterordnder mit der Bezeichnung "RWK_YY-MM-DD" und Datum an. Darin befindet sich einmal die XML Datei und konvertriete Datei mit der Endung .txt

## Ergebnis der Konvertierung:
### Fehlerfall:
Gab es bei der Konvertierung einen Fehler besitzt die Datei den Prefix "Fehler_Dateinam.txt" Öffnet man die Textdatei sieht man warum die Konvertierung fehlerhaft war. Es wird die Passnummer überprüft, die für den Upload in den Onlinemelder wichtig ist.

![](https://i.ibb.co/X78VsJN/010.png)

### Erfolgsfall:
Gab es keine Problem besitzt die Datei den Name den Orginalnamen der XML nur mit der Endung "Dateiname.txt"

![](https://i.ibb.co/DkVtLg3/009.png)

## Konvertierung automatisieren:
Um die Konvertierung zu automatisieren kann das Powershell Skript "DisagOSS_RwkXml_Thread.ps1" in den Autostart von Windows mitaufgenommen werden. Das Skript wird beim Hochfahren von Windows gestartet und es läuft in einer Schleife die regelmäßig alle paar Sekunden das Verzeichnis überprüft und neue XML Dateien automatisch konvertiert.

