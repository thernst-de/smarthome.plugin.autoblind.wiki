#Suspend - Zeitweises Deaktivieren der automatischen Zustandsermittlung nach manuellen Aktionen#

Eine besondere Anforderung: Nach bestimmten manuellen Aktionen (z. B. über einen Taster, die Visu, o. ä.) soll die automatische Zustandsermittlung für eine gewisse Zeit ausgesetzt werden. Nach Ablauf dieser Zeit soll die Automatik wieder aktiv werden.

Für dieses Verhalten sind zunächst einige weitere Steueritems erforderlich, dann kann das Verhalten in einem Zustand abgebildet werden.

##Das "Suspend"-Item##
Zunächst wird ein "Suspend"-Item benötigt. Dieses Item zeigt zum einen die zeitweise Deaktivierung an, außerdem kann die Deaktivierung über dieses Item vorzeitig beendet werden:

    [beispiel]
        [[suspend]]
            [[[suspend]]]
                type = bool
                name = Suspend-Item
                visu_acl = rw
                
##Das "Manuell"-Item##
Ein weiteres Item wird benötigt, um alle Aktionen, die den Suspend-Zustand auslösen sollen, zu kapseln. Dieses Item ist das "Manuell"-Item.
Es wird so angelegt, dass der Wert dieses Items bei jeder manuellen Betätigung invertiert wird:

    [beispiel]
        [[suspend]]
            [[[manuell]]]
                type = bool
                name = Manuelle Bedienung                    
                eval_trigger = beispiel.item1 | beispiel.item2 | ...
                as_manual_invert = true
                
In das Attribut `eval_trigger` werden alle Items eingetragen, deren Änderung als manuelle Betätigung gewertet werden soll. Änderungen an diesen Items, die vom AutoBlind-Plugin selbst vorgenommen wurden, werden dabei automatisch ausgefiltert um Endlosschleifen zu verhindern.

Das Attribut `as_manual_invert = true` veranlasst das AutoBlind-Plugin dabei, den Wert des Items bei Änderungen zu invertieren, wie es für das Auslösen des Suspend-Zustands erforderlich ist.

Das Manuell-Item kann noch wesentlich komplexer ausgestaltet werden. Beispielsweise können Änderungen durch bestimmte Ereignisse ausgeschlossen werden. Details hierzu finden sich auf der Seite [[Erweiterte Funktionen des "Manuell"-Items für den Suspend-Zustand|Doku-De-BesondereZustaende-Suspend-Manuell]].

##Der Suspend-Zustand##
Mit diesen beiden Items kann nun ein einfacher Suspend-Zustand definiert werden. Als Aktion im Suspend-Zustand wird dabei die Sonderaktion "suspend" verwendet. Diese hat zwei Parameter:

    as_special_suspend = suspend:<Suspend-Item>,<Manuell-Item>
    
Der Suspend-Zustand sieht damit wie folgt aus:

    [[[[suspend]]]]
	    type = foo
	    name = Ausgesetzt
	    
        [[[[[on_enter_or_stay]]]]]
            type = foo
            name = Ausführen immer wenn ein Zustand aktiv ist
            
            # Suspend-Item setzen
            as_special_suspend = suspend:test.suspend.suspend,test.suspend.manuell
    
	    [[[[[on_leave]]]]]
            type = foo
            name = Ausführen beim Verlassen des Zustands
            
            # Suspend-Item zurücksetzen
            as_set_suspend = False
            
	    [[[[[enter_manuell]]]]]
            type = foo
            name = Bedingung: Suspend beginnen
            
            #Bedingung: Manuelle Aktion wurde durchgeführt
            as_value_trigger_source = test.suspend.manuell
            
	    [[[[[enter_stay]]]]]
            type = foo
            
            name = Bedingung: Im Suspend verbleiben
            #Bedingung: Suspend ist aktiv
            as_value_laststate = var:current.state_id
            
            #Bedingung: Suspendzeit ist noch nicht abgelaufen
            as_agemax_manuell = var:item.suspend_time
            
            #Bedingung: Suspend-Item wurde nicht extern geändert
            as_value_suspend = True

Bei der Zustandsermittlung die Reihenfolge der Definition der Zustände relevant. Da der Suspend-Zustand anderen Zuständen vorgehen sollte steht er üblicherweise sehr weit vorrne in der Reihenfolge. In der Regel wird der Suspend-Zustand in der Definition der zweite Zustand, nach dem [[Lock-Zustand|Doku-De-BesondereZustaende-Lock]] sein.

##Komplettes Beispiel##
Baut man die einzelnen Teile zusammen erhält man die folgende Konfiguration. 

	[test]	
		type = foo
		
		[[suspend]]
			type = foo
			name = AutoBlind Suspend Beispiel
			
            [[[suspend]]]
                type = bool
                name = Suspend-Item
                visu_acl = rw
                
            [[[manuell]]]
                type = bool
                name = Manuelle Bedienung                    
                eval_trigger = beispiel.item1 | beispiel.item2 | ...
                as_manual_invert = true

			[[[rules]]]
                type = bool
                name = Automatik Test Suspend
                as_plugin = active
                
                # Sowohl das Manuell- als auch das Suspend-Item müssen eine Zustandsermittlung auslösen
                eval_trigger = test.suspend.manuell | test.suspend.suspend
                				
                #Items für Bedingungen und Aktionen zuweisen
                as_item_suspend = test.suspend.suspend
                as_item_manuell = test.suspend.manuell
				
                [[[[suspend]]]]
                	    type = foo
                	    name = Ausgesetzt
                	    
                        [[[[[on_enter_or_stay]]]]]
                            type = foo
                            name = Ausführen immer wenn ein Zustand aktiv ist
                            
                            # Suspend-Item setzen
                            as_special_suspend = suspend:test.suspend.suspend,test.suspend.manuell
                    
                	    [[[[[on_leave]]]]]
                            type = foo
                            name = Ausführen beim Verlassen des Zustands
                            
                            # Suspend-Item zurücksetzen
                            as_set_suspend = False
                            
                	    [[[[[enter_manuell]]]]]
                            type = foo
                            name = Bedingung: Suspend beginnen
                            
                            #Bedingung: Manuelle Aktion wurde durchgeführt
                            as_value_trigger_source = test.suspend.manuell
                            
                	    [[[[[enter_stay]]]]]
                            type = foo
                            
                            name = Bedingung: Im Suspend verbleiben
                            #Bedingung: Suspend ist aktiv
                            as_value_laststate = var:current.state_id
                            
                            #Bedingung: Suspendzeit ist noch nicht abgelaufen
                            as_agemax_manuell = var:item.suspend_time
                            
                            #Bedingung: Suspend-Item wurde nicht extern geändert
                            as_value_suspend = True

##Dauer der zeitweisen Deaktivierung##
Die Dauer der zeitweisen Deaktivierung wird in der Plugin-Konfiguration über die Einstellung `suspend_time_default` angegeben. Vorgabewert sind 3600 Sekunden (1 Stunde).
Wenn die Dauer der zeitweisen Deaktivierung für ein einzelnes Objekt-Item abweichend sein soll, kann dort das Attribut

        as_suspend_time = <Sekunden>

angegeben werden.  
Der Parameter verwendet den [[Datentyp AbValue|Doku-De-Grundsaetzliches-AbValue]]