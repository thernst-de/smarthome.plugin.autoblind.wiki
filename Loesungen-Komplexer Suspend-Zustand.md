#Komplexer Suspend-Zustand#

Das folgende Beispiel zeigt einen komplexen Suspend-Zustand.

Das Item `test.suspend.item` sowie die Zustände `state1` und `state2` stellen dabei einen einfachen Umschalter dar. Bei jedem Triggern der Zustandsermittlung wird der Wert des Items zwischen `True` und `False` umgeschaltet.

Für den Suspend-Zustand sind folgende Teile relevant: 

* Das Item `test.suspend.suspend`: Dieses Item bestimmt, ob der Suspend-Zustand aktiv ist.
* Das Item `test.suspend.manuell`: Dieses Item kapselt alle manuellen Betätigungen, die den Suspend-Zustand auslösen sollen
* Das Item `test.suspend.suspend_time`: In diesem Item ist die Dauer des Suspends festgelegt.
* Das Item `test.suspend.rules.suspend`: Dies ist das Item, dass den Suspend-Zustand definiert. In diesem Item, sowie in den untergeordneten Items werden die Bedingungen und Aktionen für den Suspend-Zustand festgelegt.

Die Besonderheiten an diesem Beispiel:

* Die Dauer des Suspend-Zustands wird über ein Item festgelegt. Sie ist damit dynamisch und kann selbst während der Suspend-Zustand aktiv ist geändert werden
* Für die Zustände `state1` und `state2` wird der Name des Zustands in `test.suspend.autostate_name` geschrieben, wenn diese Zustände aktiv sind. Für den Suspend-Zustand wird jedoch stattdessen "Suspend bis [Endezeit]" in dieses Item geschrieben.
* Wenn der Suspend-Zustand aktiv ist, wird automatisch eine Neuermittlung des Zustands direkt nach Ablauf der Suspend-Zeit eingeplant.
* Weitere manuelle Bedienungen während der Suspend-Zustand aktiv ist, lassen die Suspend-Zeit neu beginnen.
* Wird die Zustandsermittlung durch andere Auslöser neu ausgelöst, während der Suspend-Zustand aktiv ist, bleibt der Suspend-Zustand aktiv. Die Suspend-Zeit läuft weiter.
* Es gibt zwei Möglichkeiten, den Suspend-Zustand zu beenden:
  1. Durch Auflauf der Suspendzeit.
  2. Durch Setzen des Items `test.suspend.suspend` auf den Wert `False`

	[test]	
		type = foo
		
		[[suspend]]
			name = AutoBlind Suspend Beispiel
			type = foo

			[[[item]]]			
				name = Dummy Item
				type = bool
				value = False

			[[[suspend_time]]]
				name = Suspendzeit in Minuten
				type = num
				value = 2
				
			[[[autostate_id]]]
				name = Id des aktuellen Zustands
				type = str

			[[[autostate_name]]]
				name = Name des aktuellen Zustands
				type = str

			[[[manuell]]]
				type = bool
				name = Manuelle Betätigung
				eval_trigger = test.suspend.item
				as_manual_invert = true

			[[[suspend]]]
				type = bool
				name = Suspend Item

			[[[rules]]]
				type = bool
				name = Automatik Test Suspend
				# Dies ist ein Objekt-Item für das AutoBlind-Plugin:
				as_plugin = active
				
				# Zustandsermittlung bei Änderung dieser Items triggern
				eval_trigger = test.suspend.manuell |test.suspend.suspend
				
				# Items für Id und Namen des letzten Zustands zuweisen
				as_laststate_item_id = ..autostate_id
				as_laststate_item_name = ..autostate_name
				
				#Items für Bedingungen und Aktionen zuweisen
				as_item_suspend = ..suspend
				as_item_manuell = ..manuell
				as_item_retrigger = .
				as_item_test = ..item
				
				# Suspendzeit für dieses Item festlegen (Berechnung der Sekunden aus dem Wert des Items "test.suspend.suspend_time")
				as_suspend_time = eval:autoblind_eval.get_relative_itemvalue('..suspend_time') * 60
				
				# Item beim Start nicht automatisch triggern
				as_startup_delay = -1

				[[[[suspend]]]]
				    type = foo
				    name = Ausgesetzt
				    
				    # Wert für den Namen des Zustands in autostate_name durch eine Funktion ermitteln (hier: Ende des Suspends anzeigen)
				    as_name = eval:autoblind_eval.insert_suspend_time("..suspend", "Suspend bis %X")

				    [[[[[on_enter_or_stay]]]]]
					type = foo
					name = Ausführen immer wenn ein Zustand aktiv ist
					# Suspend-Item setzen
					as_action_suspend = function: special | value: suspend:..suspend,..manuell | order: 1
					# Automatischen Retrigger nach Ablauf der Suspend-Zeit einplanen
					as_action_retrigger = function: set | value: True | delay: var:item.suspend_remaining | order: 2
				    
				    [[[[[on_leave]]]]]
					type = foo
					name = Ausführen beim Verlassen des Zustands
					# Suspend-Item zurücksetzen
					as_action_suspend = function: set | value: False

				    [[[[[enter_manuell]]]]]
					type = foo
					name = Bedingung: Suspend beginnen
					#Bedingung: Manuelle Aktion wurde durchgeführt
					as_value_trigger_source = test.suspend.manuell

				    [[[[[enter_stay]]]]]
					type = foo
					name = Bedingung: Im Suspend verbleiben
					#Bedingung: Suspend ist aktiv
					as_value_laststate = var:current.state_id
					#Bedingung: Suspendzeit ist noch nicht abgelaufen
					as_agemax_manuell = var:item.suspend_time
					#Bedingung: Suspend-Item wurde nicht extern geändert
					as_value_suspend = True

				# Hier kommen nun zwei zusätzliche Zustände. Diese sind für den Suspend nicht relevant,
				#dienen aber der Vollständigkeit des Beispiels
				[[[[state1]]]]
					type = foo
					name = Status 1
					as_set_test = True
					[[[[[enter]]]]]
						type = foo
						as_value_test = False
					
				[[[[state2]]]]
					type = foo
					name = Status 2
					as_set_test = False
					[[[[[enter]]]]]
						type = foo
						as_value_test = True

