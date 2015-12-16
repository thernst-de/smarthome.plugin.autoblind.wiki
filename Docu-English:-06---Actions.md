##Actions##
Like conditions, every action requires a name, too. The action name is again arbitrary and just used in the attribute naming. The names of all attributes belonging to one action follow the same pattern `as_<function name>_<action name>`

Currently there are three types of actions that can be performed:
* An item can be set to a value
* A function can be run
* A logic can be triggered

###Setting an item to value###
The item to be changed has to be defined as attribute in the object item named `as_item_<action name>`.
The value for the item has to be defined as attribute in the state item named `as_set_<action name>`.

The attribute `as_set_<action name>` also uses [data type AbValue](https://github.com/i-am-offline/smarthome.plugin.autoblind/wiki/Docu-English:-04---States#data-type-abvalue). The value to which the item will be set can therefore be a static value, the value of an item or the result of evaluating a function.

Es ist möglich eine Minimumabweichung für Änderungen zu definieren. Wenn die Differenz zwischen dem aktuellen Wert des Items und dem ermittelten neuen Wert kleiner ist als die festgelegte Minimumabweichung wird keine Änderung vorgenommen. Die Minimumabweichung wird über das Attribut `as_mindelta_<Aktionsname>` auf der Ebene des Objekt-Items festgelegt. Auch hier wird der [Datentyp AbValue](https://github.com/i-am-offline/smarthome.plugin.autoblind/wiki/Doku-Deutsch:-04---Zust%C3%A4nde#der-datentyp-abvalue) verwendet

It is possible to define a minimum delta for changes. If the difference between the current value of an item and the new value is less than the configured delta, no change will be made. This can be done with attribute `as_mindelta_<action name>` in the object item. Here [data type AbValue](https://github.com/i-am-offline/smarthome.plugin.autoblind/wiki/Docu-English:-04---States#data-type-abvalue) is being used, too.

###Running a function###
A function to run van be defined as attribute in the state item named `as_run_<actionname>`. This is similar to execute a function to get the value for an item, but it does not need an item and just ignores any return value of the function.

    as_run_<action name> = eval:(function)

###Trigger logics###
Instead of setting an item to an value it is also possible to trigger a logic. To do so, the logic to trigger has to be named using the attribute `as_trigger_<actionname>`.
You can add a value that should be sent to the logic by adding  `:<value>` after the logic name in the attribute value

###Predefined action functions###
The AutoBlind plugin provides a set of predefined functions that can easily be used for `as_set_<actionname>` and `as_run_<actionname>` actions. These functions are contained in a class which is instanciated just before executing an action if required. The following functions can be used:

**Calculate lamella angle for sun tracking**
 
    as_set_(action name) = eval:autoblind_eval.sun_tracking()
    
**Random integer value**
    
    as_set_(action name) = eval:autoblind_eval.get_random_int(min,max)
    
Set `min` and `max` to the minimum/maximum value of the number you want to receive. You can omit min and max, the defaults are 0 for min and 255 for max.

**Run a shell command**

    as_set_(action name) = eval:autoblind_eval.execute(command)
    
Run shell command `command`

###Example###

    [myFirstAutoBlindControlledObject]
            <...>
            as_item_height = room1.raffstore.height
            as_mindelta_height = 10
            as_item_lamella = room1.raffstore.lamella
            as_mindelta_lamella = 5
            [[twilight]]
                <...>
                as_set_height = value:100
                as_set_lamella = value:25
            [[night]]
                <...>
                as_set_height = value:100
                as_set_lamella = value:0
            [[suntracking]]
                <...>
                as_set_height = value:100
                as_set_lamella = eval:autoblind_eval.sun_tracking()
            [[logic]]
                <...>
                as_trigger_logic1 = myLogic:42