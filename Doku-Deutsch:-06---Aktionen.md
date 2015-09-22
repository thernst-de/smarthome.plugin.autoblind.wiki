##Aktionen##
Ähnlich wie Bedingungen benötigen auch Aktionen einen Namen. Der Name ist auch hier beliebig und wird lediglich in der Benennung der Attribute verwendet. Die Namen aller Attribute, die zu einer Bedingung gehören, folgen dem Muster `as_<Funktion>_<Aktionsname>`.

Im Moment gibt es drei Arten von Aktionen, die ausgeführt werden können:
* Ein Item kann auf einen Wert gesetzt werden
* Eine Funktion kann ausgeführt werden
* Auslösen einer Logikausführung

###Item auf einen Wert setzen###
Das Item, dass verändert werden soll, muss auf Ebene des Objekt-Items über das Attribut `as_item_<Aktionsname>` angegeben werden. Der Wert, den das Item bekommen soll muss auf Ebene des Zustands-Items über das Attribut `as_set_<Aktionsname>` angegeben werden.

Der Wert kann entweder ein statischer Wert, das Ergebnis der Ausführung einer Funktion oder der aktuelle Wert eines anderen Items sein. Ein Prefix vor dem Wert des Attributes legt fest, welche Variante zur Anwendung kommt:

Wert des Attributs | Funktion
------------------ | ---------
value:(statischer Wert) | Statischen Wert verwenden
eval:(Funktionsname) | Führe die angegebene Funktion aus und verwende das zurückgegebene Ergebnis als Wert
item:(Item Id) | Verwende den aktuellen Wert des angegebenen Items
byattr:(Attribut) | Es werden alle Items gesucht, die ein Attribut `(Attribut)` haben. Diese Items werden auf den Wert gesetzt, der dem Attribut jeweils zugewiesen ist. Die Angabe von `as_item_<action_name>` ist in diesem Fall nicht erforderlich.

Es ist möglich eine Minimumabweichung für Änderungen zu definieren. Wenn die Differenz zwischen dem aktuellen Wert des Items und dem ermittelten neuen Wert kleiner ist als die festgelegte Minimumabweichung wird keine Änderung vorgenommen. Die Minimumabweichung wird über das Attribut `as_mindelta_<Aktionsname>` auf der Ebene des Objekt-Items festgelegt.

###Ausführen einer Funktion###
Die Funktion, die ausgeführt werden soll, wird im Zustands-Item über das Attribut `as_run_<Aktionsname>`festgelegt. Die Angabe ist vergleichbar mit dem Ausführen einer Funktion zur Ermittlung des Werts für ein Item, hier wird jedoch kein Item benötigt. Außerdem wird der Rückgabewert der Funktion ignoriert.

    as_run_<Aktionsname> = eval:(Funktion)

###Auslösen einer Logikausführung###
Um mit einer Aktion das Ausführen einer Logik auszulösen muss der Name der Logik über das Attribut `as_trigger_<Aktionsname>`angegeben werden.
Um beim Auslösen einen Wert an die Logik zu übergeben, kann dieser Wert im Attribut über die Angabe von `:<Wert>` hinter dem Logiknamen angegeben werden.

###Vordefinierte Funktionen für Aktionen###
Das AutoBlind Plugin stellt verschiedene vordefinierte Funktionen zur Verfügung die einfach für `as_set_<Aktionsname>` und `as_run_<Aktionsname>` Aktionen verwenden können. Diese Funktionen sind in einer Klasse enthalten, die bei Bedarf für das Ausführen der Aktion instanziiert wird. Die folgenden Funktionen können verwendet werden:

**Winkel zum Nachführen der Jalousielamellen auf Basis des Sonnenstands berechnen**
 
    as_set_<Aktionsname> = eval:autoblind_eval.sun_tracking()
    
**Zufallszahl**
    
    as_set_<Aktionsname> = eval:autoblind_eval.get_random_int(min,max)
    
Über `min` und `max` kann die kleinste/größte Nummer, die zurückgegeben werden soll, festgelegt werden. `min` und `max` können weggelassen werden, in diesem Fall sind die Vorgabewerte 0 für `min` und 255 für `max`.

**Shell-Kommando ausführen**

    as_run_<Aktionsname> = eval:autoblind_eval.execute(command)
    
Führt das Shell-Kommando `command` aus

###Beispiel###

    [myFirstAutoBlindControlledObject]
            <...>
            as_item_height = raum1.raffstore.height
            as_mindelta_height = 10
            as_item_lamella = room1.raffstore.lamella
            as_mindelta_lamella = 5
            [[twilight]]
                <...>
                as_set_height = value:100
                as_set_lamella = value:25
            [[night]]
                <...>
                as_set_height = value:100
                as_set_lamella = value:0
            [[suntracking]]
                <...>
                as_set_height = value:100
                as_set_lamella = eval:autoblind_eval.sun_tracking()
            [[logic]]
                <...>
                as_trigger_logic1 = myLogic:42