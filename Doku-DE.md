#Das AutoBlind Plugin für smarthome.py#
##Inhalt##
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Funktionalität](#funktionalit%C3%A4t)
  - [Warnung](#warnung)
- [Installation](#installation)
  - [Installation als Git-Submodule](#installation-als-git-submodule)
  - [Installation ohne Git](#installation-ohne-git)
- [Grundsätzliches](#grunds%C3%A4tzliches)
  - [Der Datentyp "AbValue"](#der-datentyp-abvalue)
    - [Beispiele](#beispiele)
  - [Relative Item-Angaben](#relative-item-angaben)
    - [Beispiele](#beispiele-1)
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
- [Zustände zum Sperren und zeitweisen Deaktivieren der Automatik](#zust%C3%A4nde-zum-sperren-und-zeitweisen-deaktivieren-der-automatik)
  - [Sperren](#sperren)
    - ["Lock"-Item](#lock-item)
    - ["Lock"-Zustand](#lock-zustand)
  - [Zeitweises Deaktivieren](#zeitweises-deaktivieren)
    - ["Suspend"-Item](#suspend-item)
    - ["Manuell"-Item](#manuell-item)
    - ["Suspend"-Zustand](#suspend-zustand)
    - ["Dauer der zeitweisen Deaktivierung](#dauer-der-zeitweisen-deaktivierung)
- [Zusätzliche Kommandos für das CLI Plugin](#zus%C3%A4tzliche-kommandos-f%C3%BCr-das-cli-plugin)
- [Vollständiges Beispiel](#vollst%C3%A4ndiges-beispiel)
- [Lösungen für konkrete Anwendungen](#l%C3%B6sungen-f%C3%BCr-konkrete-anwendungen)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->
#Funktionalität#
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

#Grundsätzliches#
##Der Datentyp "AbValue"##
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

###Beispiele###

__Angabe des Wertes "100":__

        as_set_height = 100
        
oder auch:

        as_set_height = value: 100
        
__Übernahme des Werts aus dem Item "test.wert"__

        as_value_wert = item: test.wert
        
__Ausführen einer Funktion und verwenden des Rückgabewerts der Funktion__

        as_set_lamella = eval:autoblind_eval.sun_tracking()
        
__Verwenden einer Variable des Plugins__

        as_value_laststate = var:current.state_id

##Relative Item-Angaben##
Wenn bei den pluginspezifischen Attributen ("`as_*`") Item Ids angegeben werden müssen, so besteht die Möglichkeit, diese Item Ids relativ zum [Objekt-Item](#die-grundkonfiguration-f%C3%BCr-eine-automatik-das-objekt-item) anzugeben.
Relative Item-Angaben werden dadurch gekennzeichnet, dass sie mit einem oder mehreren Punkten ("`.`") beginnen. Ein Punkt steht dabei für die Id des Objekt-Items. Jeder weitere Punkt reduziert die Id des Objekt-Items um den jeweils letzten Teil.

Relative Item-Angaben können auch in [Vorgabezuständen](#vorgabezust%C3%A4nde-verwenden) verwendet werden. Das zugehörige Objekt-Item ist dann jeweils das Objekt-Item, in dem der Vorgabezustand verwendet wird. Dadurch kann in Vorgabezuständen bereits auf Items verwiesen werden, die für jedes AutoBlind Objekt unterschiedlich sind.

Eine solche Angabe kann nur verwendet werden, wenn über ein Attribut ein Item angegeben werden muss. Wenn eine Item-Id als Zeichenkette benötigt wird (beispielsweise als Vergleichswert für "`as_value_laststate`"), kann die eval-Funktion "`get_relative_itemid`" verwendet werden.

###Beispiele###

Das zugehörige Objekt-Item hat die Id "`beispiel.raffstore1.automatik.rules`".

* "`.subitem`" wird zu "`beispiel.raffstore1.automatik.rules.subitem`"
* "`..subitem`" wird zu "`beispiel.raffstore1.automatik.subitem`"
* "`...subitem`" wird zu "`beispiel.raffstore1.subitem`"
* "`....subitem`" wird zu "`beispiel.subitem`"
* "`...subitem.subsubitem`" wird zu "`beispiel.raffstore1.subitem.subsubitem`"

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

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[rules]]]]
                    type = bool
                    name = Automatik Raffstore 1
                    as_plugin = active
                    as_startup_delay = 30
                    as_laststate_item_id = beispiel.raffstore1.automatik.state_id
                    as_laststate_item_name = beispiel.raffstore1.automatik.state_name
                    as_repeat_actions = true
                    as_suspend_time = 7200

__type (obligatorisch):__  
_Datentp des Items_  

Für das Objekt-Item muss immer der Datentyp "bool" verwendet werden

__name (optional):__  
_Name des Items_  

Wenn das Attribut nicht angegeben ist, wird die Id des Items als Name verwendet.

__as_plugin (obligatorisch):__  
_Kennzeichnet das Item als Objekt-Item des AutoBlind-Plugins_  

Der Wert dieses Attributs muss zwingend "`active`" sein, damit das Plugin das Item berücksichtigt. Zu Debuggingzwecken kann der Wert dieses Attributs auf einen anderen Wert geändert werden, dadurch wird das Plugin das Objekt ignorieren.

__as_startup_delay (optional):__  
_Startverzögerung der ersten Zustandsermittlung beim Start von smarthome.py_  

Beim Starten von smarthome.py dauert es üblicherweise einige Sekunden, bis alle Items initialisiert sind. Um zu verhindern, dass die erste Zustandsermittlung stattfindet, bevor alle Items ihren Initialwert haben, wird die erste Zustandsermittlung verzögert. Erst nach der ersten Zustandsermittlung werden alle Auslöser und Funktionen vollständig aktiviert. Zustandsermittlungen, die durch Items oder Timer vor Ablauf der Startverzögerung ausgelöst werden, werden nicht durchgeführt.
Die zulässigen Werte für "`as_startup_delay`" sind identisch mit den zulässigen Werten für den Plugin-Parameter "`startup_delay_default`".  
Der Parameter verwendet den [Datentyp AbValue](#der-datentyp-abvalue)

__as_laststate_item_id (optional):__  
_Id des Items, in dem die Id des aktuellen Zustands abgelegt wird_

In das hier angegebene Item wird die Id des aktuellen Zustands abgelegt. Das Item kann mit dem Attribut "`cache = yes`" versehen werden, dann bleibt der vorherige Zustand bei einem Neustart von smarthome.py erhalten. Wenn das Item "`as_laststate_item_id`" nicht angegeben ist, wird der aktuelle Zustand nur im Plugin gespeichert und geht mit einem Neustart von smarthome.py verloren.

Sofern verwendet, sollte das Item für "`as_laststate_item_id`" wie folgt definiert werden

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[state_id]]]]
                    type = str
                    name = Id des aktuellen Zustands
                    visu_acl = r
                    cache = yes

__as_laststate_item_name (optional):__  
_Id des Items, in dem der Name des aktuellen Zustands abgelegt wird_

In das hier angegebene Item wird der Name des aktuellen Zustands abgelegt. Das Item kann für Displayzwecke verwendet werden. Wenn das Item "`as_laststate_item_name`" nicht angegeben ist, steht der Name des aktuellen Zustands nicht zur Verfügung

Sofern verwendet, sollte das Item für "`as_laststate_item_name`" wie folgt definiert werden

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[state_name]]]]
                    type = str
                    name = Name des aktuellen Zustands
                    visu_acl = r
                    cache = yes

__as_repeat_actions (optional):__  
_Wiederholen der Aktionen bei unverändertem Zustand_

Im Normalfall werden Aktionen jedesmal ausgeführt wenn der aktuelle Zustand neu ermittelt wurde. Dies ist unabhängig davon, ob sich der Zustand bei der Neuermittlung geändert hat oder nicht. 
Dieses Verhalten kann über die Angabe von "`as_repeat_actions = false`" umgestellt werden. Wenn das Attribut auf "`false`" gesetzt ist, werden Aktionen nur ausgeführt, wenn sich der Zustand tatsächlich geändert hat.
Der Parameter verwendet den [Datentyp AbValue](#der-datentyp-abvalue)

__as_suspend_time (optional):__  
_Zeit zur Unterbrechung der automatischen Steuerung nach manuellen Aktionen_  

Nach manuellen Aktionen kann die Automatik für eine bestimmte Zeit Unterbrochen werden. Die Dauer dieser Unterbrechungen wird hier angegeben. Die Einheit für den Wert sind Sekunden. Wenn bei einem Objekt-Item kein Wert angegeben ist, wird der in der Pluginkonfiguration angegebene Standardwert (suspend_time_default) verwendet.
Der Parameter verwendet den [Datentyp AbValue](#der-datentyp-abvalue)

##Einstellungen zum Auslösen der Zustandsermittlung##
Eine Neuermittlung des aktuellen Zustands wird jedesmal durchgeführt, wenn ein Wert für das Objekt-Item geschrieben wird. Somit können die Standardmöglichkeiten von smarthome.py wie "`cycle`", "`crontab`" und "`eval_trigger`" verwendet werden, um die Neuermittlung des aktuellen Zustands auszulösen. 

    [beispiel]
        [[rafffstore2]]
            [[[automatik]]]
                [[[[rules]]]]
                    <...>
                    cycle = 300
                    crontab = 0 5 * * | 0 6 * * 
                    eval_trigger = beispiel.trigger.raffstore | beispiel.raffstore2.automatik.anwesenheit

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


    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[rules]]]]
                    [[[[[Tag]]]]]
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

_*WICHTIGER HINWEIS*_: Ausstiegsbedingungegrupppen sollten nicht mehr verwendet werden. Diese Funktionalität wird in Kürze entfernt.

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

__Wichtiger Hinweis zu Ausstiegsbedingungsgruppen:__   
Ausstiegsbedingungsgruppen verhindern das Verlassen von Zuständen in jedem Fall. Dadurch können ggf. auch wichtigere Zustände wie "Lock" oder "Suspend" nicht erreicht werden! Aus diesem Grund sollten Ausstiegsbedingungsgruppen nicht mehr verwendet werden. Die Unterstützung von Ausstiegsbedingungsgruppen wird in Kürze entfernt.

##Aktionen##
Jeder Zustand kann eine beliebige Anzahl an Aktionen definieren. Sobald ein Zustand aktueller Zustand wird werden alle Aktionen des Zustands ausgeführt. Wenn der Zustand bei weiteren Neuberechnungen des aktuellen Zustand aktuell bleibt, werden die Aktionen unter bestimmten Bedingungen erneut ausgeführt. Details zu den Aktionen werden im Abschnitt [Aktionen](#aktionen) erläutert.

##Items##
Bedingungen und Aktionen beziehen sich überlicherweise auf Items. Diese Items müssen auf Ebene des Objekt-Items über das Attribut "`as_item_<Bedingungsname/Aktionsname>`" bekannt gemacht werden.

##Beispiel##

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[rules]]]]
                    <Allgemeine Objektkonfiguration>
                   
                    [[[[[Tag]]]]]
                        type = foo
                        name = Tag
                        <Aktionen bei Zustand "Tag">
                        [[[[[[enter]]]]]]
                            <Bedingungen>
                        [[[[[[leave]]]]]]
                            <Bedingungen>
                    [[[[[Nacht]]]]]
                        type = foo
                        name = Nacht
                        <Aktionen bei Zustand "Nacht">
                        [[[[[[enter_todark]]]]]]
                            <Bedingungen um den Zustand anzusteuern, wenn es zu dunkel ist>
                        [[[[[[enter_tolate]]]]]]
                            <Bedingungen um den Zustand anzusteuern, wenn es zu spät ist>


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

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[rules]]]]
                    <...>
                    as_item_height = beispiel.raffstore1.hoehe
                    as_item_lamella = beispiel.raffstore1.lamelle
                    as_item_brightness = beispiel.wetterstation.helligkeit
                    [[[[[Daemmerung]]]]]
                        type = foo
                        name = Dämmerung
                        <Aktionen>
                        [[[[[[enter]]]]]]
                            as_min_brightness = 500
                            as_max_brightness = value:1000
                        
                    [[[[[Nacht]]]]]
                        type = foo
                        name = Nacht
                        <Aktionen>
                        [[[[[[enter_todark]]]]]]
                            as_max_brightness = 500
                        
                    [[[[[Sonder]]]]]
                        type = foo
                        name = Ein spezielles Bedingungsset
                        <Aktionen>
                        [[[[[[enter]]]]]]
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

    [beispiel]
        [[raffstore]]
            [[[automatik]]]
                [[[[rules]]]]
                    <...>
                    as_item_height = beispiel.raffstore1.hoehe
                    as_mindelta_height = 10
                    as_item_lamella = beispiel.raffstore1.lamelle
                    as_mindelta_lamella = 5
                    [[[[[Daemmerung]]]]]
                        <...>
                        as_set_height = value:100
                        as_set_lamella = value:25
                        <...>
                    [[[[[Nacht]]]]]
                        <...>
                        as_set_height = value:100
                        as_set_lamella = value:0
                        <...>
                    [[[[[Nachfuehren]]]]]
                        <...>
                        as_set_height = value:100
                        as_set_lamella = eval:autoblind_eval.sun_tracking()
                        <...>
                    [[[[[Sonder]]]]]
                        <...>
                        as_trigger_logic1 = myLogic:42
                        as_delay_logic1 = 10
                        <...>

#Vorgabezustände verwenden#
Es ist möglich Vorgabezustände in der Konfiguration zu definieren und diese später für konkrete Objekte anzuwenden. Dabei können im konkreten Zustand auch Einstellungen des Vorgabezustands überschrieben werden.

Vorgabezustände werden als Item an beliebiger Stelle innerhalb der Item-Struktur definiert. Es ist sinnvoll, die Vorgabezustände unter eingem gemeinsamen Item zusammenzufassen. Innerhalb der Vorgabezustand-Items stehen die gleichen Möglichkeiten wie in normalen Zustands-Items zur Verfügung. Das dem Vorgabezustands-Item übergeordnete Item darf nicht das Attribut "`as_plugin = active`" haben. Im Item über dem Vorgabezustands-Item können jedoch Items über "`as_item_<Bedingungsname|Aktionsname>`" angegeben werden. Diese stehen in den Vorgabezuständen und in den von den Vorgabezuständen abgeleiteten Zuständen zur Verfügung und müssen so nicht jedes mal neu definiert werden.

Im konkreten Zustands-Item kann das Vorgabezustand-Item über das Attribut

    as_use = <Id des Vorgabezustand-Item>

eingebunden werden. Die Vorgabezustand-Items können geschachtelt werden, dass heißt ein Vorgabezustand kann also selbst wiederum über `as_use` von einem weiteren Vorgabezustand abgeleitet werden. Um unnötige Komplexität und Zirkelbezüge zu vermeiden ist die maximale Tiefe jedoch auf 5 Ebenen begrenzt.

##Beispiel##
                
    [beispiel]
        [[default]]
            <...>
            as_item_height = ...hoehe
            [[[Nacht]]]
                <...>
                [[[[enter]]]]
                    (...)
                as_set_height = value:100
                as_set_lamella = 0
            [[[Morgens]]]
                <...>
                [[[[enter]]]]
                    <...>
                as_set_height = value:100
                as_set_lamella = 25
                
            [[[Abends]]]
                <...>
                [[[[enter]]]]
                    <...>
                as_set_height = value:100
                as_set_lamella = 75
                    
            [[[Tag]]]
                <...>
                [[[[enter]]]]
                    <...>
                as_set_height = value:0
                as_set_lamella = 100
                                 
    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[rules]]]]
                    <...>
                    as_item_lamella = beispiel.raffstore1.lamelle
                    [[[[[Nacht]]]]]
                        as_use = beispiel.default.Nacht
                        [[[[[[enter_additional]]]]]]
                            <... zusätzliche Einstiegsbedingung ...>
                    [[[[[Morgens]]]]]
                        as_use = beispiel.default.Morgens
                    [[[[[Abends]]]]]
                        as_use = beispiel.default.Abends
                        [[[[[[enter]]]]]]
                            <... Änderungen an der Einstiegsbedingung des Vorgabezustands ...>
                    [[[[[Nachfuehren]]]]]
                        <...>
                        name = Zusätzlicher Zustand, der nicht aus den Vorgabezuständen kommt
                        as_set_height = value:100
                        as_set_lamella = eval:autoblind_eval.sun_tracking()
                    [[[[[Tag]]]]]
                        as_use = autoblind.default.day

#Vordefinierte Funktionen#

Das AutoBlind Plugin stellt verschiedene vordefinierte Funktionen zur Verfügung die einfach für "`as_set_<Aktionsname>`" und "`as_run_<Aktionsname>`" Aktionen verwendet werden können. Diese Funktionen sind in einer Klasse enthalten, die bei Bedarf für das Ausführen der Aktion instanziiert wird. Die folgenden Funktionen können verwendet werden:

##Winkel zum Nachführen der Jalousielamellen auf Basis des Sonnenstands berechnen##
 
    autoblind_eval.sun_tracking()
    
##Zufallszahl##
    
    autoblind_eval.get_random_int(min,max)
    
Über "`min`" und "`max`" kann die kleinste/größte Nummer, die zurückgegeben werden soll, festgelegt werden. "`min`" und "`max`" können weggelassen werden, in diesem Fall sind die Vorgabewerte 0 für `min` und 255 für `max`.

##Shell-Kommando ausführen##

    autoblind_eval.execute(command)
    
Führt das Shell-Kommando "`command`" aus

##Wert einer Variable ermitteln##

    autoblind_eval.get_variable(varname)
    
Liefert den Wert der [Variable](#variablen) "`varname`"

##Item-Id relativ zum Objekt-Item ermitteln##

    autoblind_eval.get_relative_itemid(subitem_id)
    
Eine Item-Id relativ zur Item-Id des Objekt-Items wird ermittelt. Die Ermittlung erfolgt dabei mit der gleichen Rotine, die zur [relativen Ermittlung von Items]() verwendet wird.

##Item-Wert relativ zum Objekt-Item ermitteln##

    autoblind_eval.get_relative_itemvalue(subitem_id)
    
Der Wert eines Items relativ zur Item-Id des Objekt-Items wird ermittelt. Die Ermittlung erfolgt dabei mit der gleichen Rotine, die zur [relativen Ermittlung von Items]() verwendet wird.
    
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


#Zustände zum Sperren und zeitweisen Deaktivieren der Automatik#
Oftmals ist es wünschenswert die Automatik zu Sperren ("Lock") oder aber die Automatik nach einer manuellen Betätigung für eine bestimmte Zeit zu deaktivieren ("Suspend"). Dies kann über entsprechende "Lock" bzw. "Suspend"-Zustände realisiert werden.

##Sperren##
Die Sperre soll aktiv sein, wenn ein "Lock"-Item den Wert "`true`" hat.

###"Lock"-Item###
Zunächst muss das "Lock"-Item definiert werden

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[lock]]]]
                    type = bool
                    name = Sperr-Item
                    visu_acl = rw
                    cache = on

###"Lock"-Zustand###
Der "Lock"-Zustand geht allen anderen Zuständen vor und wird deshalb als erster Zustand definiert. Zudem muss eine Änderung des "Lock"-Items direkt eine Zustandsermittlung auslösen, das "Lock"-Item wird daher in die Liste der "`eval_trigger`" aufgenommen

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[rules]]]]
                    eval_trigger = <andere Einträge> | beispiel.raffstore.automatik.lock
                    as_item_lock = beispiel.raffstore.automatik.lock
                    [[[[[Lock]]]]]
                        type = foo
                        name = Manuell gesperrt                        
                        [[[[[[enter]]]]]]
                            as_value_lock = true

##Zeitweises Deaktivieren##
Nach einer manuellen Betätigung soll die Automatik für eine bestimmte Zeit deaktiviert werden. Die Zeit soll nach jeder manuellenBetätigung neu anfangen zu laufen.

###"Suspend"-Item###
Zunächst wird ein "Suspend"-Item definiert, dass die Deaktivierung anzeigt und über das die Deaktivierung auch wieder beendet werden kann:

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[suspend]]]]
                    type = bool
                    name = Suspend-Item
                    visu_acl = rw
                    
                    
