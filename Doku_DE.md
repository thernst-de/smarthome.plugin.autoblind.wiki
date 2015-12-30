#Das AutoBlind Plugin für smarthome.py#
##Inhalt##
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Grundsätzliches](#grunds%C3%A4tzliches)
  - [Funktionalität](#funktionalit%C3%A4t)
  - [Warnung](#warnung)
- [Installation](#installation)
  - [Installation als Git-Submodule](#installation-als-git-submodule)
  - [Installation ohne Git](#installation-ohne-git)
- [Der Datentyp "AbValue"](#der-datentyp-abvalue)
  - [Beispiele](#beispiele)
    - [Angabe des Wertes "100":](#angabe-des-wertes-100)
    - [Übernahme des Werts aus dem Item "test.wert"](#%C3%BCbernahme-des-werts-aus-dem-item-testwert)
    - [Ausführen einer Funktion und verwenden des Rückgabewerts der Funktion](#ausf%C3%BChren-einer-funktion-und-verwenden-des-r%C3%BCckgabewerts-der-funktion)
    - [Verwenden einer Variable des Plugins](#verwenden-einer-variable-des-plugins)
- [Konfiguration des Plugins](#konfiguration-des-plugins)
  - [Eintrag in plugin.conf](#eintrag-in-pluginconf)
  - [Erweiterte Protokollierung](#erweiterte-protokollierung)
- [Die Grundkonfiguration für eine Automatik: Das Objekt-Item](#die-grundkonfiguration-f%C3%BCr-eine-automatik-das-objekt-item)
  - [Grundlegende Einstellungen](#grundlegende-einstellungen)
  - [Einstellungen zum Auslösen der Zustandsermittlung](#einstellungen-zum-ausl%C3%B6sen-der-zustandsermittlung)
- [Zustände: Das Zustands-Item](#zust%C3%A4nde-das-zustands-item)
  - [Bedingungsgruppen](#bedingungsgruppen)
  - [Aktionen](#aktionen)
  - [Items](#items)
  - [Beispiel](#beispiel)
- [Bedingungen](#bedingungen)
  - [Name der Bedingung](#name-der-bedingung)
  - [Grenzwerte](#grenzwerte)
    - [Minimum](#minimum)
    - [Maximum](#maximum)
    - [Bestimmter Wert](#bestimmter-wert)
    - [Negieren](#negieren)
    - [Mindestalter](#mindestalter)
    - [Höchstalter](#h%C3%B6chstalter)
    - [Altersbedingung negieren](#altersbedingung-negieren)
  - [Bereitstellung des aktuellen Werts](#bereitstellung-des-aktuellen-werts)
  - [Beispiel](#beispiel-1)
  - ["Besondere" Bedingungen](#besondere-bedingungen)
    - [time](#time)
    - [weekday:](#weekday)
    - [month](#month)
    - [sun_azimut](#sun_azimut)
    - [sun_altitude](#sun_altitude)
    - [age](#age)
    - [delay](#delay)
    - [random](#random)
    - [laststate](#laststate)
    - [trigger_item, trigger_caller, trigger_source, trigger_dest](#trigger_item-trigger_caller-trigger_source-trigger_dest)
    - [original_item, original_caller, original_source](#original_item-original_caller-original_source)
- [Aktionen](#aktionen-1)
  - [Item auf einen Wert setzen](#item-auf-einen-wert-setzen)
  - [Ausführen einer Funktion](#ausf%C3%BChren-einer-funktion)
  - [Auslösen einer Logikausführung](#ausl%C3%B6sen-einer-logikausf%C3%BChrung)
  - [Alle Items, die ein bestimmtes Attribut haben, auf den Wert dieses Attributs setzen](#alle-items-die-ein-bestimmtes-attribut-haben-auf-den-wert-dieses-attributs-setzen)
  - [Verzögertes Ausführen einer Aktion](#verz%C3%B6gertes-ausf%C3%BChren-einer-aktion)
  - [Beispiel](#beispiel-2)
- [Vorgabezustände verwenden](#vorgabezust%C3%A4nde-verwenden)
    - [Beispiel](#beispiel-3)
- [Vordefinierte Funktionen](#vordefinierte-funktionen)
  - [Winkel zum Nachführen der Jalousielamellen auf Basis des Sonnenstands berechnen](#winkel-zum-nachf%C3%BChren-der-jalousielamellen-auf-basis-des-sonnenstands-berechnen)
  - [Zufallszahl](#zufallszahl)
  - [Shell-Kommando ausführen](#shell-kommando-ausf%C3%BChren)
  - [Wert einer Variable ermitteln](#wert-einer-variable-ermitteln)
  - [Item-Id relativ zum Objekt-Item ermitteln](#item-id-relativ-zum-objekt-item-ermitteln)
  - [Suspend-Ende in einen Text einsetzen](#suspend-ende-in-einen-text-einsetzen)
- [Variablen](#variablen)
- [Vollständiges Beispiel](#vollst%C3%A4ndiges-beispiel)
- [Zusatzfunktionen für eval](#zusatzfunktionen-f%C3%BCr-eval)
  - [Beispiel](#beispiel-4)
  - [Nutzung mit Item "[autoblind]"](#nutzung-mit-item-autoblind)
- [Zusätzliche Kommandos für das CLI Plugin](#zus%C3%A4tzliche-kommandos-f%C3%BCr-das-cli-plugin)
- [Lösungen für konkrete Anwendungen](#l%C3%B6sungen-f%C3%BCr-konkrete-anwendungen)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->
#Grundsätzliches#
##Funktionalität##
Über zusätzliche Items in den items/*.conf-Dateien können Objekte definiert werden, die eine beliebige Anzahl benutzerdefinierter Zustand haben. Jeder Zustand kann Sets von Einstiegs- und Ausstiegsbedingungen haben, sowie diverse Aktionen auslösen, wenn der Zustand aktiv wird. In regelmäßigen Intervallen werden die Zustände für jedes Objekt geprüft.

- Wenn die Ausstiegsbedingungen des aktuellen Zustands nicht erfüllt sind bleibt das Objekt im aktuellen Zustand.
- Wenn der aktuelle Zustand verlassen werden kann werden alle Zustände in der Reihenfolge, in der sie in der Konfigurationsdatei definiert sind, abgeprüft.
- Der erste Zustand bei dem eine Gruppe Einstiegsbedingungen vollständig erfüllt ist, wird zum aktuellen Zustand. Die Aktionen, die für diesen Zustand definiert sind, werden ausgeführt.
- Wenn kein passender Zustand gefunden wird passiert nichts. Das Objekt verbleibt im vorherigen Zustand.

Die folgenden Bedingungen können Teil der Bedingungsgruppen sein:

- Tageszeit (Minimum, Maximum, Wert)
- Wochentag (Minimum, Maximum, Wert)
- Azimut der Sonne (Minimum, Maximum, Wert)
- Altitude der Sonne (Minimum, Maximum, Wert)
- Alter des aktuellen Zustands (Minimum, Maximum, Wert)
- Wartedauer beim Verlassen des aktuellen Zustands (Minimum, Maximum, Wert)
- Zufallszahl (Minimum, Maximum, Wert)
- Vorheriger Zustand (Wert)
- Trigger-Objekt, dass die Zustandsermittlung ausgelöst hat

Zusätzlich können beliebige Items als Bedingungen geprüft werden (Minimum, Maximum oder Wert)

Der ursprüngliche Zweck dieses Plugins war es, Jalousien zu steuern. Mit den steigenden Anforderungen hat es sich jedoch zu einem Plugin entwickelt, mit dem nahezu alles gesteuert werden kann. Im Prinzip ist es ein [endlicher Automat](https://de.wikipedia.org/wiki/Endlicher_Automat).

##Warnung##
__Wichtig:__
__Es ist nicht empfehlenswert das AutoBlind Plugin für sicherheitsrelevante Zustände, wie zum Beispiel das Hochfahren von Jalousien bei zu viel Wind, zu verwenden. Sicherheitsrelevante Funktionen müssen so einfach wie möglich aufgebaut sein. Es wird daher dringend dazu geraten, solche Funktionen unabhängig von smarthome.py und dem AutoBlind Plugin zu realisieren. Für das Hochfahren von Jalousien bei Windalarm beispielsweise sollte die Sperrfunktionalität verwendet werden, über die alle aktuellen Jalousieaktoren verfügen!__

#Installation#
Das Plugin wird in einem Repository auf GitHub zur Verfügung gestellt. Es gibt zwei Möglichkeiten zur Installation:

##Installation als Git-Submodule###
Wenn man bereits das smarthome.py-Repository von GitHub geklont hat, kann man das AutoBlind-Plugin als submodule in das eigene smarthome.py repository einbinden:

    cd [smarthome.py Basisverzeichnis]/plugins
    git submodule add https://github.com/i-am-offline/smarthome.plugin.autoblind.git autoblind
    cd autoblind
    git checkout master

Man kann nun alle erforderlichen Aktionen (wie fetch, pull, checkout, ...) im Submodul ausführen, wenn man innerhalb des plugins/autoblind Verzeichnis ist

Siehe auch [Git-Tools-Submodules](https://git-scm.com/book/de/v1/Git-Tools-Submodule) für weitere Informationen zu git Submodulen.

Wenn man das AutoBlind Plugin als Submodul hinzugefügt hat, muss das Submodul nach dem Clonen des eigenen Repositories noch aktualisiert werden:
`git submodule init` initialisiert alle Submodule, 
`git submodule update` aktualisiert alle Submodule auf die hinterlegte Version

##Installation ohne Git##
Wenn man kein Git nutzt, kann man das Plugin aus dem [GitHub Repository](https://github.com/i-am-offline/smarthome.plugin.autoblind) herunterladen. Die Zip-Datei muss dann entpackt und die Dateien nach [smarthome.py Basisverzeichnis]/plugins/autoblind kopiert werden.

Beim Herunterladen von GitHub muss man darauf achten, aus welchem Zweig ("Branch") man das Plugin herunterläd. In den einzelnen Zweigen liegen unterschiedliche Entwicklungsstände des Plugins. Die wichtigsten Zweige sind:

* __develop:__ Entwicklungszweig. Änderungen werden in der Regel hier eingebaut.
* __master:__ Stabilster Zweig mit seltenen Änderungen. Wenn die Version im Entwicklungszweig eine gewisse Reife erreicht hat, werden die Änderungen aus develop in master übernommen.
* __feature/*:__ Zweige zum Austesten bestimmer Funktionalitäten. Änderungen werden entweder in den develop-Zweig übernommen oder wieder verworfen


__Diese Dokumentation orientiert sich am Entwicklungsstand im develop-Zweig.__

#Der Datentyp "AbValue"#
Für viele Attribute im Bereich der Bedingungen und Aktionen wird der Plugin-eigene Datentyp "AbValue" verwendet. Dieser Datentyp ermöglicht die Angabe von Werten auf drei Arten:

- Als statischer Wert:  
  `value: [Wert]` oder nur `[Wert]`

- Als Wert eines Items:  
  `item: [Name des Items, dass den Wert enthält]`
 
- Als Ergebnis einer Funktionsausführung (siehe auch [vordefinierte Funktionen](#vordefinierte-funktionen)):  
  `eval: [Funktion, die den Wert liefert]`
  
- Als Wert einer [Variable](#variablen) des AutoBlind Plugins:  
  `var: [Variablenname]`
 
Attribute, die diesen Datentyp verwenden sind entsprechend gekennzeichnet.

##Beispiele##

###Angabe des Wertes "100":###

        as_set_height = 100
        
oder auch:

        as_set_height = value: 100
        
###Übernahme des Werts aus dem Item "test.wert"###

        as_value_wert = item: test.wert
        
###Ausführen einer Funktion und verwenden des Rückgabewerts der Funktion###

        as_set_lamella = eval:autoblind_eval.sun_tracking()
        
###Verwenden einer Variable des Plugins###

        as_value_laststate = var:current.state_id

#Konfiguration des Plugins#
 
##Eintrag in plugin.conf##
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

__class_name (obligatorisch):__  
_Name der Plugin-Klasse_

Für das AutoBlind Plugin immer "`AutoBlind`"!

__class_path (obligatorisch):__  
_Pfad zur Plugin-Klasse_

Für das AutoBlind Plugin immer "`plugins.autoblind`"!

__startup_delay_default (optional):__  
_Vorgabewert für die Startverzögerung der ersten Zustandsermittlung beim Start von smarthome.py_

Beim Starten von smarthome.py dauert es üblicherweise einige Sekunden, bis alle Items initialisiert sind. Um zu verhindern, dass die erste Zustandsermittlung stattfindet, bevor alle Items ihren Initialwert haben, wird die erste Zustandsermittlung verzögert. Die Dauer der Verzögerung kann bei den Objekt-Items angegeben werden. Wenn bei einem Objekt-Item kein Wert angegeben ist, wird der hier angegebene Standardwert verwendet. Wenn kein abweichender Standardwert in der Plugin-Konfiguration angegeben ist, ist der Vorgabewert 10 Sekunden.

Folgende Werte sind möglich:

_Zahl größer 0:_  
Angabe der Startverzögerung in Sekunden. Während der Startverzögerung sind die Auslöser der Zustandsermittlung inaktiv. Sie werden erst nach Ablauf der Startverzögerung und der ersten Zustandsermittlung aktiviert.

_0:_  
Keine Startverzögerung. Die erste Zustandsermittlung wird direkt nach der Initialisierung des Objekt-Items durchgeführt. Anschließend werden die Auslöser für die Zustandsermittung aktiviert.

_-1:_  
Es wird keine erste Zustandsermittlung durchgeführt. Nach der Initialisierung des Objekt-Items sind alle Auslöser für die Zustandsermittlung aktiv.

__suspend_time_default (optional):__  
_Vorgabezeit zur Unterbrechung der automatischen Steuerung nach manuellen Aktionen_

Nach manuellen Aktionen kann die Automatik für eine bestimmte Zeit Unterbrochen werden. Die Dauer dieser Unterbrechungen kann bei den Objekt-Items angegeben werden. Die Einheit für den Wert sind Sekunden. Wenn bei einem Objekt-Item kein Wert angegeben ist, wird der hier angegebene Standardwert verwendet. Wenn kein abweichender Standardwert in der Plugin-Konfiguration angegeben ist, ist der Vorgabewert 3600 Sekunden (1 Stunde)

__laststate_name_manually_locked (optional):__  
_Text der als "laststate_name" angezeigt wird, wenn die Automatik manuell gesperrt wurde_

Wenn hier kein abweichender Text angegeben ist, wird als Vorgabewert "Manuell gesperrt" verwendet.

__laststate_name_suspended (optional):__  
_Text der als "laststate_name" angezeigt wird, wenn die Automatik nach manuellen Aktionen zeitweise unterbrochen wurde_

Der angegebene Text wird als Basis für die Funktion time.strftime verwendet, die die Endzeit der unterbrechung einfügt. Siehe auch [strftime() and strptime() Behavior](https://docs.python.org/3/library/datetime.html#strftime-strptime-behavior) für weitere Informationen zur Zeitformatierung
Wenn hier kein abweichender Text angegeben ist, wird als Vorgabewert "Ausgesetzt bis %X" verwendet.

##Erweiterte Protokollierung##
Die Suche nach Problemen mit den Bedingungsgruppen des AutoBlind Plugins mit Hilfe des normalen smarthome.py Protokolls ist problematisch, da dort im Info/Debug-Modusl viele andere Meldungen in das Log geschrieben werden. Daher wurde im Plugin eine erweiterte Protokollierung integriert.

Die erweiterte Protokollierung schreibt eine separate Protokolldatei pro Tag und Objekt. Dies ist besonders nützlich wenn der/die Mitbewohner(in) Freitags Abends beiläufig erwähnt, dass "die Jalousien im Kinderzimmer am Montag irgendwie seltsam gefahren sind".  Sofern die erweiterte Protokollierung aktiv ist, kann man nun in der Protokolldatei des Kinderzimmers von Montag schauen wie (log_level "Info") und warum (log_level "Debug") die Jalousien angesteuert wurden.

Die Dateinamen der Protokolldateien bestehen aus dem Datum und der Id des Objekt-Items. Punkte im Objekt-Item werden durch Unterstriche ersetzt, z. B. "2015-05-15-raum1_jalousie.log"

Die erweiterte Protokollierung wird über drei Parameter der Plugin-Konfiguration gesteuert:

__log_level(optional):__  
_Erweiterte Protokollierung: Loglevel (0: aus, 1: Info, 2: Debug_

Die erweiterte Protokollierung wird über das Setzen des Loglevels auf 1 (Info) oder 2 (Debug) aktiviert. Wenn der Parameter nicht angegeben ist, ist die erweiterte Protokollierung deaktiviert.

__log_directory (optional):__  
_Erweiterte Protokollierung: Verzeichnis für die Protokolldateien_

Die Logdateien der erweiterten Protokollierung werden in das hier angegebene Verzeichnis geschrieben.   
Wenn der angegebene Verzeichnisname mit "/" beginnt wird er als absoluter Verzeichnisname behandelt. Alle anderen Verzeichnisnamen werden als Unterverzeichnisse des smarthome.py Basisverzeichnisses behandelt. 
Das angegebene Verzeichnis wird angelegt, wenn es nicht existiert.  
Wenn hier kein abweichendes Verzeichnis angegeben ist, wird das Verzeichnis `<smarthome_base_directory>/var/log/AutoBlind/` verwendet.

__log_maxage (optional):__  
_Erweiterte Protokollierung: Anzahl der Tage, nach der die Dateien im Verzeichnis "`log_directory`" wieder gelöscht werden sollen_

Alte Protokolldateien können nach einer bestimmten Zeit automatisch gelöscht werden. Diesen Parameter wird die Anzahl der Tage festgelegt, nachdem die Dateien gelöscht werden sollen. Das Löschen ist ausgesetzt solange der Parameter den Wert 0 hat. Wenn der Parameter auf einen anderen Wert gesetzt wird, wird das Alter der Dateien im Protokollverzeichnis "`log_directory`" täglich geprüft und überalterte Dateien werden gelöscht.  
__Wichtig:__ Die Löschfunktionalität prüft und löscht alle Dateien im Protokollverzeichnis, ob sie Protokolldateien sind oder nicht. Daher sollten keine anderen Dateien in diesem Verzeichnis abgelegt werden!

#Die Grundkonfiguration für eine Automatik: Das Objekt-Item#
Für jedes Objekt, dass mit dem AutoBlind Plugin gesteuert werden soll, ist ein Item erforderlich, dass alle Konfigurationsdaten für dieses Objekt enthält. Dieses Item wird aus "Objekt-Item" bezeichnet.
Es können beliebig viele Objekt-Items und damit beliebig viele Automatiken angelegt werden.

##Grundlegende Einstellungen##
Über die folgenden Attribute werden die grundlegenden Einstellungen für eine Automatik festgelegt

    [test]
        [[beispiel]]
            [[[automatik]]]
                type = bool
                as_plugin = active
                name = Ein nettes Beispiel
                as_startup_delay = 10
                as_laststate_item_id = test.beispiel.laststate_id
                as_laststate_item_name = test.beispiel.laststate_name
                as_repeat_actions = true


__type (obligatorisch):__  
_Datentp des Items_  

Für das Objekt-Item muss immer der Datentyp "bool" verwendet werden

__as_plugin (obligatorisch):__  
_Kennzeichnet das Item als Objekt-Item des AutoBlind-Plugins_  

Der Wert dieses Attributs muss zwingend "`active`" sein, damit das Plugin das Item berücksichtigt. Zu Debuggingzwecken kann der Wert dieses Attributs auf einen anderen Wert geändert werden, dadurch wird das Plugin das Objekt ignorieren.

__name (optional):__  
_Name des Items_  

Wenn das Attribut nicht angegeben ist, wird die Id des Items als Name verwendet.

__as_startup_delay (optional):__  
_Startverzögerung der ersten Zustandsermittlung beim Start von smarthome.py_  

Beim Starten von smarthome.py dauert es üblicherweise einige Sekunden, bis alle Items initialisiert sind. Um zu verhindern, dass die erste Zustandsermittlung stattfindet, bevor alle Items ihren Initialwert haben, wird die erste Zustandsermittlung verzögert. Erst nach der ersten Zustandsermittlung werden alle Auslöser und Funktionen vollständig aktiviert. Zustandsermittlungen, die durch Items oder Timer vor Ablauf der Startverzögerung ausgelöst werden, werden nicht durchgeführt.
Die zulässigen Werte für "`as_startup_delay`" sind identisch mit den zulässigen Werten für den Plugin-Parameter "`startup_delay_default`".  
Der Parameter verwendet den [Datentyp AbValue](#der-datentyp-abvalue)

__as_laststate_item_id (optional):__  
_Id des Items, in dem die Id des aktuellen Zustands abgelegt wird_

In das hier angegebene Item wird die Id des aktuellen Zustands abgelegt. Das Item kann mit dem Attribut "`cache = yes`" versehen werden, dann bleibt der vorherige Zustand bei einem Neustart von smarthome.py erhalten. Wenn das Item "`as_laststate_item_id`" nicht angegeben ist, wird der aktuelle Zustand nur im Plugin gespeichert und geht mit einem Neustart von smarthome.py verloren.

Sofern verwendet, sollte das Item für "`as_laststate_item_id`" wie folgt definiert werden

    [test]
        [[beispiel]]
            [[[laststate_id]]]
                type = str
                visu_acl = r
                cache = yes

__as_laststate_item_name (optional):__  
_Id des Items, in dem der Name des aktuellen Zustands abgelegt wird_

In das hier angegebene Item wird der Name des aktuellen Zustands abgelegt. Das Item kann für Displayzwecke verwendet werden. Wenn das Item "`as_laststate_item_name`" nicht angegeben ist, steht der Name des aktuellen Zustands nicht zur Verfügung

Sofern verwendet, sollte das Item für "`as_laststate_item_name`" wie folgt definiert werden

    [test]
        [[beispiel]]
            [[[laststate_name]]]
                type = str
                visu_acl = r
                cache = yes

__as_repeat_actions (optional):__  
_Wiederholen der Aktionen bei unverändertem Zustand_

Im Normalfall werden Aktionen jedesmal ausgeführt wenn der aktuelle Zustand neu ermittelt wurde. Dies ist unabhängig davon, ob sich der Zustand bei der Neuermittlung geändert hat oder nicht. 
Dieses Verhalten kann über die Angabe von "`as_repeat_actions = false`" umgestellt werden. Wenn das Attribut auf "`false`" gesetzt ist, werden Aktionen nur ausgeführt, wenn sich der Zustand tatsächlich geändert hat.
Der Parameter verwendet den [Datentyp AbValue](#der-datentyp-abvalue)

##Einstellungen zum Auslösen der Zustandsermittlung##
Eine Neuermittlung des aktuellen Zustands wird jedesmal durchgeführt, wenn ein Wert für das Objekt-Item geschrieben wird. Somit können die Standardmöglichkeiten von smarthome.py wie "`cycle`", "`crontab`" und "`eval_trigger`" verwendet werden, um die Neuermittlung des aktuellen Zustands auszulösen. 

    [test]
        [[beispiel]]
            [[[automatik]]]
                <...>
                cycle = 300
                crontab = 0 5 * * | 0 6 * * 
                eval_trigger = raum1.licht.decke | raum1.licht.wand

Details zu diesen Attributen können der [smarthome.py Dokumentation](http://mknx.github.io/smarthome/config.html#crontab) entnommen werden.

Um die Konfiguration einfach zu halten, verändert das Plugin einige Einstellungen des Objekt-Items. 
Folgende Erleichterungen werden dabei vorgenommen:

* Es ist nicht erforderlich mit "`cycle`" bzw. "`crontab`" Werte anzugeben. Das AutoBlind Plugin ergänzt diese automatisch, sofern erforderlich. Statt "`cycle = 300=1`" ist es ausreichend, wenn man "`cycle = 300`" angibt.

* Es ist nicht erforderlich das Attribut "`eval = (irgendwas)`" anzugeben, wenn "`eval_trigger`" verwendet wird. Das AutoBlind plugin ergänzt dies automatisch, sofern erforderlich.

* "`crontab = init`" funktioniert nicht für das AutoBlind Plugin. Die Neuberechnung des ersten Zustands nach dem Start von smarthome.py wird über das Attribut "`as_startup_delay`" gesteuert.
 
Es ist auch möglich andere Wege zu verwenden, um den Wert des Objekt-Items zu setzen:

* Zuweisung einer hörenden KNX Gruppenadresse zum Objekt-Item und Senden eines Wertes auf diese Gruppenadresse.

* Setzen des Werts des Objekt-Items aus einer Logik, einer anderen Automatik oder sogar aus der selben Automatik (ggf. mit Verzögerung).

#Zustände: Das Zustands-Item#
Alle Items unterhalb des Objekt-Items beschreiben Zustände des Objekts ("Zustands-Item"). Die Ids der Zustands-Items sind beliebig. Sie werden als Werte für das über "`as_laststate_item_id`" angegebene Item verwendet um den aktuellen Zustand abzulegen.


    [test]
        [[beispiel]]
            [[[automatik]]]
                [[[[day]]]]
                type = foo
                name = Tag
                as_name = eval: sh.eine_funktion()


__type (obligatorisch):__  
_Datentp des Items_  

Für das Zustands-Item muss immer der Datentyp "foo" verwendet werden

__name (optional):__  
_Name des Zustands_  

Der Name des Zustands wird im Protokoll sowie als Wert für das über "`as_laststate_item_name`" angegebene Item verwendet. Wenn kein Name angegeben ist, wird hier ebenfalls die Id des Zustands-Items verwendet.

__as_name (optional):__  
_Ermittlung des Namens des Zustands_  

Über das Attribut "`as_name`" kann der im Attribut "`name`" überschrieben werden. Dies wirkt sich jedoch nur auf den Wert aus, der in das über "`as_laststate_item_name`" angegebene Item geschrieben wird. Im Protokoll wird immer der über das Attribut "`name`" angegebene Wert verwendet.  
Der Parameter verwendet den [Datentyp AbValue](#der-datentyp-abvalue)

##Bedingungsgruppen##
Jeder Zustand kann eine beliebige Anzahl von Bedingungsgruppen haben. Es gibt zwei Typen von Bedingungsgruppen
- **Einstiegsbedingungsgruppen**: Bedingungsgruppen die geprüft werden, wenn der aktuelle Status neu ermittelt wird.
- **Ausstiegsbedingungsgruppen**: Bedingungsgruppen die geprüft werden um zu ermitteln, ob er aktuelle Status verlassen werden darf.

Jede Bedingungsgruppe wird durch ein Item ("Bedingungsgruppen-Item") unterhalb des Zustands-Items abgebildet. Ob ein Bedingungsgruppen-Item eine Einstiegs- oder Ausstiegsbedingung definiert, wird über die Id des Items festgelegt:

- Wenn die Id des Items "enter" ist oder mit "enter_" beginnt handelt es sich um eine Einstiegsbedingungsgruppe. 
- Wenn die Id des Bedingungsgruppen-Items "leave" ist oder mit "leave_" beginnt, handelt es sich um eine Ausstiegsbedingungsgruppe.

Eine Bedingungsgruppe kann beliebig viele Bedingungen umfassen. Bedingungen werden als Attribute im Bedingungsgruppen-Item definiert. Details zu den Bedingungen werden im Abschnitt [Bedingungen](#bedingungen) erläutert.

Die folgenden Regeln kommen zur Anwendung:

- Zustände und Bedingungsgruppen werden in der Reihenfolge geprüft, in der sie in der Konfigurationsdatei definiert sind.

- Eine einzelne Bedingungsgruppe ist erfüllt, wenn alle Bedingungen, die in der Bedingungsgruppe definiert sind, erfüllt sind (UND-Verknüpfung). Einschränkungen, die in der Bedingungsgruppe nicht definiert sind, werden nicht geprüft.

- Ein Zustand kann verlassen werden, wenn eine beliebige der definierten Ausstiegsbedingungsgruppen des Zustands erfüllt ist. Die Prüfung ist mit der ersten erfüllten Ausstiegsbedingungsgruppe beendet (ODER-Verknüpfung). Wenn keine Ausstiegsbedingungsgruppe definiert ist, kann der Zustand immer verlassen werden.

- Ein Zustand kann aktueller Zustand werden, wenn eine beliebige der definierten Einstiegsbedingungsgruppen des Zustands erfüllt ist. Die Prüfung ist mit der ersten erfüllten Einstiegsbedingungsgruppe beendet (ODER-Verknüpfung). Wenn keine Einstiegsbedingungsgruppe definiert ist, kann der Zustand immer aktueller Zustand werden.

- Ein Zustand der weder Einstiegs- noch Ausstiegsbedingungsgruppen hat kann immer aktueller Zustand werden und immer verlassen werden. Solch ein Zustand kann als Default-Zustand am Ende der Zustände definiert werden.


##Aktionen##
Jeder Zustand kann eine beliebige Anzahl an Aktionen definieren. Sobald ein Zustand aktueller Zustand wird werden alle Aktionen des Zustands ausgeführt. Wenn der Zustand bei weiteren Neuberechnungen des aktuellen Zustand aktuell bleibt, werden die Aktionen unter bestimmten Bedingungen erneut ausgeführt. Details zu den Aktionen werden im Abschnitt [Aktionen](#aktionen) erläutert.

##Items##
Bedingungen und Aktionen beziehen sich überlicherweise auf Items. Diese Items müssen auf Ebene des Objekt-Items über das Attribut "`as_item_<Bedingungsname/Aktionsname>`" bekannt gemacht werden.

##Beispiel##

    [test]
        [[beispiel]]
            [[[automatik]]]
                <Allgemeine Objektkonfiguration>
                as_item_height = test.height
                as_item_lamella = test.lamella
                [[[[day]]]]
                    type = foo
                    name = Tag
                    as_set_height = value:0
                    as_set_lamella = value:100
                    [[[[[enter]]]]]
                        <Bedingungen>
                    [[[[[leave]]]]]
                        <Bedingungen>
                [[[[night]]]]
                    type = foo
                    name = Nacht
                    as_set_height = value:100
                    as_set_lamella = value:0    
                    [[[[[enter_todark]]]]]
                        <Bedingungen um den Zustand anzusteuern, wenn es zu dunkel ist>
                    [[[[[enter_tolate]]]]]
                        <Bedingungen um den Zustand anzusteuern, wenn es zu spät ist>
                    [[[[[leave]]]]]
                        <Bedingungen um den Zustand wieder zu verlassen>


__Attribute "`as_item_height`" und "`as_item_lamella`":__  
_Definition der Items, die durch die Aktionen "`as_set_height`" und "`as_set_lamella`" verändert werden_  

Die Items werden durch ihre Item-Id angegeben

__Attribut "`name`":__  
_Name des Zustands_  

Der Name wird in das über "`as_laststate_item_name`" definierte Item geschrieben, wenn der Zustand aktueller Zustand wird. Dieser Wert kann z. B. in einer Visualisierung dargestellt werden.

__Attribute "`as_set_height`" und "`as_set_leave`":__  
_Neue statische Werte für die Items die über "`as_item_height`" und "`as_item_leave`" festgelegt wurden_  

__Untergeordnete Items  "`enter`", "`enter_todark`" und "`enter_tolate`":__  
_Bedingungsgruppen die erfüllt sein müssen, damit ein Zustand aktueller Zustand werden kann_  

__Untergeordnete Items "`leave`" (oder "`leave_<name>`"):__  
_Bedingungsgruppen die erfüllt sein müssen, damit ein Zustand verlassen werden kann, wenn er aktueller Zustand ist_  

#Bedingungen#
Jede Bedingung erfordert drei Dinge:

* Einen Namen der die Bedingung und die zugehörigen Elemente identifiziert
* Grenzwerte um zu prüfen, ob die Bedingung erfüllt ist
* Eine Möglichkeit den aktuellen Wert zu ermitteln, gegen den die Grenzwerte geprüft werden

##Name der Bedingung##
Der Name der Bedingung ist beliebig und wird lediglich zur Benennung der Attribute verwendet. Die Namen aller Attribute, die zu einer Bedingung gehören, folgen dem Muster "`as_<Funktion>_<Bedingungsname>`". Es gibt verschiedene "besondere" Bedingungsnamen, die später erläutert werden.

##Grenzwerte##

Die Grenzwerte einer Bedingung werden in den Bedingungsgruppen definiert. Die folgenden Grenzwerte sind möglich:

###Minimum###

        as_min_<Bedingungsname> = [Wert]
        
Die Bedingung ist erfüllt, wenn der aktuelle Wert großer als das angegebene Minimum ist.
Fur das Attribut wird der [Datentyp AbValue](#der-datentyp-abvalue) verwendet.

###Maximum###

        as_max_<Bedingungsname> = [Wert]
        
Die Bedingung ist erfüllt, wenn der aktuelle Wert kleiner als das angegebene Maximum ist.
Fur das Attribut wird der [Datentyp AbValue](#der-datentyp-abvalue) verwendet.

###Bestimmter Wert###

        as_value_<Bedingungsname> = [Wert]
        
Die Bedingung ist erfüllt, wenn der aktuelle Wert gleich dem angegebenen Wert ist.
Fur das Attribut wird der [Datentyp AbValue](#der-datentyp-abvalue) verwendet.

Für den Fall, dass der Wert aus Festwerten stammt ("`[Wert]`" ist "`value: [Festwert]`") kann auch eine Wertliste angegeben werden:

        as_value_<Bedingungsname> = value:[Wert1]|[Wert2]|(...)[WertN]

In diesem Fall ist die Bedingung erfüllt, wenn der aktuelle Wert in der Wertliste enthalten ist.        

###Negieren###

        as_negate_<Bedingungsname> = True|False
        
Die gesamte Bedingung (Minimum, Maximum und Wert) wird negiert (umgekehrt).
Fur das Attribut wird der Datentyp Boolean verwendet, zulässige Werte sind "true", "1", "yes", "on" bzw. "false", "0", "no", "off"

###Mindestalter###

        as_agemin_<Bedingungsname> = [Wert]
        
Die Bedingung ist erfüllt, wenn das Alter des Items, dass zur Ermittlung des Werts angegeben ist, größer als das angegebene Mindestalter ist.
Fur das Attribut wird der [Datentyp AbValue](#der-datentyp-abvalue) verwendet.

###Höchstalter###

        as_agemax_<Bedingungsname> = [Wert]
        
Die Bedingung ist erfüllt, wenn das Alter des Items, dass zur Ermittlung des Werts angegeben ist, kleiner als das angegebene Höchstalter ist.
Fur das Attribut wird der [Datentyp AbValue](#der-datentyp-abvalue) verwendet.

###Altersbedingung negieren###

        as_negate_<Bedingungsname> = True|False
        
Die Altersbedingung (Mindestalter, Höchstalter) wird negiert (umgekehrt).
Fur das Attribut wird der Datentyp Boolean verwendet, zulässige Werte sind "true", "1", "yes", "on" bzw. "false", "0", "no", "off"

##Bereitstellung des aktuellen Werts##

Der aktuelle Wert kann entweder über ein Item oder über eine Eval-Funktion bereitgestellt werden. Wenn beides angegeben ist wird das Item verwendet und die Eval-Funktion ignoriert.

Der Name des Items, über das der aktuelle Wert abgerufen werden soll, wird auf Ebene des Objekt-Items über das Attribut "`as_item_<Bedingungsname>`" angegeben.
Die Eval-Funktion, über die der aktuelle Wert abgerufen werden soll, wird auf Ebene des Objekt-Items über das Attribut "`as_eval_<Bedingungsname>'" angegeben. Der Bedingungsname in "`as_item_<Bedingungsname>`" bzw. "`as_eval_<Bedingungsname>'" muss mit den Bedingungsnamen in den Bedingungen korrespondieren.

Das sich Altersbedingungen auf das Alter der hinterlegten Items beziehen können "`as_agemin_<Bedingungsname>`", "`as_agemax_<Bedingungsname>`" und "`as_agenegate_<Bedingungsname>`" nur verwendet werden, wenn der aktuelle Wert über ein Item bereitgestellt wird.



##Beispiel##

    [test]
        [[beispiel]]
            [[[automatik]]]
                 <...>
                as_item_height = test.height
                as_item_lamella = test.lamella
                as_item_brightness = test.brightness
                [[[[twilight]]]]
                    type = foo
                    name = Dämmerung
                    as_set_height = value:100
                    as_set_lamella = value:25
                    [[[[[enter]]]]]                   
                        as_min_brightness = 500
                        as_max_brightness = value:1000
                    
                [[[[night]]]]
                    type = foo
                    name = Nacht
                    as_set_height = value:100
                    as_set_lamella = value:0
                    [[[[[enter_todark]]]]]
                        as_max_brightness = 500
                    
                [[[[special]]]]
                    type = foo
                    name = Ein spezielles Bedingungsset
                    as_set_height = value:66
                    as_set_lamella = value:33
                    [[[enter]]]
                        as_min_brightness = item:test.wert
                        as_max_brightness = eval:sh.test.wert() + 500                                                                                         


                          
                          
##"Besondere" Bedingungen##

Das Plugin stellt die Werte für einige "besondere" Bedingungen automatisch bereit. Für diese Bedingungen muss daher kein Item und keine Eval-Funktion zur Ermittlung des aktuellen Werts angegeben werden.
Die "besonderen" Bedingungen werden über reservierte Bedingungsnamen gekennzeichnet. Diese Bedingungsnamen dürfen daher nicht für andere Bedingungen verwendet werden.

Die folgenden "besonderen" Bedingungsnamen können verwendet werden

###time###
_Aktuelle Uhreit_

Die Werte für "`as_value_time`", "`as_min_time`" und "`as_max_time`" müssen im Format "hh:mm" ("<zweistellige Stunde>:<Zweistellige Minute>") angegeben werden. Es wird ein 24 Stunden-Zeitformat verwendet. Beispiele: "08:00" oder "13:37". Um das Ende des Tages anzugeben kann der Wert "24:00" verwendet werden, der für die Prüfungen automatisch zu "23:59:59" konvertiert wird.


###weekday:###
_Wochentag_

0 = Montag, 1 = Dienstag, 2 = Mittwoch, 3 = Donnerstag, 4 = Freitag, 5 = Samstag, 6 = Sonntag

###month###
_Monat | 1 = Januar, ..., 12 = Dezember

###sun_azimut###
_Sonnenstand (Horizontalwinkel)_

Der Azimut (Horizontalwinkel) ist die Kompasrichtung in der die Sonne steht. Der Azimut wird von smarthome.py auf Basis der aktuellen Zeit sowie der konfigurierten geographischen Position berechnet. Siehe auch [Smarthome.py Dokumentation](http://mknx.github.io/smarthome/logic.html#sh-sun) für Voraussetzungen zur Berechnung der Sonnenposition. Beispielwerte: 0 → Sonne exakt im Norden, 90 → Sonne exakt im Osten, 180 → Sonne exakt im Süden, 270 → Sonne exakt im Westen

###sun_altitude###
_Sonnenstand (Vertikalwinkel)_

Die Altitude (Vertikalwikel) ist der Winkel, in dem die Sonne über dem Horizont steht. Die ALtitude wird von smarthome.py auf Basis der aktuellen Zeit sowie der konfigurierten geographischen Position berechnet. Siehe auch [Smarthome.py Dokumentation](http://mknx.github.io/smarthome/logic.html#sh-sun) für Voraussetzungen zur Berechnung der Sonnenposition. Werte: negativ → Sonne unterhalb des Horizonts, 0 → Sonnenaufgang/Sonnenuntergang, 90 → Sonne exakt im Zenith (passiert nur in äquatorialen Bereichen)

###age###
_Zeit seit der letzten Änderung des Zustands (Sekunden)_

Das Alter wird über die letzte Änderung des Items, dass als `as_laststate_item_id` angegeben ist, ermittelt.

###delay###
_Zeit seit der die Ausstiegsbedingungen des Zustands nicht erfüllt sind (Sekunden)_

Die Zeit wird zurückgesetzt, wenn die Einstiegsbedingungen des Zustands erfüllt sind

###random###
_Zufallszahl zwischen 0 und 100_

Wenn etwas zufällig mit einer Wahrscheinlichkeit von 60% passieren soll, kan beispielsweise die Bedingung `max_random = 60` verwendet werden.

###laststate###
_Id des Zustandsitems des aktuellen Status_

Wichtig: Hier muss die vollständige Item-Id angegeben werden

###trigger_item, trigger_caller, trigger_source, trigger_dest###
_item, caller, source und dest-Werte durch die die Zustandsermittlung direkt ausgelöst wurde_

Über diese vier Bedingungen kann der direkte Auslöser der Zustandsermittlung abgeprüft werden, also die Änderung, die smarthome.py veranlasst, die Zustandsermittlung des Autoblind-Plugins aufzurufen.

###original_item, original_caller, original_source
_item, caller, source und dest-Werte durch die die Zustandsermittlung ursprünglich ausgelöst wurde_

Über diese vier Bedingungen kann der ursprüngliche Auslöser der Zustandsermittlung abgeprüft werden. Beim Aufruf der Zustandsermittung über einen "`eval_trigger`" Eintrag wird über "`trigger_caller`" beispielsweise nur "`Eval`" weitergegeben. In den drei "`original_*`" Bedingungen wird in diesem Fall der Auslöser der Änderung zurückverfolgt und der Einstieg in die "`Eval`"-Kette ermittelt.

#Aktionen#
Ähnlich wie Bedingungen benötigen auch Aktionen einen Namen. Der Name ist auch hier beliebig und wird lediglich in der Benennung der Attribute verwendet. Die Namen aller Attribute, die zu einer Bedingung gehören, folgen dem Muster "`as_<Funktion>_<Aktionsname>`".

Im Moment gibt es vier Arten von Aktionen, die ausgeführt werden können:

* Ein Item kann auf einen Wert gesetzt werden
* Eine Funktion kann ausgeführt werden
* Auslösen einer Logikausführung
* Alle Items, die ein bestimmtes Attribut haben, auf den Wert dieses Attributs setzen

Über ein separates Attribut können alle Aktionen auch verzögert ausgeführt werden.

##Item auf einen Wert setzen##

        as_set_<Aktionsname>
  
Das Item, dass verändert werden soll, muss auf Ebene des Objekt-Items über das Attribut "`as_item_<Aktionsname>`" angegeben werden. 

Das Attribut "`as_set_<Aktionsname>`" nutzt den [Datentyp AbValue](#der-datentyp-abvalue). Der Wert, auf den das Item gesezt wird kann dadurch als statischer Wert, als Wert eines Items oder als Ergebnis der Ausführung einer Funktion festgelegt werden.

Es ist möglich eine Minimumabweichung für Änderungen zu definieren. Wenn die Differenz zwischen dem aktuellen Wert des Items und dem ermittelten neuen Wert kleiner ist als die festgelegte Minimumabweichung wird keine Änderung vorgenommen. Die Minimumabweichung wird über das Attribut "`as_mindelta_<Aktionsname>`" auf der Ebene des Objekt-Items festgelegt. Auch hier wird der [Datentyp AbValue](#der-datentyp-abvalue) verwendet

##Ausführen einer Funktion##

        as_run_<Aktionsname> = eval:(Funktion)

Die Angabe ist vergleichbar mit dem Ausführen einer Funktion zur Ermittlung des Werts für ein Item, hier wird jedoch kein Item benötigt. Außerdem wird der Rückgabewert der Funktion ignoriert.

 
##Auslösen einer Logikausführung##

        as_trigger_<Aktionsname>

Um beim Auslösen einen Wert an die Logik zu übergeben, kann dieser Wert im Attribut über die Angabe von `:<Wert>` hinter dem Logiknamen angegeben werden.

__Beispiel:__

        as_trigger_<Aktionsname> = meineLogik:Zu übergebender Wert
        
##Alle Items, die ein bestimmtes Attribut haben, auf den Wert dieses Attributs setzen##

        as_byattr_<Aktionsname>
        
Mit diesem Attribut wird der Name eines anderen (beliebigen) Attributs angegeben. Beim Ausführen werden alle Items herausgesucht, die das angegebene Attribut enthalten. Diese Items werden auf den Wert gesetzt, der dem genannten Attribut in den Items jeweils zugewiesen ist.

__Beispiel:__

        as_byattr_<Aktionsname> = mein_eigenes_Attribut
        
sucht alle Items heraus, bei denen das Attribut "`mein_eigenes_Attribut`" angegeben ist. 
Ein Item

        [dummy1]
            type = num
            mein_eigenes_Attribut = 42
           
wird dann auf "`42`" gesetzt.  
Ein anderes Item

        [dummy2]
            type = str
            mein_eigenes_Attribut = Rums
           
wird gleichzeitig auf "`Rums`" gesetzt.

##Verzögertes Ausführen einer Aktion##

        as_delay_<Aktionsname>
        
Über das Attribut wird die Verzögerung angegeben, nach der die Aktion ausgeführt werden soll. Die Angabe erfolgt in Sekunden oder mit dem Suffix "m" in Minuten.

        as_delay_<Aktionsname> = 30         --> 30 Sekunden
        as_delay_<Aktionsname> = 30m        --> 30 Minuten

Der Timer zur Ausführung der Aktion nach der angegebenen Verzögerung wird entfernt, wenn eine gleichartike Aktion ausgeführt werden soll (egal ob verzögert oder nicht). Wenn also die Verzögerung größer als der "`cycle`" ist, wird die Aktion nie durchgeführt werden, es sei denn "`as_repeat_actions`" ist "`false`".  
Das Attribut "`as_delay_<Aktionsname>`" verwendet den [Datentyp AbValue](#der-datentyp-abvalue)

##Beispiel##

    [test]
        [[beispiel]]
            [[[automatik]]]
                <...>
                as_item_height = test.height
                as_mindelta_height = 10
                as_item_lamella = test.lamella
                as_mindelta_lamella = 5
                [[[[twilight]]]]
                    <...>
                    as_set_height = value:100
                    as_set_lamella = value:25
                [[[[night]]]]
                    <...>
                    as_set_height = value:100
                    as_set_lamella = value:0
                [[[[suntracking]]]]
                    <...>
                    as_set_height = value:100
                    as_set_lamella = eval:autoblind_eval.sun_tracking()
                [[[[logic]]]]
                    <...>
                    as_trigger_logic1 = myLogic:42
                    as_delay_logic1 = 10

#Vorgabezustände verwenden#
Es ist möglich Vorgabezustände in der Konfiguration zu definieren und diese später für konkrete Objekte anzuwenden. Dabei können im konkreten Zustand auch Einstellungen des Vorgabezustands überschrieben werden.

Vorgabezustände werden als Item an beliebiger Stelle innerhalb der Item-Struktur definiert. Es ist sinnvoll, die Vorgabezustände unter eingem gemeinsamen Item zusammenzufassen. Innerhalb der Vorgabezustand-Items stehen die gleichen Möglichkeiten wie in normalen Zustands-Items zur Verfügung. Das dem Vorgabezustands-Item übergeordnete Item darf nicht das Attribut "`as_plugin = active`" haben. Im Item über dem Vorgabezustands-Item können jedoch Items über "`as_item_<Bedingungsname|Aktionsname>`" angegeben werden. Diese stehen in den Vorgabezuständen und in den von den Vorgabezuständen abgeleiteten Zuständen zur Verfügung und müssen so nicht jedes mal neu definiert werden.

Im konkreten Zustands-Item kann das Vorgabezustand-Item über das Attribut

    as_use = <Id des Vorgabezustand-Item>

eingebunden werden. Die Vorgabezustand-Items können geschachtelt werden, dass heißt ein Vorgabezustand kann also selbst wiederum über `as_use` von einem weiteren Vorgabezustand abgeleitet werden. Um unnötige Komplexität und Zirkelbezüge zu vermeiden ist die maximale Tiefe jedoch auf 5 Ebenen begrenzt.

###Beispiel###
                
    [autoblind]
        [[default]]
            <...>
            [[[night]]]
                <...>
                [[[[enter]]]]
                    (...)
                as_set_height = value:100
                as_set_lamella = 0
            [[[dawn]]]
                <...>
                [[[[enter]]]]
                    <...>
                as_set_height = value:100
                as_set_lamella = 25
                
            [[[dusk]]]
                <...>
                [[[[enter]]]]
                    <...>
                as_set_height = value:100
                as_set_lamella = 75
                    
            [[[day]]]
                <...>
                [[[[enter]]]]
                    <...>
                as_set_height = value:0
                as_set_lamella = 100
                                 
    [test]
        [[beispiel]]
            [[[automatik]]]
                <...>
                as_item_height = raum1.raffstore.height
                as_item_lamella = raum1.raffstore.lamella
                [[[[night]]]]
                    as_use = autoblind.default.night
                    [[[[[enter_additional]]]]]
                        <... zusätzliche Einstiegsbedingung ...>
                [[[[dawn]]]]
                    as_use = autoblind.default.dawn
                [[[[dusk]]]]
                    as_use = autoblind.default.dusk
                    [[[[[enter]]]]]
                        <... Änderungen an der Einstiegsbedingung des Vorgabezustands ...>
                [[[[suntracking]]]]
                    (...)
                    as_set_height = value:100
                    as_set_lamella = eval:autoblind_eval.SunTracking()
                [[[[day]]]]
                    as_use = autoblind.default.day
            
Wie hier erkennbar ist werden die Items und die Werte für die Aktionen an unterschiedlichen Stellen festgelegt. Die Items werden im konkreten Objekt-Item definiert, während die Werte im Vorgabezustand festgelegt werden. Analog kann mit Bedingungen verfahren werden.

#Vordefinierte Funktionen#

Das AutoBlind Plugin stellt verschiedene vordefinierte Funktionen zur Verfügung die einfach für "`as_set_<Aktionsname>`" und "`as_run_<Aktionsname>`" Aktionen verwendet werden können. Diese Funktionen sind in einer Klasse enthalten, die bei Bedarf für das Ausführen der Aktion instanziiert wird. Die folgenden Funktionen können verwendet werden:

##Winkel zum Nachführen der Jalousielamellen auf Basis des Sonnenstands berechnen##
 
    autoblind_eval.sun_tracking()
    
##Zufallszahl##
    
    autoblind_eval.get_random_int(min=0,max=255)
    
Über "`min`" und "`max`" kann die kleinste/größte Nummer, die zurückgegeben werden soll, festgelegt werden. "`min`" und "`max`" können weggelassen werden, in diesem Fall sind die Vorgabewerte 0 für `min` und 255 für `max`.

##Shell-Kommando ausführen##

    autoblind_eval.execute(command)
    
Führt das Shell-Kommando "`command`" aus

##Wert einer Variable ermitteln##

    autoblind_eval.get_variable(varname)
    
Liefert den Wert der [Variable](#variablen) "`varname`"

##Item-Id relativ zum Objekt-Item ermitteln##

    autoblind_eval.get_item(subitem_id, parent_level=0)
    
Eine Item-Id relativ zur Item-Id des Objekt-Items wird ermittelt. Über "`parent_level`" kann dabei angegeben werden, wieviele Ebenen oberhalb des Objekt-Items die zurückzuliefernde Item-Id sein soll. "`subitem_id`" ist der letzte Teil der Item-Id, die angefügt wird.

__Beispiele:__  
Ausgehend vom Objekt-Item "`test.beispiel.automatik`":

        autoblind_eval.get_item("subitem") --> test.beispiel.automatik.subitem
        autoblind_eval.get_item("subitem", 0) --> test.beispiel.automatik.subitem
        autoblind_eval.get_item("subitem", 1) --> test.beispiel.subitem
        autoblind_eval.get_item("subitem", 2) --> test.subitem
        autoblind_eval.get_item("subitem", 3) --> subitem
    
##Suspend-Ende in einen Text einsetzen

    autoblind_eval.insert_suspend_time(suspend_item_id, suspend_text="Ausgesetzt bis %X")
    
Das Ende der Suspend-Zeit wird in den Text "`suspend_text`" eingesetzt. Im Text sind daher entsprechende Platzhalter vorzusehen (Siehe [strftime() and strptime() Behavior](https://docs.python.org/3/library/datetime.html#strftime-strptime-behavior)). Wird kein "`suspend_text`" angegeben, so wird als Vorgabewert "Ausgesetzt bis %X" verwendet.

Zur Ermittlung des Endes der Suspend-Zeit muss über "`suspend_item_id`" ein Item angegeben werden, dessen Wert bei Eintritt in den Suspend-Status geändert wird. Über das Alter des Werts in diesem Item wird die bereits abgelaufene Suspend-Zeit bestimmt.

#Variablen#
Mit dem [Datentyp AbValue](#der-datentyp-abvalue) kann auf Variablen des Plugins zugegriffen werden. Derzeit stehen folgende Variablen zur Verfügung:

__item.suspend_time:__  
_Die Suspend-Time des Items_  

__current.state_id:__
_Die Id des Status, der gerade geprüft wird_

__current.state_name:__
_Der Name des Status, der gerade geprüft wird_

#Vollständiges Beispiel#

Zunächst definieren wir ein paar Vorgabezustände:

    [autoblind]
        [[default]]            
            as_item_temperature = weatherstation.temperature
            [[[night]]]
                name = Nacht
                as_set_height = value:100
                as_set_lamella = 0
                [[[[enter]]]]
                    as_max_brightness = 500
                    as_min_time = 09:00
                    as_max_time = 19:00
                    as_negate_time = True
            [[[dawn]]]
                name = Morgendämmerung
                as_set_height = value:100
                as_set_lamella = 25          
                [[[[enter]]]]
                    as_min_brightness = 500
                    as_max_brightness = 1000      
            [[[dusk]]]
                name = Abenddämmerung
                as_set_height = value:100
                as_set_lamella = 75
                [[[[enter]]]]
                    as_min_brightness = 500
                    as_max_brightness = 1000
            [[[suntrack]]]
                name =  Tag (Sonnernstand nachführen)
                [[[[enter]]]]
                    as_min_brightness = 50000
                    as_min_sun_azimut = 140
                    as_max_sun_azimut = 220
                    as_min_sun_altitude = 20
                    as_min_temperature = 25
                 [[[[leave_todark]]]]
                    as_max_brightness = 30000
                    as_min_delay = 1200
                 [[[[leave_azimut]]]
                    as_min_sun_azimut = 140
                    as_max_sun_azimut = 220
                    as_negate_sun_azimut = True                 
            [[[day]]]
                name = Tag (statisch)
                as_set_height = value:0
                as_set_lamella = 100
                             
__Anmerkungen:__
- Keines dieser Items hat das Attribut `as_plugin`.
- Das Item zur Ermittlung der Temperatur ist eine Ebene über den Vorgabezuständen definiert. Bedingungen zu diesem Item können in den Vorgabezuständen, aber auch in den konkreten Zuständen, die die Vorgabezustände importieren, verwendet werden.
- Das Item zur Ermittlung der Helligkeit ist nicht eine Ebene über den Vorgabezuständen definiert. Es muss sichergestellt werden, dass jedes konkrete Objekt, das einen entsprechenden Vorgabezustand definiert, ein Attribut `as_item_brightness` zur Angabe des Items, über das die Helligkeit ermittelt wird, hat. Es ist dabei möglich, das verschiedene konkrete Zustände den gleichen Vorgabezustand importieren, aber unterschiedliche Items zur Ermittlung der Helligkeit definiert haben.
- Einstiegsbedingung "autoblind.default.night.enter": Die Zeitbedingung wird negiert. In diesem Fall kann der Zustand zwischen 19:00 und 09:00 Uhr aktiver Zustand werden, wenn die Helligkeit unter 500 liegt.
- Der Zustand "autoblind.default.suntrack" hat zwei Ausstiegsbedingungen. "leave_todark" ist erfüllt, wenn die Helligkeit für mindestens 1200 Sekunden zu niedrig ist.  "leave_azimut" ist erfüllt, wenn die Sonnenposition außerhalb des angegebenen Bereichs ist, unabhängig von der Helligkeit.
                                 
Nun brauchen wir die Items für den Raffstore, der gesteuert werden soll:

    [test]
        [[beispiel]]
            name = Raffstore Raum 1
            [[[updown]]]
                type = bool
                knx_dpt = 1
                knx_send = 1/1/1
                visu_acl = rw
                enforce_updates = on
            [[[stepstop]]]
                type = bool
                knx_dpt = 1
                knx_send = 1/1/2
                visu_acl = rw
                enforce_updates = on
            [[[height]]]
                type = num
                knx_dpt = 5.001
                knx_send = 1/1/3
                knx_init = 1/1/4
                visu_acl = rw
                cache = on
            [[[lamella]]]
                type = num
                knx_dpt = 5.001
                knx_send = 1/1/5
                knx_init = 1/1/6
                visu_acl = rw
                cache = on
            [[[automatik]]]
                [[[[lock]]]]
                    type = bool
                    knx_dpt = 1
                    knx_send = 1/1/7
                    knx_status = 1/1/8
                    knx_listen = 1/1/7 | 1/0/7
                    visu_acl = rw
                    cache = on
                [[[[suspend]]]]
                    type = bool
                    knx_dpt = 1
                    knx_send = 1/1/9
                    visu_acl = r  
                [[[[laststate_id]]]]
                    type = str
                    visu_acl = r
                    cache = on
                [[[[laststate_name]]]]
                    type = str
                    visu_acl = r
                    cache = on
			
Wir können nun unser spezifisches Autoblind Objekt-Item mit allen erforderlichen untergeordneten Items zur Steuerung dieses Raffstores anlegen
            
                [[[[autoblind]]]]
                    type = bool
                    name = Ein nettes Beispiel
                    as_plugin = active
                    cycle = 300
                    as_lock_item = test.beispiel.auto_lock
                    as_suspend_item = raum1.raffstore.auto_suspend
                    as_suspend_time = 7200
                    as_suspend_watch = raum1.raffstore.updown | raum1.raffstore.stepstop
                    as_laststate_item_id = raum1.raffstore.auto_laststate_id
                    as_laststate_item_name = raum1.raffstore.auto_laststate_name        
                    as_item_height = raum1.raffstore.height
                    as_item_lamella = raum1.raffstore.lamella
                    as_item_presence = raum1.presence
                    as_item_brightness = weatherstation.brightness
                    [[night]]
                        as_use = autoblind.default.night
                        [[[enter_presence]]]
                            as_max_brightness = 750
                            as_min_time = 09:00
                            as_max_time = 19:00
                            as_negate_time = True
                            as_value_presence = True
                        [[[[enter]]]]
                            as_value_presence = False
                                                    
                    [[dawn]]
                        as_use = autoblind.default.dawn
                    [[dusk]]
                        as_use = autoblind.default.dusk            
                    [[suntracking]]
                        as_use = autoblind.default.suntracking
                    [[day]]
                        as_use = autoblind.default.day
            
__Remarks:__
- Das Attribut `as_plugin` ist für das Objekt-Item angegeben
- Der Zustand "night" verwendet den Vorgabezustand, es werden jedoch einige Änderungen vorgenommen:
    - Die Einstiegsbedingungsgruppe "enter" wird um eine weitere Bedingung erweitert
    - Eine weitere Einstiegsbedingungsgruppe "enter_presence" wird hinzugefügt
- In diesem Beispiel wird die Neuermittlung des aktuellen Zustands alle 5 Minuten (300 Sekunden) ausgelöst. Anstatt `cycle` kann auch `crontab` oder `eval_trigger` verwendet werden, um die Neuermittlung des aktuellen Zustands auszulösen.

#Zusatzfunktionen für eval#
Das Plugin enthält zwei Funktionen, die in eval-Bedingungen verwendet werden können, um die Herkunft des eval_triggers zu prüfen:

        is_changed_by(caller, source, changed_by)
        
und        
        
        not_changed_by(caller, source, changed_by)
    
    
    

Die Parameter "`caller`" und "`source`" können direkt aus der eval-Funktion übergeben werden.  
"`changed_by`" enthält eine Liste der zulässigen bzw. nicht zulässigen caller und source-Werte im Format `["<caller1>:<source1>", "<caller2:source2>", (...), "<callerN:sourceN>"]`
Die Caller- und Source Werte in der Liste können jeweils durch "*" ersetzt werden, was gleichbedeutent mit "alle caller" bzw. "alle sources" ist.

Um die Funktion zu nutzen, darf kein Item "[autoblind]" existieren, da sonst "`sh.autoblind`" auf das Item verweist. Existiert hingegen kein solches Item, verweist "`sh.autoblind`" auf die Instanz des AutoBlind-Plugins, das die Methoden enthält!
    
##Beispiel##

    [test]
        [[beispiel]]
            [[[manuell]]]
            type = bool
            eval = not sh.test.beispiel.manuell() if sh.autoblind.not_changed_by(caller, source, ["Init:*", "KNX:1.1.7"]) else sh.test.beispiel.manuell()
            eval_trigger = test.beispiel.move | test.beispiel.stop    

Hier wird der Wert des Items "`test.beispiel.manuell`" bei jeder Änderung von "`test.beispiel.move`" bzw. "`test.beispiel.stop`" invertiert, solange der Auslöser der Änderung nicht die Initialisierung (caller="Init, source egal) oder ein bestimmtes KNX-Gerät (caller="KNX", source="1.1.7" (physische Adresse)) war.
        
##Nutzung mit Item "[autoblind]"##
Wenn ein Item "[autoblind]" existiert, verweist "`sh.autoblind`" auf dieses Item und die zuvor beschriebene Variante kann nicht eingesetzt werden. Sofern auf das Item "[autoblind]" nicht verzichtet werden kann, ist eine Modifikation in smarthome.py erforderlich, um die Funktionen trotzdem nutzen zu können.

Die erforderliche Modifikation ist im GitHub Repository von smarthome.py als [Pull Request 181](https://github.com/mknx/smarthome/pull/181) erfasst. Nach dem Einbau dieses Pull Requests steht eine Methode "`sh.return_plugin(Pluginname)`" zur Verfügung, über die die Instanz des AutoBlind-Plugins ermittelt werden kann.

Geht man diesen Weg muss das obige Beispiel wie folgt angepasst werden:

    [test]
        [[beispiel]]
            [[[manuell]]]
            type = bool
            eval = not sh.test.beispiel.manuell() if sh.return_plugin("AutoBlind").not_changed_by(caller, source, ["Init:*", "KNX:1.1.7"]) else sh.test.beispiel.manuell()
            eval_trigger = test.beispiel.move | test.beispiel.stop              
            
#Zusätzliche Kommandos für das CLI Plugin#
Auf GitHub wurden für smarthome.py zwei Pull-Requests ([181](https://github.com/mknx/smarthome/pull/181) und [182](https://github.com/mknx/smarthome/pull/182)) angelegt. Sofern diese beiden Pull-Requests in smarthome.py eingebaut sind, registriert das AutoBlind-Plugin zwei eigene Kommandos beim CLI-Plugin.

__as_list__  
Zeigt eine Liste der Objekt-Items, für die das AutoBlind-Plugin aktiv ist

__as_detail &lt;Id eines Objekt-Items>__  
Zeigt Details zum Objekt Item

Sofern die beiden Pull-Requests fix in smarthome.py aufgenommen werden, werden diese Kommandos weiter ausgebaut.

#Lösungen für konkrete Anwendungen#
Im Wiki auf GitHub werden Lösungen für konkrete Anwendungen beschrieben.

* [Gemeinsamer Trigger für mehrere Items](Gemeinsamer-Trigger-für-mehrere-Items)
* [Status durchschalten](Status-durchschalten)
* Lock und Suspend per Zustand (noch nicht fertig)
