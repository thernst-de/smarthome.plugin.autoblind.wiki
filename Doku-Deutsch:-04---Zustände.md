##Zustände##
Alle Items unterhalb des Objekt-Items beschreiben Zustände des Objekts ("Zustands-Item"). Die Ids der Zustands-Items sind beliebig. Sie werden als Werte für das über `as_laststate_item_id` angegebene Item verwendet um den aktuellen Zustand abzulegen.
Sofern ein Name für ein Zustands-Item angegeben ist wird dieser als Wert für das über `as_laststate_item_name` angegebene Item verwendet, um den Namen des aktuellen Zustands abzulegen. Wenn kein Name angegeben ist, wird hier ebenfalls die Id des Zustands-Items verwendet.

###Bedingungsgruppen###
Jeder Zustand kann eine beliebige Anzahl von Bedingungsgruppen haben. Es gibt zwei Typen von Bedingungsgruppen
- **Einstiegsbedingungsgruppen**: Bedingungsgruppen die geprüft werden, wenn der aktuelle Status neu ermittelt wird.
- **Ausstiegsbedingungsgruppen**: Bedingungsgruppen die geprüft werden um zu ermitteln, ob er aktuelle Status verlassen werden darf.

Jede Bedingungsgruppe wird durch ein Item ("Bedingungsgruppen-Item") unterhalb des Zustands-Items abgebildet. Ob ein Bedingungsgruppen-Item eine Einstiegs- oder Ausstiegsbedingung definiert, wird über die Id des Items festgelegt:
- Wenn die Id des Items "enter" ist oder mit "enter_" beginnt handelt es sich um eine Einstiegsbedingungsgruppe. 
- Wenn die Id des Bedingungsgruppen-Items "leave" ist oder mit "leave_" beginnt, handelt es sich um eine Ausstiegsbedingungsgruppe.

Eine Bedingungsgruppe kann beliebig viele Bedingungen umfassen. Bedingungen werden als Attribute im Bedingungsgruppen-Item definiert. Details zu den Bedingungen werden unter [Doku Deutsch: 05 Bedingungen](https://github.com/i-am-offline/smarthome.plugin.autoblind/wiki/Doku-Deutsch:-05---Bedingungen) erläutert.

Die folgenden Regeln kommen zur Anwendung:
- Zustände und Bedingungsgruppen werden in der Reihenfolge geprüft, in der sie in der Konfigurationsdatei definiert sind.
- Eine einzelne Bedingungsgruppe ist erfüllt, wenn alle Bedingungen, die in der Bedingungsgruppe definiert sind, erfüllt sind (UND-Verknüpfung). Einschränkungen, die in der Bedingungsgruppe nicht definiert sind, werden nicht geprüft.
- Ein Zustand kann verlassen werden, wenn eine beliebige der definierten Ausstiegsbedingungsgruppen des Zustands erfüllt ist. Die Prüfung ist mit der ersten erfüllten Ausstiegsbedingungsgruppe beendet (ODER-Verknüpfung). Wenn keine Ausstiegsbedingungsgruppe definiert ist, kann der Zustand immer verlassen werden.
- Ein Zustand kann aktueller Zustand werden, wenn eine beliebige der definierten Einstiegsbedingungsgruppen des Zustands erfüllt ist. Die Prüfung ist mit der ersten erfüllten Einstiegsbedingungsgruppe beendet (ODER-Verknüofung). Wenn keine Einstiegsbedingungsgruppe definiert ist, kann der Zustand immer aktueller Zustand werden.
- Ein Zustand der weder Einstiegs- noch Ausstiegsbedingungsgruppen hat kann immer aktueller Zustand werden und immer verlassen werden. Solch ein Zustand kann als Default-Zustand am Ende der Zustände definiert werden.


###Aktionen###
Jeder Zustand kann eine beliebige Anzahl an Aktionen definieren. Sobald ein Zustand aktueller Zustand wird werden alle Aktionen des Zustands ausgeführt. Wenn der Zustand bei weiteren Neuberechnungen des aktuellen Zustand aktuell bleibt, werden die Aktionen unter bestimmten Bedingungen erneut ausgeführt. Details zu den Aktionen werden unter [Doku Deutsch: 06 Aktionen](https://github.com/i-am-offline/smarthome.plugin.autoblind/wiki/Doku-Deutsch:-06---Aktionen) erläutert.

###Items###
Bedingungen und Aktionen beziehen sich überlicherweise auf Items. Diese Items müssen auf Ebene des Objekt-Items über das Attribut `as_item_<Bedingungsname/Aktionsname>` bekannt gemacht werden.

###Beispiel###

    [myFirstAutoBlindControlledObject]
        <Allgemeine Objektkonfiguration>
        as_item_height = raum1.raffstore.height
        as_item_lamella = raum1.raffstore.lamella
        [[day]]
            type = foo
            name = Tag
            [[[enter]]]
                <Bedingungen>
            [[[leave]]]
                <Bedingungen>
            as_set_height = value:0
            as_set_lamella = value:100
        [[night]]
            type = foo
            name = Nacht
            [[[enter_todark]]]
                <Bedingungen um den Zustand anzusteuern, wenn es zu dunkel ist>
            [[[enter_tolate]]]
                <Bedingungen um den Zustand anzusteuern, wenn es zu spät ist>
            [[[leave]]]
                <Bedingungen um den Zustand wieder zu verlassen>
            as_set_height = value:100
            as_set_lamella = value:0    

Objekt | Funktion
-------- | --------
Attribute `as_item_height`, `as_item_lamella` | Definition der Items, die durch die Aktionen `as_set_height` und `as_set_lamella` verändert werden
Attribut `name` | Name des Zustands. Wird in das über `as_laststate_item_name` definierte Item geschrieben, wenn der Zustand aktueller Zustand wird. Der Wert kann z. B. in einer Visualisierung dargestellt werden.
Untergeordnete Items  `enter`, `enter_todark` und `enter_tolate` | Bedingungsgruppen die erfüllt sein müssen, damit ein Zustand aktueller Zustand werden kann.
Untergeordnete Items `leave` (oder `leave_<name>`) | Bedingungsgruppen die erfüllt sein müssen, damit ein Zustand verlassen werden kann, wenn er aktueller Zustand ist.
Attribute `as_set_height` und `as_set_leave` | Neue statische Werte für die Items die über `as_item_height` und `as_item_leave` festgelegt wurden.

###Der Datentyp "AbValue"###
Für viele Attribute im Bereich der Bedingungen und Aktionen wird die Plugin-eigene Datentyp "AbValue" verwendet. Dieser Datentyp ermöglicht die Angabe von Werten auf drei Arten:
- Als statischer Wert:  
`value: [Wert]`
- Als Wert eines Items:  
 `item: [Name des Items, dass den Wert enthält]`
- Als Ergebnis einer Funktionsausführung:  
 `eval: [Funktion, die den Wert liefert]`
Attribute, die diesen Datentyp verwenden sind entsprechend gekennzeichnet.