##Bedingungen##
Jede Bedingung erfordert drei Dinge:
* Einen Namen der die Bedingung und die zugehörigen Elemente identifiziert
* Grenzwerte um zu prüfen, ob die Bedingung erfüllt ist
* Eine Möglichkeit den aktuellen Wert zu ermitteln, gegen den die Grenzwerte geprüft werden

Der Name der Bedingung ist beliebig und wird lediglich zur Benennung der Attribute verwendet. Die Namen aller Attribute, die zu einer Bedingung gehören, folgen dem Muster `as_<Funktion>_<Bedingungsname>`. Es gibt verschiedene "besondere" Bedingungsnamen, die später erläutert werden.

Die Grenzwerte einer Bedingung werden in den Bedingungsgruppen definiert. Die folgenden Grenzwerte sind möglich:

Grenzwert | Attribut | Funktion
----------|----------|----------
Minimum | `as_min_<Bedingungsname>` | Die Bedingung ist erfüllt, wenn der aktuelle Wert großer als das angegebene Minimum ist
Maximum | `as_max_<Bedingungsname>` | Die Bedingung ist erfüllt, wenn der aktuelle Wert kleiner als das angegebene Maximum ist
Bestimmter Wert | `as_value_<Bedingungsname>` | Die Bedingung ist erfüllt, wenn der aktuelle Wert gleich dem angegebenen Wert ist
negate | `as_negate_<Bedingungsname>` | Die gesamte Bedingung (Minimum, Maximum und Wert) wird negiert.
Mindestalter | `as_agemin_<Bedingungsname>` | Die Bedingung ist erfüllt, wenn das Alter des Items, dass zur Ermittlung des Werts angegeben ist, größer als das angegebene Mindestalter ist.
Höchstalter | `as_agemax_<Bedingungsname>` | Die Bedingung ist erfüllt, wenn das Alter des Items, dass zur Ermittlung des Werts angegeben ist, kleiner als das angegebene Höchstalter ist.
Altersbedingung negieren | `as_agenegate_<Bedingungsname>` | Die Altersbedingung (Mindestalter, Höchstalter) wird negiert.

Der aktuelle Wert kann entweder über ein Item oder über eine Eval-Funktion bereitgestellt werden. Wenn beides angegeben ist wird das Item verwendet und die Eval-Funktion ignoriert.

Der Name des Items, über das der aktuelle Wert abgerufen werden soll, wird auf Ebene des Objekt-Items über das Attribut `as_item_<Bedingungsname>` angegeben.
Die Eval-Funktion, über die der aktuelle Wert abgerufen werden soll, wird auf Ebene des Objekt-Items über das Attribut `as_eval_<Bedingungsname>' angegeben. Der Bedingungsname in `as_item_<Bedingungsname>` bzw. `as_eval_<Bedingungsname>' muss mit den Bedingungsnamen in den Bedingungen korrespondieren.

Das sich Altersbedingungen auf das Alter der hinterlegten Items beziehen können `as_agemin_<Bedingungsname>`, `as_agemax_<Bedingungsname>` und `as_agenegate_<Bedingungsname>` nur verwendet werden, wenn der aktuelle Wert über ein Item bereitgestellt wird.

