##Vorgabezustände verwenden##
Es ist möglich Vorgabezustände in der Konfiguration zu definieren und diese später für konkrete Objekte anzuwenden. Dabei können im konkreten Zustand auch Einstellungen des Vorgabezustands überschrieben werden.

Vorgabezustände werden als Item an beliebiger Stelle innerhalb der Item-Struktur definiert. Es ist sinnvoll, die Vorgabezustände unter eingem gemeinsamen Item zusammenzufassen. Innerhalb der Vorgabezustand-Items stehen die gleichen Möglichkeiten wie in normalen Zustands-Items zur Verfügung. Das dem Vorgabezustands-Item übergeordnete Item darf nicht das Attribut `as_plugin = active` haben. Im Item über dem Vorgabezustands-Item können jedoch Items über `as_item_<Bedingungsname|Aktionsname>` angegeben werden. Diese stehen in den Vorgabezuständen und in den von den Vorgabezuständen abgeleiteten Zuständen zur Verfügung und müssen so nicht jedes mal neu definiert werden.

Im konkreten Zustands-Item kann das Vorgabezustand-Item über das Attribut

    as_use = <Id des Vorgabezustand-Item>

eingebunden werden. Die Vorgabezustand-Items können geschachtelt werden, dass heißt ein Vorgabezustand kann also selbst wiederum über `as_use` von einem weiteren Vorgabezustand abgeleitet werden. Um unnötige Komplexität und Zirkelbezüge zu vermeiden ist die maximale Tiefe jedoch auf 5 Ebenen begrenzt.

###Beispiel###
                
    [autoblind]
        [[default]]
            <...>
            [[[night]]]
                <...>
                [[[[enter]]]]
                    (...)
                as_set_height = value:100
                as_set_lamella = 0
            [[[dawn]]]
                <...>
                [[[[enter]]]]
                    <...>
                as_set_height = value:100
                as_set_lamella = 25
                
            [[[dusk]]]
                <...>
                [[[[enter]]]]
                    <...>
                as_set_height = value:100
                as_set_lamella = 75
                    
            [[[day]]]
                <...>
                [[[[enter]]]]
                    <...>
                as_set_height = value:0
                as_set_lamella = 100
                                 
    [myFirstAutoBlindControlledObject]
            (...)
            as_item_height = raum1.raffstore.height
            as_item_lamella = raum1.raffstore.lamella
            [[night]]
                as_use = autoblind.default.night
                [[[enter_additional]]]
                    <... zusätzliche Einstiegsbedingung ...>
            [[dawn]]
                as_use = autoblind.default.dawn
            [[dusk]]
                as_use = autoblind.default.dusk
                [[[enter]]]
                    <... Änderungen an der Einstiegsbedingung des Vorgabezustands ...>
            [[suntracking]]
                (...)
                as_set_height = value:100
                as_set_lamella = eval:autoblind_eval.SunTracking()
            [[day]]
                as_use = autoblind.default.day
            
Wie hier erkennbar ist werden die Items und die Werte für die Aktionen an unterschiedlichen Stellen festgelegt. Die Items werden im konkreten Objekt-Item definiert, während die Werte im Vorgabezustand festgelegt werden. Analog kann mit Bedingungen verfahren werden.