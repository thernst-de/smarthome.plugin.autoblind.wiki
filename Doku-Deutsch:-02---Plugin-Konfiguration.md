##Konfiguration##
 
###Eintrag in plugin.conf###
Um das AutoBlind Plugin zu verwenden müssen die folgenden Zeilen in die plugin.conf Datei der smarthome.py Installation eingetragen werden.

    [autoblind]
        class_name = AutoBlind
        class_path = plugins.autoblind
        #startup_delay_default = 10
        #suspend_time_default = 3600
        #laststate_name_manually_locked = Manuell gesperrt
        #laststate_name_suspended = Ausgesetzt bis %X
        #log_level = 0
        #log_directory = var/log/AutoBlind/
        #log_maxage = 0

Auskommentierte Attribute sind Vorgabewerte, die nach den eigenen Bedürfnissen angepasst werden können.

Name                  | Beschreibung
--------------------- | -----------
startup_delay_default | Vorgabewert für die Verzögerung des ersten Durchlaufs nach dem Start von smarthome.py
suspend_time_default  | Vorgabezeit zur Unterbrechung der automatischen Steuerung nach manuellen Aktionen (Sekunden)
laststate_name_manually_locked | Text der als "laststate_name" angezeigt wird, wenn die Automatik manuell gesperrt wurde.
laststate_name_suspended | Text der als "laststate_name" angezeigt wird, wenn die Automatik nach manuellen Aktionen zeitweise unterbrochen wurde. Der angegebene Text wird als Basis für die Funktion time.strftime verwendet, die die Endzeit der unterbrechung einfügt. Siehe auch [strftime() and strptime() Behavior](https://docs.python.org/3/library/datetime.html#strftime-strptime-behavior) für weitere Informationen zur Zeitformatierung
log_level             | Erweiterte Protokollierung: Loglevel (0: aus, 1: Info, 2: Debug
log_directory         | Erweiterte Protokollierung: Verzeichnis für die Protokolldateien (Verzeichnis muss existieren!)
log_maxage            | Erweiterte Protokollierung: Anzahl der Tage, nach der die Dateien im Verzeichnis `log_directory` wieder gelöscht werden sollen.

###Erweiterte Protokollierung###
Die Suche nach Problemen mit den Bedingungssets des AutoBlind Plugins mit Hilfe des normalen smarthome.py Protokolls ist problematisch, da dort im Info/Debug-Modusl viele andere Meldungen in das Log geschrieben werden. Daher wurde im Plugin eine erweiterte Protokollierung integriert.

Die erweiterte Protokollierung schreibt eine separate Protokolldatei pro Tag und Objekt. Dies ist besonders nützlich wenn der/die Mitbewohner(in) Freitags Abends beiläufig erwähnen, dass "die Jalousien im Kinderzimmer am Montag irgendwie seltsam gefahren sind".  Sofern die erweiterte Protokollierung aktiv ist, kann man nun in der Protokolldatei des Kinderzimmers von Montag schauen wie (log_level "Info") und warum (log_level "Debug") die Jalousien angesteuert wurden.

Zum Aktivieren der erweiterten Protokollierung muss der Parameter `log_level` in plugin.conf entweder auf ein (log_level "Info") oder auf 2 (log_level "Debug") gesetzt werden.
Über den Parameter `log_directory`kann das Verzeichnis festgelegt werden, in das die Protokolldateien geschrieben werden. Standardmäßig ist dies das Verzeichnis`<smarthome_base_directory>/var/log/AutoBlind/`. Wenn der angegebene Verzeichnisname mit "/" beginnt wird er als absoluter Verzeichnisname behandelt. Alle anderen Verzeichnisnamen werden als Unterverzeichnisse des smarthome.py Basisverzeichnisses behandelt.
Wenn das angegebene Verzeichnis nicht existiert, wird es angelegt.

Die Dateinamen der Protokolldateien bestehen aus dem Datum und der Id des Objekt-Items. Punkte im Objekt-Item werden durch Unterstriche ersetzt, z. B. "2015-05-15-raum1_jalousie.log"

Alte Protokolldateien können nach einer bestimmten Zeit automatisch gelöscht werden. Über den Parameter `log_maxage` wird die Anzahl der Tage festgelegt, nachdem die Dateien gelöscht werden sollen. Das Löschen ist ausgesetzt solange `log_maxage` 0 ist. Wenn `log_maxage` auf einen anderen Wert gesetzt wird, wird das Alter der Dateien im Protokollverzeichnis `log_directory` täglich geprüft und überalterte Dateien werden gelöscht. Wichtig: Die Löschfunktionalität prüft und löscht alle Dateien im Protokollverzeichnis, ob sie Protokolldateien sind oder nicht. Daher sollten keine anderen Dateien in diesem Verzeichnis abgelegt werden!