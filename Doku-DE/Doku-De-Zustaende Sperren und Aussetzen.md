#Zustände zum Sperren und zeitweisen Deaktivieren der Automatik#
Oftmals ist es wünschenswert die Automatik zu Sperren ("Lock") oder aber die Automatik nach einer manuellen Betätigung für eine bestimmte Zeit zu deaktivieren ("Suspend"). Dies kann über entsprechende "Lock" bzw. "Suspend"-Zustände realisiert werden.

##Sperren##
Die Sperre soll aktiv sein, wenn ein "Lock"-Item den Wert "`true`" hat.

###"Lock"-Item###
Zunächst muss das "Lock"-Item definiert werden

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[lock]]]]
                    type = bool
                    name = Sperr-Item
                    visu_acl = rw
                    cache = on

###"Lock"-Zustand###
Der "Lock"-Zustand geht allen anderen Zuständen vor und wird deshalb als erster Zustand definiert. Zudem muss eine Änderung des "Lock"-Items direkt eine Zustandsermittlung auslösen, das "Lock"-Item wird daher in die Liste der "`eval_trigger`" aufgenommen

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[rules]]]]
                    eval_trigger = <andere Einträge> | beispiel.raffstore.automatik.lock
                    as_item_lock = beispiel.raffstore.automatik.lock
                    [[[[[Lock]]]]]
                        type = foo
                        name = Manuell gesperrt                        
                        [[[[[[enter]]]]]]
                            as_value_lock = true

##Zeitweises Deaktivieren##
Nach einer manuellen Betätigung soll die Automatik für eine bestimmte Zeit deaktiviert werden. Die Zeit soll nach jeder manuellenBetätigung neu anfangen zu laufen.

###"Suspend"-Item###
Zunächst wird ein "Suspend"-Item definiert, dass die Deaktivierung anzeigt und über das die Deaktivierung auch wieder beendet werden kann:

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[suspend]]]]
                    type = bool
                    name = Suspend-Item
                    visu_acl = rw
                    
                    
__Achtung:__ Beim "Suspend"-Item niemals "enforce_updates = yes" setzen! Das führt dazu dass das Setzen des Suspend-Items bei der Initialisierung zu einem endlosen sofortigen Wiederaufruf der Statusermittlung führt!

###"Manuell"-Item###
Das "Manuell" kapselt alle Item-Änderungen, die als manuelle Betätigung gelten sollen. Es wird so angelegt, dass der Wert des Items bei jeder manuellen Betätigung invertiert wird:

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[manuell]]]]
                    type = bool
                    name = Manuelle Bedienung                    
                    eval_trigger = beispiel.raffstore1.aufab | beispiel.raffstore1.step
                    as_manual_invert = true
                    
Das zusätzliche Attribut "`as_manual_invert`" veranlasst das AutoBlind-Plugin, dem Item eine eval-Funktion hinzuzufügen, über die der Wert des Items bei jedem Triggern durch eines der in eval_trigger gelisteten Items invertiert wird. Dies kann man theoretisch auch selbst tun, dann muss statt dem Attribut
    
        as_manual_invert = true
        
in diesem Fall das Attribut

        eval = not sh.beispiel.raffstore1.automatik.manuell()
        
angegeben werden

In bestimmten Fällen ist es erforderlich, das Item-Änderungen, die durch bestimmte Aufrufe ausgelöst werden, nicht als manuelle Betätigung gewertet werden. Hierzu zählt zum Beispiel die Rückmeldung der Raffstore-Position nach dem Verfahren durch den Jalousieaktor.
Hierfür stehen zwei weitere Attribute bereit:

__as_manual_include__  
_Liste der Aufrufe, die als "manuelle Betätigung" gewertet werden sollen_  

__as_manual_exclude__  
_Liste der Aufrufe, die nicht als "manuelle Betätigung" gewertet werden sollen_  

Bei beiden Attributen wird eine Liste von Elementen angegeben. Die einzelnen Elemente bestehen dabei aus dem Aufrufenden ("`Caller`") einem Doppelpunkt und der Quelle ("`Source`"). Mehrere Elemente werden durch "|" getrennt. Für "`Caller`" und "`Source`" kann dabei jeweils auch "*" angegeben werden, dies bedeutet, dass der jeweilige Teil nicht berücksichtigt werd.

Wenn bei der Prüfung festgestellt wird, dass ein Wert über eine Eval-Funktionalität geändert wurde, so wird die Änderung zurückverfolgt bis zur ursprünglichen Änderung, die die Eval-Kette ausgelöst hat. Diese ursprüngliche Änderung wird dann geprüft.

Der Wert von "`Caller`" zeigt an, welche Funktionalität das Item geändert hat. Der Wert von "`Source`" ist Abhängig vom Caller. Häufig verwendete "`Caller`" sind:

