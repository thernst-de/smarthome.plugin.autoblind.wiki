# Erweiterte Protokollierung
Die Suche nach Problemen mit den Bedingungsgruppen des AutoBlind Plugins mit Hilfe des normalen smarthomeNG Protokolls ist problematisch, da dort im Info/Debug-Modusl viele andere Meldungen in das Log geschrieben werden. Daher wurde im Plugin eine erweiterte Protokollierung integriert.

Die erweiterte Protokollierung schreibt eine separate Protokolldatei pro Tag und Objekt. Dies ist besonders nützlich wenn der/die Mitbewohner(in) Freitags Abends beiläufig erwähnt, dass "die Jalousien im Kinderzimmer am Montag irgendwie seltsam gefahren sind".  Sofern die erweiterte Protokollierung aktiv ist, kann man nun in der Protokolldatei des Kinderzimmers von Montag schauen wie (log_level "Info") und warum (log_level "Debug") die Jalousien angesteuert wurden.

Die Dateinamen der Protokolldateien bestehen aus dem Datum und der Id des Objekt-Items. Punkte im Objekt-Item werden durch Unterstriche ersetzt, z. B. "2015-05-15-raum1_jalousie.log"

Die erweiterte Protokollierung wird über drei Parameter der Plugin-Konfiguration gesteuert:

__log_level(optional):__  
_Erweiterte Protokollierung: Loglevel (0: aus, 1: Info, 2: Debug_

Die erweiterte Protokollierung wird über das Setzen des Loglevels auf 1 (Info) oder 2 (Debug) aktiviert. Wenn der Parameter nicht angegeben ist, ist die erweiterte Protokollierung deaktiviert.

__log_directory (optional):__  
_Erweiterte Protokollierung: Verzeichnis für die Protokolldateien_

Die Logdateien der erweiterten Protokollierung werden in das hier angegebene Verzeichnis geschrieben.   
Wenn der angegebene Verzeichnisname mit "/" beginnt wird er als absoluter Verzeichnisname behandelt. Alle anderen Verzeichnisnamen werden als Unterverzeichnisse des smarthomeNG Basisverzeichnisses behandelt. 
Das angegebene Verzeichnis wird angelegt, wenn es nicht existiert.  
Wenn hier kein abweichendes Verzeichnis angegeben ist, wird das Verzeichnis `<smarthome_base_directory>/var/log/AutoBlind/` verwendet.

__log_maxage (optional):__  
_Erweiterte Protokollierung: Anzahl der Tage, nach der die Dateien im Verzeichnis "`log_directory`" wieder gelöscht werden sollen_

Alte Protokolldateien können nach einer bestimmten Zeit automatisch gelöscht werden. Diesen Parameter wird die Anzahl der Tage festgelegt, nachdem die Dateien gelöscht werden sollen. Das Löschen ist ausgesetzt solange der Parameter den Wert 0 hat. Wenn der Parameter auf einen anderen Wert gesetzt wird, wird das Alter der Dateien im Protokollverzeichnis "`log_directory`" täglich geprüft und überalterte Dateien werden gelöscht.  
__Wichtig:__ Die Löschfunktionalität prüft und löscht alle Dateien im Protokollverzeichnis, ob sie Protokolldateien sind oder nicht. Daher sollten keine anderen Dateien in diesem Verzeichnis abgelegt werden!