Für `as_min_<Bedingungsname>`, `as_max_<Bedingungsname>` und `as_value_<Bedingungsname>` sowie für `as_agemin_<Bedingungsname>` und `as_agemax_<Bedingungsname>` wird der [Datentyp AbValue](https://github.com/i-am-offline/smarthome.plugin.autoblind/wiki/Doku-Deutsch:-04---Zust%C3%A4nde#der-datentyp-abvalue) verwendet. Werte können dadurch statisch, über ein Item oder als Ergebnis einer Funktion angegeben werden. 

Die Attribute `as_negate_<Bedingungsname>` und `as_agenegate_<Bedingungsname>` sind vom Datentyp Boolean, zulässige Werte sind "true", "1", "yes", "on" bzw. "false", "0", "no", "off"

###Beispiel###

    [myFirstAutoBlindControlledObject]
            <...>
            as_item_height = raum1.raffstore.height
            as_item_lamella = raum1.raffstore.lamella
            as_item_brightness = my.wetherstation.brightness
            [[twilight]]
                type = foo
                name = Dämmerung
                as_set_height = value:100
                as_set_lamella = value:25
                [[[enter]]]                    
                    as_min_brightness = 500
                    as_max_brightness = value:1000
                
            [[night]]
                type = foo
                name = Nacht
                as_set_height = value:100
                as_set_lamella = value:0
                [[[enter_todark]]]
                    as_max_brightness = 500
                
            [[special]]
                type = foo
                name = Ein spezielles Bedingungsset
                as_set_height = value:66
                as_set_lamella = value:33
                [[[enter]]]
                    as_min_brightness = item:an.item.returning.the.value
                    as_max_brightness = eval:sh.an.item.returning.the.value() + 500


                          
                          
###"Besondere" Bedingungen###
Für einige Bedingungen muss ein Item oder eine Eval-Funktion zur Ermittlung des aktuellen Werts angegeben werden. Das Plugin ermittelt diese Werte, wenn bestimmte vordefinierte Namen für die Bedingungen verwendet werden. Diese Bedingungsnamen sollten daher nicht für andere Bedingungen verwendet werden.

Die folgenden "besonderen" Bedingungsnamen können verwendet werden

Name | Bedeutung | Hinweise
---- | --------- | --------
time | Aktuelle Uhreit | Die Werte für `as_value_time`, `as_min_time` und `as_max_time` müssen im Format "hh:mm" ("<zweistellige Stunde>:<Zweistellige Minute>") angegeben werden. Es wird ein 24 Stunden-Zeitformat verwendet. Beispiele: "08:00" oder "13:37". Um das Ende des Tages anzugeben kann der Wert "24:00" verwendet werden, der für die Prüfungen automatisch zu "23:59:59" konvertiert wird.
weekday | Wochentag | 0 = Montag, 1 = Dienstag, 2 = Mittwoch, 3 = Donnerstag, 4 = Freitag, 5 = Samstag, 6 = Sonntag
month | Monat | 1 = Januar, ..., 12 = Dezember
sun_azimut | Sonnenstand (Horizontalwinkel) | Der Azimut (Horizontalwinkel) ist die Kompasrichtung in der die Sonne steht. Der Azimut wird von smarthome.py auf Basis der aktuellen Zeit sowie der konfigurierten geographischen Position berechnet. Siehe auch [Smarthome.py Dokumentation](http://mknx.github.io/smarthome/logic.html#sh-sun) für Voraussetzungen zur Berechnung der Sonnenposition. Beispielwerte: 0 → Sonne exakt im Norden, 90 → Sonne exakt im Osten, 180 → Sonne exakt im Süden, 270 → Sonne exakt im Westen
sun_altitude | Sonnenstand (Vertikalwinkel) | Die Altitude (Vertikalwikel) ist der Winkel, in dem die Sonne über dem Horizont steht. Die ALtitude wird von smarthome.py auf Basis der aktuellen Zeit sowie der konfigurierten geographischen Position berechnet. Siehe auch [Smarthome.py Dokumentation](http://mknx.github.io/smarthome/logic.html#sh-sun) für Voraussetzungen zur Berechnung der Sonnenposition. Werte: negativ → Sonne unterhalb des Horizonts, 0 → Sonnenaufgang/Sonnenuntergang, 90 → Sonne exakt im Zenith (passiert nur in äquatorialen Bereichen)
age | Zeit seit der letzten Änderung des Zustands (Sekunden) | Das Alter wird über die letzte Änderung des Items, dass als `as_laststate_item_id` angegeben ist, ermittelt.
delay | Zeit seit der die Ausstiegsbedingungen des Zustands nicht erfüllt sind (Sekunden) | Die Zeit wird zurückgesetzt, wenn die Einstiegsbedingungen des Zustands erfüllt sind
random | Zufallszahl zwischen 0 und 100 | Wenn etwas zufällig mit einer Wahrscheinlichkeit von 60% passieren soll, kan beispielsweise die Bedingung `max_random = 60` verwendet werden.
laststate | Id des Zustandsitems des aktuellen Status | Wichtig: Hier muss der vollständige Item-Pfad angegeben werden
