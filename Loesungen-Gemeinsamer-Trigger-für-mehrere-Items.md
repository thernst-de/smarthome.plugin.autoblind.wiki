#Problem
Für jede(n) Raffstore/Jalousie/Rolladen wurde ein eigenes AutoState-Item mit entsprechenden Zuständen definiert.
Jedes Item hat einen eigenen Trigger. Im Laufe der Zeit streut die Ausführungszeit, so dass nicht mehr alle Raffstores/Jalousien/Rolläden gleichzeitig angesteuert fahren.

#Lösung
Ein gemeinsamer Trigger für alle Items
##Vorgehen
###Möglichkeit 1
1. Neues Trigger-Item anlegen.
    * Item wird über eine Zeitsteuerung (crontab/cycle) auf 1 gesetzt.
    * Enforce_updates nicht vergessen
1. Zeitgesteuerte Trigger (cycle/crontag) an den einzelnen Items entfernen
1. Über eval_trigger das neue Trigger-Item in den AutoState-Items verwenden
    * Bei vorhandenem eval_trigger Attribut zu den Werten hinzufügen

###Möglichkeit 2
1. Neues AutoBlind-Item anlegen.
    * Enforce_updates und Wert bei crontab/cycle können entfallen
1. Zeitgesteuerte Trigger (cycle/crontag) an den einzelnen Items entfernen
1. Über eval_trigger das neue Trigger-Item in den AutoState-Items verwenden
    * Bei vorhandenem eval_trigger Attribut zu den Werten hinzufügen


##Beispiel

**Vorher**

    [autoblind]
    	[[AutoStateItem1]]
    		type = bool
    		as_plugin = active
    		cycle = 300
    		<... weitere Definitionen zum AutoState Item 1>

    	[[AutoStateItem2]]
    		type = bool
    		as_plugin = active
    		cycle = 300
    		<... weitere Definitionen zum AutoState Item 2>

    	[[AutoStateItem3]]
    		type = bool
    		as_plugin = active
    		cycle = 300
    		eval_trigger = some.other.trigger.item
    		<... weitere Definitionen zum AutoState Item 3>

**Umgestellt auf gemeinsamen Trigger - Möglichkeit 1**

    [autoblind]
    	[[trigger]]
    		type = bool
    		cycle = 300=1
    		enforce_updates = yes

    	[[AutoStateItem1]]
    		type = bool
    		as_plugin = active
    		eval_trigger = autoblind.trigger
    		<... weitere Definitionen zum AutoState Item 1>

    	[[AutoStateItem2]]
    		type = bool
    		as_plugin = active
    		eval_trigger = autoblind.trigger
    		<... weitere Definitionen zum AutoState Item 2>

    	[[AutoStateItem3]]
    		type = bool
    		as_plugin = active
    		eval_trigger = some.other.trigger.item | autoblind.trigger
    		<... weitere Definitionen zum AutoState Item 3>

**Umgestellt auf gemeinsamen Trigger - Möglichkeit 2**

    [autoblind]
    	[[trigger]]
    		type = bool
    		as_plugin = active
    		cycle = 300
    	<Items wie im ersten Beispiel>