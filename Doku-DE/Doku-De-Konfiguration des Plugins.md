#Konfiguration des Plugins#
 
Um das AutoBlind Plugin zu verwenden müssen die folgenden Zeilen in die plugin.conf Datei der smarthomeNG Installation eingetragen werden.

    [autoblind]
        class_name = AutoBlind
        class_path = plugins.autoblind
        #startup_delay_default = 10
        #suspend_time_default = 3600
        #laststate_name_manually_locked = Manuell gesperrt
        #laststate_name_suspended = Ausgesetzt bis %X
        #log_level = 0
        #log_directory = var/log/AutoBlind/
        #log_maxage = 0

Auskommentierte Attribute sind Vorgabewerte, die nach den eigenen Bedürfnissen angepasst werden können.

__class_name (obligatorisch):__  
_Name der Plugin-Klasse_

Für das AutoBlind Plugin immer "`AutoBlind`"!

__class_path (obligatorisch):__  
_Pfad zur Plugin-Klasse_

Für das AutoBlind Plugin immer "`plugins.autoblind`"!

__startup_delay_default (optional):__  
_Vorgabewert für die Startverzögerung der ersten Zustandsermittlung beim Start von smarthomeNG_

Beim Starten von smarthomeNG dauert es üblicherweise einige Sekunden, bis alle Items initialisiert sind. Um zu verhindern, dass die erste Zustandsermittlung stattfindet, bevor alle Items ihren Initialwert haben, wird die erste Zustandsermittlung verzögert. Die Dauer der Verzögerung kann bei den Objekt-Items angegeben werden. Wenn bei einem Objekt-Item kein Wert angegeben ist, wird der hier angegebene Standardwert verwendet. Wenn kein abweichender Standardwert in der Plugin-Konfiguration angegeben ist, ist der Vorgabewert 10 Sekunden.

Folgende Werte sind möglich:

_Zahl größer 0:_  
Angabe der Startverzögerung in Sekunden. Während der Startverzögerung sind die Auslöser der Zustandsermittlung inaktiv. Sie werden erst nach Ablauf der Startverzögerung und der ersten Zustandsermittlung aktiviert.

_0:_  
Keine Startverzögerung. Die erste Zustandsermittlung wird direkt nach der Initialisierung des Objekt-Items durchgeführt. Anschließend werden die Auslöser für die Zustandsermittung aktiviert.

_-1:_  
Es wird keine erste Zustandsermittlung durchgeführt. Nach der Initialisierung des Objekt-Items sind alle Auslöser für die Zustandsermittlung aktiv.

__suspend_time_default (optional):__  
_Vorgabezeit zur Unterbrechung der automatischen Steuerung nach manuellen Aktionen_

Nach manuellen Aktionen kann die Automatik für eine bestimmte Zeit Unterbrochen werden. Die Dauer dieser Unterbrechungen kann bei den Objekt-Items angegeben werden. Die Einheit für den Wert sind Sekunden. Wenn bei einem Objekt-Item kein Wert angegeben ist, wird der hier angegebene Standardwert verwendet. Wenn kein abweichender Standardwert in der Plugin-Konfiguration angegeben ist, ist der Vorgabewert 3600 Sekunden (1 Stunde)

__laststate_name_manually_locked (optional):__  
_Text der als "laststate_name" angezeigt wird, wenn die Automatik manuell gesperrt wurde_

Wenn hier kein abweichender Text angegeben ist, wird als Vorgabewert "Manuell gesperrt" verwendet.

__laststate_name_suspended (optional):__  
_Text der als "laststate_name" angezeigt wird, wenn die Automatik nach manuellen Aktionen zeitweise unterbrochen wurde_

Der angegebene Text wird als Basis für die Funktion time.strftime verwendet, die die Endzeit der unterbrechung einfügt. Siehe auch [strftime() and strptime() Behavior](https://docs.python.org/3/library/datetime.html#strftime-strptime-behavior) für weitere Informationen zur Zeitformatierung
Wenn hier kein abweichender Text angegeben ist, wird als Vorgabewert "Ausgesetzt bis %X" verwendet.