__Achtung:__ Beim "Suspend"-Item niemals "enforce_updates = yes" setzen! Das führt dazu dass das Setzen des Suspend-Items bei der Initialisierung zu einem endlosen sofortigen Wiederaufruf der Statusermittlung führt!

###"Manuell"-Item###
Das "Manuell" kapselt alle Item-Änderungen, die als manuelle Betätigung gelten sollen. Es wird so angelegt, dass der Wert des Items bei jeder manuellen Betätigung invertiert wird:

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[manuell]]]]
                    type = bool
                    name = Manuelle Bedienung                    
                    eval_trigger = beispiel.raffstore1.aufab | beispiel.raffstore1.step
                    as_manual_invert = true
                    
Das zusätzliche Attribut "`as_manual_invert`" veranlasst das AutoBlind-Plugin, dem Item eine eval-Funktion hinzuzufügen, über die der Wert des Items bei jedem Triggern durch eines der in eval_trigger gelisteten Items invertiert wird. Dies kann man theoretisch auch selbst tun, dann muss statt dem Attribut
    
        as_manual_invert = true
        
in diesem Fall das Attribut

        eval = not sh.beispiel.raffstore1.automatik.manuell()
        
angegeben werden

In bestimmten Fällen ist es erforderlich, das Item-Änderungen, die durch bestimmte Aufrufe ausgelöst werden, nicht als manuelle Betätigung gewertet werden. Hierzu zählt zum Beispiel die Rückmeldung der Raffstore-Position nach dem Verfahren durch den Jalousieaktor.
Hierfür stehen zwei weitere Attribute bereit:

