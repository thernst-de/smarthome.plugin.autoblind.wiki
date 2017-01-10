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

Das Attribut "`as_set_<Aktionsname>`" nutzt den [[Datentyp AbValue|Doku-De-Grundsaetzlichess-AbValue]]. Der Wert, auf den das Item gesezt wird kann dadurch als statischer Wert, als Wert eines Items oder als Ergebnis der Ausführung einer Funktion festgelegt werden.

Es ist möglich eine Minimumabweichung für Änderungen zu definieren. Wenn die Differenz zwischen dem aktuellen Wert des Items und dem ermittelten neuen Wert kleiner ist als die festgelegte Minimumabweichung wird keine Änderung vorgenommen. Die Minimumabweichung wird über das Attribut "`as_mindelta_<Aktionsname>`" auf der Ebene des Objekt-Items festgelegt. Auch hier wird der [[Datentyp AbValue|Doku-De-Grundsaetzliches-AbValue]] verwendet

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
Das Attribut "`as_delay_<Aktionsname>`" verwendet den [[Datentyp AbValue|Doku-De-Grundsaetzliches-AbValue]]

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