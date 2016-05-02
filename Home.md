# BeeKeeper

Verwalten Sie Ihre Bienen

![BeeKeeper](https://github.com/daknuett/BeeKeeper/wiki/BeeKeeper.png)

## Start

___1. Hinzufügen neuer Völker___

Geben Sie in die Felder über dem "Hinzufügen" Button die 
Werte ein. 

__Tip:__ Größe in Rähmchen erleichtert die Handhabung von Ablegern und Schwärmen.

Sie können die Werte jederzeit ändern, indem Sie auf den Eintrag in der Völkerliste kilcken.

___2. Löschen des Standartvolks___

Wenn Sie das Programm das erste mal starten, befindet sich in der Völkerliste ein Volk mit dem Namen _Testvolk_. Wenn sie Ihre eigenen Völker hinzugefügt haben, können sie es löschen, indem Sie das Volk auswählen und den "Löschen" Button anklicken.

_Auf die gleiche Weise_ können sie Völker löschen, beispielsweise, wenn sie aufgelöst wurden.

___3. Füttern und Behandeln___

Um ein Volk zu füttern, wählen Sie es in der Völkerliste aus.  
Danach geben Sie die gewünschten Werte unter dem Reiter "Füttern" ein:
* in das erste Feld den Namen des Futters
* in das zweite Feld die Menge in kg Zucker (__wichtig__: in kg _Zucker_, da sonst Berechnungen inkonsistent werden)
* in das dritte Feld den Preis pro kg Zucker

Drücken Sie nun den `Hinzufügen`-Button. Das Futter wurde nun ( ohne Rückmeldung ) hinzugefügt.
Wenn Sie die Eingabe überprüfen wollen, können sie das gestrige Datum in die _Gefüttert seit_-Suche eingeben, die sich darunter befindet.

___Mehrere Völker füttern___

Wenn Sie mehrere Völker auf gleich Weise füttern wollen, wählen sie das Erste aus und füttern es, wie oben beschrieben.   
Dann können Sie ___nacheinander___ die anderen Völker auswählen und ( ggf. nach einer Anpassung der Werte) bei jedem den `Hinzufügen-Button` drücken

## Daten verwalten

### Daten sichern

Um Ihre Völker zu sichern ( in einer Sicherungsdatei), legen Sie zunächst In Ihrem Dateisystem eine Datei mit der Endung `.bak`,`.pik` oder `.txt` an.

Dann klicken Sie im Menü `Datei -> Festplatte` an. Daraufhin öffnet sich ein File-Chooser, wählen Sie mit ihm die gewünschte Datei aus und drücken Sie den `Ok`-Button.   
Dann sind alle Ihre Völker in der entsprechenden Datei gesichert.

### Daten laden

Wenn Sie Ihre gesicherten Völker wiederherstellen wollen, wählen Sie `Datei -> Öffnen` aus.  
Im File-Chooser wählen Sie die gewünschte Datei aus und drücken Sie `Ok`. 

### Daten exportieren

Um die Daten zu exportieren, beispielsweise für eine weitere Datenverarbeitung, wählen Sie `Bearbeiten -> Exportieren` aus.

Im sich dann öfnenden Dialog müssen Sie wie folgt verfahren:
* wählen sie das Zielformat im ersten Feld aus:
* XML:
 * Klicken Sie auf den Filechooser-Button
 * Wählen Sie im Filechooser-Dialog den gewünschten Zielordner und drücken Sie `Ok`
 * Drücken Sie `Ok`
 * Die Werte wurden in der Datei gespeichert
* CSV:
 * Klicken Sie auf den Filechooser-Button
 * Wählen Sie im Filechooser-Dialog den gewünschten Ordner aus und drücken Sie `Ok`
 * Drücken Sie `Ok`
 * Die Werte wurden gespeichert
* Die Daten werden gespeichert:
 * XML-Dateien werden mit einem UNIX-Zeitstempel benannt
 * CSV-Dateien werden nach Volkname und Bedeutung benannt

___Empfehlung___: Für Tabellenkalkulationssysteme (wie `LibreOffice Calc` oder `Microsoft Excel`) eignet sich CSV deutlich besser.