__as_manual_include__  
_Liste der Aufrufe, die als "manuelle Betätigung" gewertet werden sollen_  

__as_manual_exclude__  
_Liste der Aufrufe, die nicht als "manuelle Betätigung" gewertet werden sollen_  

Bei beiden Attributen wird eine Liste von Elementen angegeben. Die einzelnen Elemente bestehen dabei aus dem Aufrufenden ("`Caller`") einem Doppelpunkt und der Quelle ("`Source`"). Mehrere Elemente werden durch "|" getrennt. Für "`Caller`" und "`Source`" kann dabei jeweils auch "*" angegeben werden, dies bedeutet, dass der jeweilige Teil nicht berücksichtigt werd.

Wenn bei der Prüfung festgestellt wird, dass ein Wert über eine Eval-Funktionalität geändert wurde, so wird die Änderung zurückverfolgt bis zur ursprünglichen Änderung, die die Eval-Kette ausgelöst hat. Diese ursprüngliche Änderung wird dann geprüft.

Der Wert von "`Caller`" zeigt an, welche Funktionalität das Item geändert hat. Der Wert von "`Source`" ist Abhängig vom Caller. Häufig verwendete "`Caller`" sind:

* "`Init`": Initialisierung von smarthome.py. "`Source`" ist in der Regel leer
* "`Visu`": Änderung über die Visualisierung (Visu-Plugin). "`Source`" beinhaltet die IP und den Port der Gegenstelle
* "`KNX`": Änderung über das KNX-Plugin. "`Source`" ist die physische Adresse des sendenden Geräts

