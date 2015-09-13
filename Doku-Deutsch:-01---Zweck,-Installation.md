##Beschreibung der Funktionalität##

Über zusätzliche Items in den items/*.conf-Dateien können Objekte definiert werden, die eine beliebige Anzahl benutzerdefinierter Status haben. Jeder Status kann Sets von Einstiegs- und Ausstiegsbedingungen haben, sowie diverse Aktionen auslösen, wenn der Status aktiv wird. In regelmäßigen Intervallen werden die Status für jedes Objekt geprüft.

- Wenn die Ausstiegsbedingungen des aktuellen Status nicht erfüllt sind bleibt das Objekt im aktuellen Status.
- Wenn der aktuelle Status verlassen werden kann werden alle Status in der Reihenfolge in der sie in der Konfigurationsdatei definiert sind abgeprüft.
- Der erste Status bei dem ein Satz Einstiegsbedingungen vollständig erfüllt ist, wird zum aktuellen Status. Die Aktionen die für diesen Status definiert sind werden ausgeführt.
- Wenn kein passender Status gefunden wird passiert nichts. Das Objekt verbleibt im vorherigen Status.

Die folgenden Bedingungen können Teil der Bedingungen sein:
- Tageszeit (Minimum, Maximum, Wert)
- Wochentag (Minimum, Maximum, Wert)
- Azimut der Sonne (Minimum, Maximum, Wert)
- Altitude der Sonne (Minimum, Maximum, Wert)
- Alter des aktuellen Status (Minimum, Maximum, Wert)
- Wartedauer beim Verlassen des aktuellen Status (Minimum, Maximum, Wert)
- Zufallszahl (Minimum, Maximum, Wert)
- Vorheriger Status (Wert)
Zusätzlich können beliebige Items als Bedingungen geprüft werden (Minimum, Maximum oder Wert)

Der ursprüngliche Zweck dieses Plugins war es, Jalousien zu steuern. Mit den steigenden Anforderungen hat es sich jedoch zu einem Pluin entwickelt, mit dem nahezu alles gesteuert werden kann. Im Prinzip ist es ein [Endlicher Automat](https://de.wikipedia.org/wiki/Endlicher_Automat).

##Installation##
Um das AUtoBlind plugin zu verwenden, kannes als submodule in das eigene smarthome.py repository eingebunden werden:

    cd [smarthome.py Basisverzeichnis]/plugins
    git submodule add https://github.com/i-am-offline/smarthome.plugin.autoblind.git autoblind
    cd autoblind
    git checkout master

Man kann nun alle erforderlichen Aktionen (wie fetch, pull, checkout, ...) im Submodul ausführen, wenn man innerhalb des plugins/autoblind Verzeichnis ist

Siehe auch [Git-Tools-Submodules](https://git-scm.com/book/de/v1/Git-Tools-Submodule) für weitere Informationen zu git Submodulen.

Wenn man das AutoBlind Plugin als Submodul hinzugefügt hat, muss das Submodul nach dem Clonen des eigenen Repositories noch aktualisiert werden:
`git submodule init` initialisiert alle Submodule, 
`git submodule update` aktualisiert alle Submodule auf die hinterlegte Version