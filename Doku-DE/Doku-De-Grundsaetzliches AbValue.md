#Der Datentyp "AbValue"#
Für viele Attribute im Bereich der Bedingungen und Aktionen wird der Plugin-eigene Datentyp "AbValue" verwendet. Dieser Datentyp ermöglicht die Angabe von Werten auf drei Arten:

- Als statischer Wert:  
  `value: [Wert]` oder nur `[Wert]`

- Als Wert eines Items:  
  `item: [Name des Items, dass den Wert enthält]`
 
- Als Ergebnis einer Funktionsausführung (siehe auch [[Vordefinierte Funktionen|Doku-De-Vordefinierte-Funktionen]]):  
  `eval: [Funktion, die den Wert liefert]`
  
- Als Wert einer [[Variable|Doku-De-Variablen]] des AutoBlind Plugins:  
  `var: [Variablenname]`
 
Attribute, die diesen Datentyp verwenden sind entsprechend gekennzeichnet.

##Beispiele##

__Angabe des Wertes "100":__

        as_set_height = 100
        
oder auch:

        as_set_height = value: 100
        
__Übernahme des Werts aus dem Item "test.wert"__

        as_value_wert = item: test.wert
        
__Ausführen einer Funktion und verwenden des Rückgabewerts der Funktion__

        as_set_lamella = eval:autoblind_eval.sun_tracking()
        
__Verwenden einer Variable des Plugins__

        as_value_laststate = var:current.state_id