Wenn "`as_manual_include`" oder "`as_manual_exclude`" angegeben sind, muss "`as_manual_invert`" nicht angegeben werden.

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[manuell]]]]
                    type = bool
                    name = Manuelle Bedienung                    
                    eval_trigger = beispiel.raffstore1.aufab | beispiel.raffstore1.step | beispiel.raffstore1.hoehe | beispiel.raffstore1.lamelle
                    as_manual_exclude = KNX:1.1.42 | Init:*

Hier werden alle Änderungen der Items "beispiel.raffstore1.aufab", "beispiel.raffstore1.step", "beispiel.raffstore1.hoehe" und "beispiel.raffstore1.lamelle" als manuelle Betätigung gewertet, sofern Sie nicht durch das KNX-Gerät mit der physischen Adresse 1.1.42 (dem Jalousieaktor) oder durch die Initialisierung von smarthome.py erfolgt sind.
            
__Erweitertes Logging für das Manuell-Item:__  
Sofern im Manuell-Item die Attribute 'as_manual_include' bzw. 'as_manual_exclude' verwendet werden, ist auch hier eine Protokollierung mittels des erweiterten Loggings möglich. Dazu muss das Item, unter dem das Log geführt wird über das zusätzliche Attribut 'as_manual_logitem' angegeben werden. Hier wird man als Item in der Regel das Manuell-Item angeben:

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[manuell]]]]
                    type = bool
                    name = Manuelle Bedienung                    
                    eval_trigger = beispiel.raffstore1.aufab | beispiel.raffstore1.step | beispiel.raffstore1.hoehe | beispiel.raffstore1.lamelle
                    as_manual_exclude = KNX:1.1.42 | Init:*
                    as_manual_logitem = beispiel.raffstore1.automatik.manuell


