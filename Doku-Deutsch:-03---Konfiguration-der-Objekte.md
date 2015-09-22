##Konfiguration der Objekte##

###Grundkonfiguration###
Für jedes Objekt, dass mit dem AutoBlind Plugin gesteuert werden soll, ist ein Item erforderlich, dass alle Konfigurationsdaten für dieses Objekt enthält ("Objekt-Item").
Um dem AutoBlind Plugin mitzuteilen, welche Items Objekt-Items sind, muss das Attribut `as_plugin = active` zum Item hinzugefügt werden. Zu Debuggingzwecken kann der Wert dieses Attributs auf einen anderen Wert geändert werden. Dadurch wird das AutoBlind Plugin das Objekt ignorieren.

Innerhalb des Objekt-Items sind zwei Attribute erforderlich:

    [myFirstAutoBlindControlledObject]
        type = bool
        as_plugin = active

Name           | Beschreibung
-------------- | -----------
type           | Datentyp des Items. Hier "bool" verwenden.
as_plugin      | Markiert dieses Item als AutoBlind Objekt-Item

Zusätzlich können die folgenden optionalen Attribute angegeben werden:

    [myFirstAutoBlindControlledObject]
        <...>
        name = Ein nettes Beispiel
        as_startup_delay = 10
        as_laststate_item_id = raum1.raffstore.auto_laststate_id
        as_laststate_item_name = raum1.raffstore.auto_laststate_name
        

Name                   | Beschreibung | Was passiert wenn das Attribut nicht angegeben ist?
---------------------- | ------------ | -------------------------------------
name                   | Ein Name für das Item | Die Item-Id wird als Name verwendet
as_startup_delay       | Verzögerung beim Start von smarthome.py nach der die erste Ermittlung des aktuellen Status erfolgt (Sekunden). | Der Wert von  `startup_delay_default` in der Plugin Konfiguration wird als Verzögerung beim Start verwendet
as_laststate_item_id   | Id des Items das verwendet wird um die Id des aktuellen Status zu speichern. | Der aktuelle Status wird intern gespeichert und dadurch bei einem Neustart von smarthome.py nicht gesichert.
as_laststate_item_name | Id des Items das verwendet wird um den Namen des aktuellen Status zu speichern. (Dieses Item kann für Displayzwecke verwendet werden) | Der Name des aktuellen Status steht nicht zur Verfügung.

Sofern verwendet, sollten die Items, die für `as_laststate_item_id` und `as_laststate_item_name` verwendet werden, wie folgt definiert sein::

    [raum1]
        [[raffstore]]
            name = Raffstore Raum 1
            [[[auto_laststate_id]]]
                type = str
                visu_acl = r
                cache = on
            [[[auto_laststate_name]]]
                type = str
                visu_acl = r
                cache = on

###Auslösen der Neuermittlung des aktuellen Status###
Die Ermittlung des aktuellen Status wird jedes mal durchgeführt, wenn ein Wert für das Objekt-Item geschrieben wird. Somit können die Standardmöglichkeiten von smarthome.py wie `cycle`, `crontab` und `eval_trigger` verwendet werden, um die Neuermittlung des aktuellen Status auszulösen. 

    [myFirstAutoBlindControlledObject]
        <...>
        cycle = 300
        crontab = 0 5 * * | 0 6 * * 
        eval_trigger = raum1.licht.decke | raum1.licht.wand

Name                  | Beschreibung
--------------------- | -----------
cycle                 | Neuberechnung des Status in regelmäßigen Abständen (im Beispiel alle 300 Sekunden) 
crontab               | Neuberechnung des Status zu bestimmten Zeiten (im Beispiel um 05:00 und 06:00 Uhr)
eval_trigger          | Neuberechnung des Status wenn sich eines der genannten Items ändert

