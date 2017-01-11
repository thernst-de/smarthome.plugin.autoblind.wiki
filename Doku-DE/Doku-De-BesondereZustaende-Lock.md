#Lock - Sperren der automatischen Zustandsermittlung#

Für das Sperren der automatischen Zustandsermittlung führt man ein Sperr-Item ein, dass beispielsweise über einen Taster änderbar ist.

Die Sperre soll aktiv sein, wenn das Sperr-Item den Wert `True` hat.

##Das Sperr-Item##
Das Sperritem definiert man wie folgt:

    [beispiel]
        [[lock]]
            [[[item]]]
                type = bool
                name = Sperr-Item
                visu_acl = rw
                cache = on

##Der Sperrzustand##
Der Sperrzustand geht allen anderen Zuständen vor und wird deshalb als erster Zustand definiert. 

Zudem muss eine Änderung des Sperr-Items direkt eine Zustandsermittlung auslösen, das Sperr-Item wird daher in die Liste der `eval_trigger` aufgenommen.

Einstiegsbedingung für den Sperrzustand ist nun einfach, dass das Sperr-Item den Wert `True` hat. Für das Sperr-Item werden in diesem Beispiel keinerlei Aktionen definiert. Solange also das Sperr-Item aktiv ist, passiert: nichts.

    [beispiel]
        [[lock]]
            [[[rules]]]
                # Sperr-Item zu eval_trigger:
                eval_trigger = <andere Einträge> | beispiel.lock.item
                
                # Items für Bedingungen und Aktionen 
                as_item_lock = beispiel.lock.item
                
                [[[[lock]]]]
                    type = foo
                    name = Manuell gesperrt
                                       
                    [[[[[enter]]]]]
                        as_value_lock = true

Bei der Zustandsermittlung die Reihenfolge der Definition der Zustände relevant. Da der Sperrzustand allen anderen Zuständen vorgeht ist er üblicherweise der erste Zustand in der Definition.