###"Suspend"-Zustand###
Der "Suspend"-Zustand geht allen anderen Zuständen bis auf den "Lock"-Zustand vor und wird deshalb als zweiter Zustand hinter dem "Lock"-Zustand definiert. Zudem muss eine Änderung des "Suspend"-Items und des "Manuell"-Items direkt eine Zustandsermittlung auslösen. Die beiden Items werden daher in die Liste der "`eval_trigger`" aufgenommen

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[rules]]]]
                    eval_trigger = <andere Einträge> | beispiel.raffstore.automatik.suspend | beispiel.raffstore.automatik.manuell
                    # "Manuell" Item
                    as_item_manuell = beispiel.raffstore.automatik.manuell
                    # "Suspend" Item
                    as_item_suspend = beispiel.raffstore.automatik.suspend
                    [[[[[Suspend]]]]]
                        type = foo
                        name = Ausgesetzt
                        # Namensermittlung über eval-Funktion
                        as_name = eval:autoblind_eval.insert_suspend_time("beispiel.raffstore.automatik.suspend")
                        # Aktionen:
                        # - "Suspend"-Item setzen
                        as_set_suspend = True
                        
                        # Einstieg in "Suspend": Wenn 
                        [[[[[[enter_manuell]]]]]]
                            # - die Zustandsermittlung über das "Manuell"-Item ausgelöst wurde
                            as_value_trigger_source = beispiel.raffstore.automatik.manuell
                        
                        # Verbleib in "Suspend": Wenn	
                        [[[[[[enter_stay]]]]]]
                            # - wir bereits in "Suspend" sind
                            as_value_laststate = var:current.state_id
                            # - wir weniger 3600 Sekunden im Suspend-Zustand sind
                            as_agemax_suspend = 3600
                            # - das "Suspend"-Item nicht von irgendwo anders auf "False" gesetzt wurde
                            as_value_suspend = True                    

