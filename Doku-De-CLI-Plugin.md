# Zusätzliche Kommandos für das CLI Plugin
Mit dem Pull-Request [103](https://github.com/smarthomeNG/smarthome/pull/103) wurde in smarthomeNG die Möglichkeit geschaffen, dass Plugins zusätzliche CLI-Kommandos registrieren können. 
Sofern die eingesetzte smarthomeNG-Version dies unterstützt, registriert das AutoBlind-Plugin zwei eigene Kommandos beim CLI-Plugin.

__as_list__  
Zeigt eine Liste der Objekt-Items, für die das AutoBlind-Plugin aktiv ist

__as_detail &lt;Id eines Objekt-Items>__  
Zeigt Details zum Objekt Item

