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
Fur das Attribut wird der [[Datentyp AbValue|Doku-De-Grundsaetzliches-AbValue]] verwendet.

###Maximum###

        as_max_<Bedingungsname> = [Wert]
        
Die Bedingung ist erfüllt, wenn der aktuelle Wert kleiner als das angegebene Maximum ist.
Fur das Attribut wird der [[Datentyp AbValue|Doku-De-Grundsaetzliches-AbValue]] verwendet.

###Bestimmter Wert###

        as_value_<Bedingungsname> = [Wert]
        
Die Bedingung ist erfüllt, wenn der aktuelle Wert gleich dem angegebenen Wert ist.
Fur das Attribut wird der [[Datentyp AbValue|Doku-De-Grundsaetzliches-AbValue]] verwendet.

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
Fur das Attribut wird der [[Datentyp AbValue|Doku-De-Grundsaetzliches-AbValue]] verwendet.

###Höchstalter###

        as_agemax_<Bedingungsname> = [Wert]
        
Die Bedingung ist erfüllt, wenn das Alter des Items, dass zur Ermittlung des Werts angegeben ist, kleiner als das angegebene Höchstalter ist.
Fur das Attribut wird der [[Datentyp AbValue|Doku-De-Grundsaetzliches-AbValue]] verwendet.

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

Der Azimut (Horizontalwinkel) ist die Kompasrichtung in der die Sonne steht. Der Azimut wird von smarthomeNg auf Basis der aktuellen Zeit sowie der konfigurierten geographischen Position berechnet. Siehe auch [SmarthomeNg Dokumentation](https://github.com/smarthomeNG/smarthome/wiki/Logic#shsun) für Voraussetzungen zur Berechnung der Sonnenposition. Beispielwerte: 0 → Sonne exakt im Norden, 90 → Sonne exakt im Osten, 180 → Sonne exakt im Süden, 270 → Sonne exakt im Westen

###sun_altitude###
_Sonnenstand (Vertikalwinkel)_

Die Altitude (Vertikalwikel) ist der Winkel, in dem die Sonne über dem Horizont steht. Die Altitude wird von smarthomeNg auf Basis der aktuellen Zeit sowie der konfigurierten geographischen Position berechnet. Siehe auch [SmarthomeNG Dokumentation](https://github.com/smarthomeNG/smarthome/wiki/Logic#shsun) für Voraussetzungen zur Berechnung der Sonnenposition. Werte: negativ → Sonne unterhalb des Horizonts, 0 → Sonnenaufgang/Sonnenuntergang, 90 → Sonne exakt im Zenith (passiert nur in äquatorialen Bereichen)

###age###
_Zeit seit der letzten Änderung des Zustands (Sekunden)_

Das Alter wird über die letzte Änderung des Items, dass als `as_laststate_item_id` angegeben ist, ermittelt.

###random###
_Zufallszahl zwischen 0 und 100_

Wenn etwas zufällig mit einer Wahrscheinlichkeit von 60% passieren soll, kan beispielsweise die Bedingung `max_random = 60` verwendet werden.

###laststate###
_Id des Zustandsitems des aktuellen Status_

Wichtig: Hier muss die vollständige Item-Id angegeben werden

###trigger_item, trigger_caller, trigger_source, trigger_dest###
_item, caller, source und dest-Werte durch die die Zustandsermittlung direkt ausgelöst wurde_

Über diese vier Bedingungen kann der direkte Auslöser der Zustandsermittlung abgeprüft werden, also die Änderung, die smarthomeNG veranlasst, die Zustandsermittlung des Autoblind-Plugins aufzurufen.

###original_item, original_caller, original_source
_item, caller, source und dest-Werte durch die die Zustandsermittlung ursprünglich ausgelöst wurde_

Über diese vier Bedingungen kann der ursprüngliche Auslöser der Zustandsermittlung abgeprüft werden. Beim Aufruf der Zustandsermittung über einen "`eval_trigger`" Eintrag wird über "`trigger_caller`" beispielsweise nur "`Eval`" weitergegeben. In den drei "`original_*`" Bedingungen wird in diesem Fall der Auslöser der Änderung zurückverfolgt und der Einstieg in die "`Eval`"-Kette ermittelt.
