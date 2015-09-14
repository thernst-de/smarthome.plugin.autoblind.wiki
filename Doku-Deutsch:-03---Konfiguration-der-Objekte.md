##Konfiguration der Objekte##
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