Da jeder andere Zustand automatisch bedeutet, dass wir uns nicht mehr im Zustand "Suspend" befinden, bekommt jeder andere Zustand (auch "Lock"!) die zusätzliche Aktion 

        as_set_suspend = False
            
###Dauer der zeitweisen Deaktivierung###
Die Dauer der zeitweisen Deaktivierung wird in der Plugin-Konfiguration über die Einstellung `suspend_time_default` angegeben. Vorgabewert sind 3600 Sekunden (1 Stunde).
Wenn die Dauer der zeitweisen Deaktivierung für ein einzelnes Objekt-Item abweichend sein soll, kann dort das Attribut

        as_suspend_time = <Sekunden>

angegeben werden

#Zusätzliche Kommandos für das CLI Plugin#
Auf GitHub wurden für smarthome.py zwei Pull-Requests ([181](https://github.com/mknx/smarthome/pull/181) und [182](https://github.com/mknx/smarthome/pull/182)) angelegt. Sofern diese beiden Pull-Requests in smarthome.py eingebaut sind, registriert das AutoBlind-Plugin zwei eigene Kommandos beim CLI-Plugin.

__as_list__  
Zeigt eine Liste der Objekt-Items, für die das AutoBlind-Plugin aktiv ist

__as_detail &lt;Id eines Objekt-Items>__  
Zeigt Details zum Objekt Item

Sofern die beiden Pull-Requests fix in smarthome.py aufgenommen werden, werden diese Kommandos weiter ausgebaut.

#Vollständiges Beispiel#
Ein vollständiges Beispiel findet sich [hier](Example-DE).

#Lösungen für konkrete Anwendungen#
Im Wiki auf GitHub werden Lösungen für konkrete Anwendungen beschrieben.

* [Gemeinsamer Trigger für mehrere Items](Gemeinsamer-Trigger-für-mehrere-Items)
* [Status durchschalten](Status-durchschalten)
