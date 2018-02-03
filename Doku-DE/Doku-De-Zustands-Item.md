# Zustände: Das Zustands-Item
Alle Items unterhalb des Objekt-Items beschreiben Zustände des Objekts ("Zustands-Item"). Die Ids der Zustands-Items sind beliebig. Sie werden als Werte für das über "`as_laststate_item_id`" angegebene Item verwendet um den aktuellen Zustand abzulegen.


    beispiel:
        raffstore1:
            automatik:
                rules:
                    Tag:
                        type: foo
                        name: Tag
                        as_name: eval: sh.eine_funktion()
        

__type (obligatorisch):__  
_Datentp des Items_  

Für das Zustands-Item muss immer der Datentyp "foo" verwendet werden

__name (optional):__  
_Name des Zustands_  

Der Name des Zustands wird im Protokoll sowie als Wert für das über "`as_laststate_item_name`" angegebene Item verwendet. Wenn kein Name angegeben ist, wird hier ebenfalls die Id des Zustands-Items verwendet.

__as_name (optional):__  
_Ermittlung des Namens des Zustands_  

Über das Attribut "`as_name`" kann der im Attribut "`name`" überschrieben werden. Dies wirkt sich jedoch nur auf den Wert aus, der in das über "`as_laststate_item_name`" angegebene Item geschrieben wird. Im Protokoll wird immer der über das Attribut "`name`" angegebene Wert verwendet.  
Der Parameter verwendet den [[Datentyp AbValue|Doku-De-Grundsaetzliches-AbValue]]

## Bedingungsgruppen
Jeder Zustand kann eine beliebige Anzahl von Bedingungsgruppen haben. Jede Bedingungsgruppe definiert ein Set an Bedingungen das überprüft wird, wenn der aktuelle Status neu ermittelt wird. Sobald die Bedingungen einer Bedingungsgruppe vollständig erfüllt sind, kann der Status aktiv werden.

Jede Bedingungsgruppe wird durch ein Item ("Bedingungsgruppen-Item") unterhalb des Zustands-Items abgebildet. Eine Bedingungsgruppe kann beliebig viele Bedingungen umfassen. Bedingungen werden als Attribute im Bedingungsgruppen-Item definiert. Details zu den Bedingungen werden im Abschnitt [[Bedingungen|Doku-De-Bedingungen]] erläutert.

Die folgenden Regeln kommen zur Anwendung:

- Zustände und Bedingungsgruppen werden in der Reihenfolge geprüft, in der sie in der Konfigurationsdatei definiert sind.

- Eine einzelne Bedingungsgruppe ist erfüllt, wenn alle Bedingungen, die in der Bedingungsgruppe definiert sind, erfüllt sind (UND-Verknüpfung). Einschränkungen, die in der Bedingungsgruppe nicht definiert sind, werden nicht geprüft.

- Ein Zustand kann aktueller Zustand werden, wenn eine beliebige der definierten Bedingungsgruppen des Zustands erfüllt ist. Die Prüfung ist mit der ersten erfüllten Bedingungsgruppe beendet (ODER-Verknüpfung). 

- Ein Zustand der keine Bedingungsgruppen hat kann immer aktueller Zustand werden. Solch ein Zustand kann als Default-Zustand am Ende der Zustände definiert werden.

## Aktionen
Jeder Zustand kann eine beliebige Anzahl an Aktionen definieren. Sobald ein Zustand aktueller Zustand wird werden die Aktionen des Zustands ausgeführt. 
Für die Aktionen gibt es vier Ereignisse, die festlegen, wann eine Aktion ausgeführt wird:

* **on_enter**: Aktionen, die beim erstmaligen Aktivieren des Zustands ausgeführt werden
* **on_stay**: Aktionen, die ausgeführt werden, wenn der Zustand zuvor bereits aktiv war und weiterhin aktiv bleibt.
* **on_enter_or_stay**: Aktionen, die ausgeführt werden, wenn der Zustand aktiv ist, unabhängig davon, ob er bereits zuvor aktiv war oder nicht.
* **on_leave**: Aktionen, die ausgeführt werden, direkt bevor ein anderer Zustand aktiv wird.

 Details zu den Aktionen werden im Abschnitt [[Aktionen|Doku-De-Aktionen]] erläutert.

## Items
Bedingungen und Aktionen beziehen sich überlicherweise auf Items. Diese Items müssen auf Ebene des Objekt-Items über das Attribut "`as_item_<Bedingungsname/Aktionsname>`" bekannt gemacht werden.

## Beispiel

    beispiel:
        raffstore1:
            automatik:
                rules:
                    <Allgemeine Objektkonfiguration>
                   
                    Tag:
                        type: foo
                        name: Tag
                        <Aktionen bei Zustand "Tag">
                        enter:
                            <Bedingungen>
                    Nacht:
                        type: foo
                        name: Nacht
                        <Aktionen bei Zustand "Nacht">
                        enter_todark:
                            <Bedingungen um den Zustand anzusteuern, wenn es zu dunkel ist>
                        enter_tolate:
                            <Bedingungen um den Zustand anzusteuern, wenn es zu spät ist>


__Attribute "`as_item_height`" und "`as_item_lamella`":__  
_Definition der Items, die durch die Aktionen "`as_set_height`" und "`as_set_lamella`" verändert werden_  

Die Items werden durch ihre Item-Id angegeben

__Attribut "`name`":__  
_Name des Zustands_  

Der Name wird in das über "`as_laststate_item_name`" definierte Item geschrieben, wenn der Zustand aktueller Zustand wird. Dieser Wert kann z. B. in einer Visualisierung dargestellt werden.

__Attribute "`as_set_height`" und "`as_set_leave`":__  
_Neue statische Werte für die Items die über "`as_item_height`" und "`as_item_leave`" festgelegt wurden_  

__Untergeordnete Items  "`enter`", "`enter_todark`" und "`enter_tolate`":__  
_Bedingungsgruppen die erfüllt sein müssen, damit ein Zustand aktueller Zustand werden kann_  