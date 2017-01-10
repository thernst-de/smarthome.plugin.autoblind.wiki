#Installation#
Das Plugin wird in einem Repository auf GitHub zur Verfügung gestellt. Es gibt zwei Möglichkeiten zur Installation:

##Installation als Git-Submodule###
Wenn man bereits das smarthomeNG-Repository von GitHub geklont hat, kann man das AutoBlind-Plugin als submodule in das eigene smarthomeNG repository einbinden:

    cd [smarthomeNG Basisverzeichnis]/plugins
    git submodule add https://github.com/i-am-offline/smarthome.plugin.autoblind.git autoblind
    cd autoblind
    git checkout master

Man kann nun alle erforderlichen Aktionen (wie fetch, pull, checkout, ...) im Submodul ausführen, wenn man innerhalb des plugins/autoblind Verzeichnis ist

Siehe auch [Git-Tools-Submodules](https://git-scm.com/book/de/v1/Git-Tools-Submodule) für weitere Informationen zu git Submodulen.

Wenn man das AutoBlind Plugin als Submodul hinzugefügt hat, muss das Submodul nach dem Clonen des eigenen Repositories noch aktualisiert werden:
`git submodule init` initialisiert alle Submodule, 
`git submodule update` aktualisiert alle Submodule auf die hinterlegte Version

##Installation ohne Git##
Wenn man kein Git nutzt, kann man das Plugin aus dem [GitHub Repository](https://github.com/i-am-offline/smarthome.plugin.autoblind) herunterladen. Die Zip-Datei muss dann entpackt und die Dateien nach [smarthomeNG Basisverzeichnis]/plugins/autoblind kopiert werden.

Beim Herunterladen von GitHub muss man darauf achten, aus welchem Zweig ("Branch") man das Plugin herunterläd. In den einzelnen Zweigen liegen unterschiedliche Entwicklungsstände des Plugins. Die wichtigsten Zweige sind:

* __develop:__ Entwicklungszweig. Änderungen werden in der Regel hier eingebaut.
* __master:__ Stabilster Zweig mit seltenen Änderungen. Wenn die Version im Entwicklungszweig eine gewisse Reife erreicht hat, werden die Änderungen aus develop in master übernommen.
* __feature/*:__ Zweige zum Austesten bestimmer Funktionalitäten. Änderungen werden entweder in den develop-Zweig übernommen oder wieder verworfen