* "`Init`": Initialisierung von smarthomeNG. "`Source`" ist in der Regel leer
* "`Visu`": Änderung über die Visualisierung (Visu-Plugin). "`Source`" beinhaltet die IP und den Port der Gegenstelle
* "`KNX`": Änderung über das KNX-Plugin. "`Source`" ist die physische Adresse des sendenden Geräts

Wenn "`as_manual_include`" oder "`as_manual_exclude`" angegeben sind, muss "`as_manual_invert`" nicht angegeben werden.

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[manuell]]]]
                    type = bool
                    name = Manuelle Bedienung                    
                    eval_trigger = beispiel.raffstore1.aufab | beispiel.raffstore1.step | beispiel.raffstore1.hoehe | beispiel.raffstore1.lamelle
                    as_manual_exclude = KNX:1.1.42 | Init:*

Hier werden alle Änderungen der Items "beispiel.raffstore1.aufab", "beispiel.raffstore1.step", "beispiel.raffstore1.hoehe" und "beispiel.raffstore1.lamelle" als manuelle Betätigung gewertet, sofern Sie nicht durch das KNX-Gerät mit der physischen Adresse 1.1.42 (dem Jalousieaktor) oder durch die Initialisierung von smarthomeNG erfolgt sind.
            
__Erweitertes Logging für das Manuell-Item:__  
Sofern im Manuell-Item die Attribute 'as_manual_include' bzw. 'as_manual_exclude' verwendet werden, ist auch hier eine Protokollierung mittels des erweiterten Loggings möglich. Dazu muss das Item, unter dem das Log geführt wird über das zusätzliche Attribut 'as_manual_logitem' angegeben werden. Hier wird man als Item in der Regel das Manuell-Item angeben:

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[manuell]]]]
                    type = bool
                    name = Manuelle Bedienung                    
                    eval_trigger = beispiel.raffstore1.aufab | beispiel.raffstore1.step | beispiel.raffstore1.hoehe | beispiel.raffstore1.lamelle
                    as_manual_exclude = KNX:1.1.42 | Init:*
                    as_manual_logitem = beispiel.raffstore1.automatik.manuell


###"Suspend"-Zustand###
Der "Suspend"-Zustand geht allen anderen Zuständen bis auf den "Lock"-Zustand vor und wird deshalb als zweiter Zustand hinter dem "Lock"-Zustand definiert. Zudem muss eine Änderung des "Suspend"-Items und des "Manuell"-Items direkt eine Zustandsermittlung auslösen. Die beiden Items werden daher in die Liste der "`eval_trigger`" aufgenommen

    [beispiel]
        [[raffstore1]]
            [[[automatik]]]
                [[[[rules]]]]
                    eval_trigger = <andere Einträge> | beispiel.raffstore.automatik.suspend | beispiel.raffstore.automatik.manuell
                    # "Manuell" Item
                    as_item_manuell = beispiel.raffstore.automatik.manuell
                    # "Suspend" Item
                    as_item_suspend = beispiel.raffstore.automatik.suspend
                    [[[[[Suspend]]]]]
                        type = foo
                        name = Ausgesetzt
                        # Namensermittlung über eval-Funktion
                        as_name = eval:autoblind_eval.insert_suspend_time("beispiel.raffstore.automatik.suspend")
                        # Aktionen:
                        # - "Suspend"-Item setzen
                        as_set_suspend = True
                        
                        # Einstieg in "Suspend": Wenn 
                        [[[[[[enter_manuell]]]]]]
                            # - die Zustandsermittlung über das "Manuell"-Item ausgelöst wurde
                            as_value_trigger_source = beispiel.raffstore.automatik.manuell
                        
                        # Verbleib in "Suspend": Wenn	
                        [[[[[[enter_stay]]]]]]
                            # - wir bereits in "Suspend" sind
                            as_value_laststate = var:current.state_id
                            # - wir weniger 3600 Sekunden im Suspend-Zustand sind
                            as_agemax_suspend = 3600
                            # - das "Suspend"-Item nicht von irgendwo anders auf "False" gesetzt wurde
                            as_value_suspend = True                    

Da jeder andere Zustand automatisch bedeutet, dass wir uns nicht mehr im Zustand "Suspend" befinden, bekommt jeder andere Zustand (auch "Lock"!) die zusätzliche Aktion 

        as_set_suspend = False
            
###Dauer der zeitweisen Deaktivierung###
Die Dauer der zeitweisen Deaktivierung wird in der Plugin-Konfiguration über die Einstellung `suspend_time_default` angegeben. Vorgabewert sind 3600 Sekunden (1 Stunde).
Wenn die Dauer der zeitweisen Deaktivierung für ein einzelnes Objekt-Item abweichend sein soll, kann dort das Attribut

        as_suspend_time = <Sekunden>

angegeben werden