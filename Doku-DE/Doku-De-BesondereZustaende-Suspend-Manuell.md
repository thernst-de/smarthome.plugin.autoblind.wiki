#Erweiterte Funktionen des "Manuell"-Items für den Suspend-Zustand#

##Bestimmte Item-Änderungen nicht als "manuelle Bedienung" auswerten##
In bestimmten Fällen ist es erforderlich, das Item-Änderungen, die durch bestimmte Aufrufe ausgelöst werden, nicht als manuelle Betätigung gewertet werden. Hierzu zählt zum Beispiel die Rückmeldung der Raffstore-Position nach dem Verfahren durch den Jalousieaktor.
Hierfür stehen zwei für das Manuell-Item weitere Attribute bereit:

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

Wenn `as_manual_include` oder `as_manual_exclude` angegeben sind, muss `as_manual_invert` nicht angegeben werden.

    [beispiel]
        [[suspend]]
            [[[manuell]]]
                type = bool
                name = Manuelle Bedienung                    
                eval_trigger = beispiel.item1 | beispiel.item2 | ...
                as_manual_exclude = KNX:1.1.42 | Init:*

Hier werden alle Änderungen der Items `beispiel.item1` und `beispiel.item2` als manuelle Betätigung gewertet, sofern Sie nicht durch das KNX-Gerät mit der physischen Adresse 1.1.42 oder durch die Initialisierung von smarthomeNG erfolgt sind.
            
##Erweitertes Logging für das Manuell-Item:##
Sofern im Manuell-Item die Attribute `as_manual_include` bzw. `as_manual_exclude` verwendet werden, ist auch hier eine Protokollierung mittels des erweiterten Loggings möglich. Dazu muss das Item, unter dem das Log geführt wird über das zusätzliche Attribut `as_manual_logitem` angegeben werden. Hier wird man als Item in der Regel das Manuell-Item angeben:
                    
    [beispiel]
        [[suspend]]
            [[[manuell]]]
                type = bool
                name = Manuelle Bedienung                    
                eval_trigger = beispiel.item1 | beispiel.item2 | ...
                as_manual_exclude = KNX:1.1.42 | Init:*
                as_manual_logitem = beispiel.suspend.manuell
                
Wird statt `as_manual_include` oder `as_manual_exclude` nur `as_manual_invert` verwendet, ist kein erweitertes Logging möglich.