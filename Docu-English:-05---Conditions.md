##Conditions##
Every condition requires three main things:
* A name identifying the condition and the elements belonging to the condition
* Some limits to check if the condition is fulfilled
* Something to get a current value to check against the conditions

The name is arbitrary and just used in the attribute naming. The names of all attributes belonging to one condition follow the same pattern `as_<function name>_<condition name>`
There are some "special" condition names explained later

The limits are defined inside the condition set items. The following limits are possible:

limit | attribute | function
------|-----------|----------
minimum | `as_min_<condition name>` | The condition is fulfilled if the current value is greater than the given minimum
maximum | `as_max_<condition name>` | The condition is fulfilled if the current value is lower than the given maximum
distinct value | `as_value_<condition name>` | The condition is fulfilled if the current value is equal the given value
negate | `as_negate_<condition name>` | The value condition is negated
minimum age | `as_agemin_<condition_name>` | The condition is fulfilled if the age of the item used to retrieve the value is greater than the given minimum
maximum age | `as_agemax_<condition_name>` | The condition is fulfilled if the age of the item used to retrieve the value is lower than the given maximum
negate age | `as_agenegate_<condition_name>` | The age condition is negated

The current value can either be provided by an item or by an eval function. If both are given, the item is used and eval is ignored.
The name of the item or the eval function are set by specific attributes `as_item_<condition name>` or `as_eval_<condition name>` in the object item. Their name has also to correspond with the condition name. Obviously, age related conditions (`as_agemin_<condition name>`, `as_agemax_>condition name>`, `as_agenegate_<condition_name>`) can only be used when the value is provided by an item.

For `as_min_<Bedingungsname>`, `as_max_<Bedingungsname>` and `as_value_<Bedingungsname>` as well as for `as_agemin_<Bedingungsname>` and `as_agemax_<Bedingungsname>` [data type AbValue](https://github.com/i-am-offline/smarthome.plugin.autoblind/wiki/Docu-English:-04---States#data-type-abvalue) is being used. Values can be specified statically, via an item or as result of a function.

Attributes `as_negate_<Bedingungsname>` und `as_agenegate_<Bedingungsname>` are of data type boolean, valid values are "true", "1", "yes", "on" and accordingly "false", "0", "no", "off".

####Example####

    [myFirstAutoBlindControlledObject]
            <...>
            as_item_height = room1.raffstore.height
            as_item_lamella = room1.raffstore.lamella
            as_item_brightness = my.wetherstation.brightness
            [[twilight]]
                type = foo
                name = Twilight                
                as_set_height = value:100
                as_set_lamella = value:25
                [[[enter]]]                    
                    as_min_brightness = 500
                    as_max_brightness = value:1000
                
            [[night]]
                type = foo
                name = Night                
                as_set_height = value:100
                as_set_lamella = value:0
                [[[enter_todark]]]
                    as_max_brightness = 500
                
            [[special]]
                type = foo
                name = Some special condition set
                as_set_height = value:66
                as_set_lamella = value:33
                [[[enter]]]
                    as_min_brightness = item:an.item.returning.the.value
                    as_max_brightness = eval:sh.an.item.returning.the.value() + 500
                          
                          
###"Special" conditions###
For some conditions you do not need to set an item or eval-function to determine the current value. The plugin will do this for you if you use some predefined condition names. These condition names should therefore not be used for your other conditions.

The following "special" condition names can be used:

name | meaning | hints
---- | ------- | --------
time | Current time |Values for `as_value_time`, `as_min_time` and `as_max_time` need to be given in format "hh:mm". 24h time is being used. Examples: "08:00" or "13:37". To mark the end of the day, the value "24:00" can be used, which is automatically converted to "23:59:59" for the checks.
weekday | Day of week | 0 = Monday, 1 = Tuesday, 2 = Wednesday, 3 = Thursday, 4 = Friday, 5 = Saturday, 6 = Sunday
month | Month | 1 = January, ..., 12 = December
sun_azimut |Sun position (horizontal angle) |Azimut is the compass direction in which the sun is, seen from one's current position. The azumut is calculated by smarthome.py based on current time and position. See [Smarthome.py documentation](http://mknx.github.io/smarthome/logic.html#sh-sun) for requirements. Example values: 0 → Sun exactly in the North, 90 → Sun exactly in the East, 180 → Sun exactly in the South, 270 → Sun exactly in the West
sun_altitude | Sun position (vertical angle) | Altitude is the angle in which the sun is above the horizon. The altitude is calculated by smarthome.py based on current time and position. See [Smarthome.py documentation](http://mknx.github.io/smarthome/logic.html#sh-sun) for requirements. Example values: negative → Sun below horizon, 0 → Sunrise/Sunset, 90 → Sun exactly in zenith (occurs only in equatorial areas)
age | Time since last change of state (seconds) | The age is being calculated via the last change of the item given with attribute `as_laststate_item_id`.
delay | Time since enter conditions of state are not matched (seconds) | Time will be reset if an enter condition set of the state is fulfilled.
random | Radom number between 0 and 100 | If you want to do something randomly with a probability of 60%, e.g. use condition `max_random = 60` 
laststate | Id of the state item of the previous state | Important: the full item path is required here!