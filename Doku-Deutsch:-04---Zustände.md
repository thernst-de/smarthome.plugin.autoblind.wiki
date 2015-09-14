##Zustände##
Alle Items unterhalb des Objekt-Items beschreiben Zustände des Objekts ("Zustands-Item"). Die Ids der Zustands-Items sind beliebig. Sie werden als Werte für das über `as_laststate_item_id` angegebene Item verwendet um den aktuellen Zustand abzulegen.
Sofern ein Name für ein Zustands-Item angegeben ist wird dieser als Wert für das über `as_laststate_item_name` angegebene Item verwendet, um den Namen des aktuellen Zustands abzulegen. Wenn kein Name angegeben ist, wird hier ebenfalls die Id des Zustands-Items verwendet.

###Bedingungsgruppen###
Jeder Zustand kann eine beliebige Anzahl von Einstiegs- und Ausstiegsbedingungsgruppen haben. Ein Zustand kann aktueller Zustand werden, wenn eine der Einstiegsbedingungsgruppen vollständig erfüllt ist. Sobald ein Zustand aktueller Zustand ist kann er, sofern er über Ausstiegsbedingungsgruppen verfügt, nur verlassen werden, wenn eine der Ausstiegsbedingungsgruppen vollständig erfüllt ist. 
Innerhalb jeder Bedingungsgruppe können beliebig viele Bedingungen definiert werden. 
Zustände ohne Einstiegsbedingungsgruppen können immer aktueller Zustand werden. Zustände ohne Ausstiegsbedingungsgruppen können immer verlassen werden. Dies kann beispielsweise dazu verwendet werden, um einen Defaultzustand zu definieren.
Details zu den Bedingungsgruppen finden sich im nächsten Abschnitt der Dokumentation.

###Aktionen###
Jeder Zustand kann eine beliebige Anzahl an Aktionen definieren. Sobald ein Zustand aktueller Zustand wird werden alle Aktionen des Zustands ausgeführt. Wenn der Zustand bei weiteren Neuberechnungen des aktuellen Zustand aktuell bleibt, werden die Aktionen unter bestimmten Bedingungen erneut ausgeführt.
Aktionen werden durch die Attribute `as_set_<Aktionsname>`, `as_trigger_<Aktionsname>` oder `as_run_<Aktionsname>` definiert.

###Items###
Bedingungen und Aktionen beziehen sich überlicherweise auf Items. Diese Items müssen auf Ebene des Objekt-Items über das Attribut `as_item_<Bedingungsname/Aktionsname>` bekannt gemacht werden.

###Beispiel###

    [myFirstAutoBlindControlledObject]
        <Allgemeine Objektkonfiguration>
        as_item_height = raum1.raffstore.height
        as_item_lamella = raum1.raffstore.lamella
        [[day]]
            type = foo
            name = Tag (statisch)
            [[[enter]]]
                <Bedingungen>
            [[[leave]]]
                <Bedingungen>
            as_set_height = value:100
            as_set_lamella = value:0    