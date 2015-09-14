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
        (...)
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
        (...)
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