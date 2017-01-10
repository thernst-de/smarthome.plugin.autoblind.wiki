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
    
Liefert den Wert der [[Variablen|Doku-De-Variablen]] "`varname`"

##Item-Id relativ zum Objekt-Item ermitteln##

    autoblind_eval.get_relative_itemid(subitem_id)
    
Eine Item-Id relativ zur Item-Id des Objekt-Items wird ermittelt. Die Ermittlung erfolgt dabei mit der gleichen Rotine, die zur [[relativen Ermittlung von Items|Doku-De-Grundsaetzliches-Relative-Itemangaben]] verwendet wird.

##Item-Wert relativ zum Objekt-Item ermitteln##

    autoblind_eval.get_relative_itemvalue(subitem_id)
    
Der Wert eines Items relativ zur Item-Id des Objekt-Items wird ermittelt. Die Ermittlung erfolgt dabei mit der gleichen Rotine, die zur [[relativen Ermittlung von Items|Doku-De-Grundsaetzliches-Relative-Itemangaben]] verwendet wird.
    
##Suspend-Ende in einen Text einsetzen

    autoblind_eval.insert_suspend_time(suspend_item_id, suspend_text="Ausgesetzt bis %X")
    
Das Ende der Suspend-Zeit wird in den Text "`suspend_text`" eingesetzt. Im Text sind daher entsprechende Platzhalter vorzusehen (Siehe [strftime() and strptime() Behavior](https://docs.python.org/3/library/datetime.html#strftime-strptime-behavior)). Wird kein "`suspend_text`" angegeben, so wird als Vorgabewert "Ausgesetzt bis %X" verwendet.

Zur Ermittlung des Endes der Suspend-Zeit muss über "`suspend_item_id`" ein Item angegeben werden, dessen Wert bei Eintritt in den Suspend-Status geändert wird. Über das Alter des Werts in diesem Item wird die bereits abgelaufene Suspend-Zeit bestimmt.