Siehe auch [smarthome.py Dokumentation zu diesen Attributen](http://mknx.github.io/smarthome/config.html#crontab) für weitere Informationen.

Um die Konfiguration einfach zu halten verändert das Plugin die Einstellungen des Objekt-Items, so dass es nicht erforderlich ist, diese für alle Objekt-Items zu setzen:
* Es ist nicht erforderlich mit `cycle` bzw. `crontab`Werte anzugeben. Das AutoBlind Plugin ergänzt diese automatisch, sofern erforderlich.
* Es ist nicht erforderlich das Attribut `eval = (irgendwas)` anzugeben, wenn `eval_trigger` verwendet wird. Das AutoBlind plugin ergänzt dies automatisch, sofern erforderlich.
* crontag = init funktioniert derzeit nicht für das AutoBlind Plugin. Um die Neuberechnung des ersten Status nach dem Start von smarthome.py zu Steuern, kann das Attribut `as_startup_delay` verwendet werden.
 
Es ist auch möglich andere Wege zu verwenden, um den Wert des Objekt-Items zu setzen, beispielsweise durch Zuweisung einer KNX Gruppenadresse und Senden eines Wertes auf diese Gruppenadresse. Auch so wird die Neuermittlung des Status ausgelöst.

__Wichtig:__
__Es ist nicht empfehlenswert das AutoBlind Plugin für sicherheitsrelevante Zustände, wie zum Beispiel das Hochfahren von Jalousien bei zu viel Wind, zu verwenden. Sicherheitsrelevante Funktionen müssen so einfach wie möglich aufgebaut sein. Es wird daher dringend dazu geraten, solche Funktionen unabhängig von smarthome.py und dem AutoBlind Plugin zu realisieren. Für das Hochfahren von Jalousien bei Windalarm beispielsweise sollte die Sperrfunktionalität verwendet werden, über die alle aktuellen Jalousieaktoren verfügen!__

###Sperren der automatischen Steuerung###
Die automatische Steuerung kann über ein Item gesperrt werden.

    [myFirstAutoBlindControlledObject]
        <...>
        as_lock_item = raum1.raffstore.auto_lock

Name                  | Beschreibung | Was passiert wenn das Attribut nicht angegeben ist?
--------------------- | ------------ | -------------------------------------
as_lock_item          | Id des Items, das verwendet wird um die automatische Steuerung des Objekts zu sperren. | Die automatische Steuerung des Objekts ist immer entsperrt.

Das Item für `as_lock_item` sollte wie folgt definiert sein (hier mit KNX Gruppenadressen):
                
    [raum1]
        [[raffstore]]
            [[[auto_lock]]]
                type = bool
                knx_dpt = 1
                knx_send = 1/1/7
                knx_status = 1/1/8
                knx_listen = 1/1/7 | 1/0/7
                visu_acl = rw
                cache = on
             
Wenn das Item auf "True" gesetzt wird, ist die automatische Steuerung deaktiviert. Wenn das Item auf "False" gesetzt wird, wird direkt eine Neuberechnung des aktuellen Status angestoßen. Dannach erfolgt die Neuberechnung des aktuellen Status wieder so, wie im Objekt-Item festgelegt.

###Unterbrechen der automatischen Steuerung nach manuellen Aktionen###
Die automatische Steuerung kann für eine gewisse Zeit unterbrochen werden, wenn manuelle Aktionen erkannt werden. Es gibt einige Attribute, die diese Funktionalität steuern:

    [myFirstAutoBlindControlledObject]
        <...>
        as_suspend_item = raum1.raffstore.auto_suspend
        as_suspend_time = 10
        as_suspend_watch = watch.item.eins | watch.item.zwei
                
Name                  | Beschreibung | Was passiert wenn das Attribut nicht angegeben ist?
--------------------- | ------------ | -------------------------------------
as_suspend_item       | Id des Items, das die Unterbrechung der automatischen Steuerung anzeigt. | Es gibt keine Möglichkeit zu erkennen, ob die automatische Steuerung unterbrochen ist.
as_suspend_time       | Zeit in Sekunden für die die automatische Steuerung unterbrochen wird, nachdem eine manuelle Aktion erkannt wurde. | Die Dauer der Unterbrechung wird von der Plugin Konfigurationsvariable `suspend_time_default` genommen. Wenn diese Konfigurationsvariable nicht angegeben ist, beträgt die Dauer der Unterbrechung 3600 Sekunden (1 Stunde)
as_suspend_watch      | Liste der Items, die überwacht werden. Jede Änderung an einem dieser Items wird als manuelle Änderung gewertet und löst die Unterbrechung der automatischen Steuerung aus. | Das Unterbrechen der automatischen Steuerung bei manuellen Aktionen ist inaktiv.

Das Item für `as_suspend_item` sollte wie folgt definiert sein: (hier mit KNX Gruppenadressen:):
                
    [raum1]
        [[raffstore]]
            [[[auto_suspend]]]
                type = bool
                knx_dpt = 1
                knx_send = 1/1/9
                visu_acl = r          

Um die Unterbrechung zu beenden, kann die Sperrfunktionalität verwendet werden. Jede Änderung am über `as_lock_item `definierten Sperr-Item beendet die Unterbrechung der automatischen Steuerung. Die automatische Steuerung verhält sich daraufhin wie vom Sperr-Item festgelegt.

###Wiederholen der Aktionen bei unverändertem Zustand###
Im Normalfall werden Aktionen jedesmal wiederholt wenn der aktuelle Zustand neu ermittelt wurde. Dies ist unabhängig davon, ob sich der Zustand bei der Neuermittlung geändert hat oder nicht. 
Dieses Verhalten kann über das Attribut `as_repeat_actions = false`umgestellt werden. Wenn dieses Attribut gesetzt ist, werden Aktionen nur ausgeführt, wenn sich der Zustand tatsächlich geändert hat.