#Full example#

First, we are defining some default states:

    [autoblind]
        [[default]]            
            as_item_temperature = weatherstation.temperature
            [[[night]]]
                name = Night
                as_set_height = value:100
                as_set_lamella = 0
                [[[[enter]]]]
                    as_max_brightness = 500
                    as_min_time = 09:00
                    as_max_time = 19:00
                    as_negate_time = True
            [[[dawn]]]
                name = "Twilight in the morning"
                as_set_height = value:100
                as_set_lamella = 25          
                [[[[enter]]]]
                    as_min_brightness = 500
                    as_max_brightness = 1000      
            [[[dusk]]]
                name = "Twilight in the evening"
                as_set_height = value:100
                as_set_lamella = 75
                [[[[enter]]]]
                    as_min_brightness = 500
                    as_max_brightness = 1000
            [[[suntrack]]]
                name =  "Day (suntracking)"
                [[[[enter]]]]
                    as_min_brightness = 50000
                    as_min_sun_azimut = 140
                    as_max_sun_azimut = 220
                    as_min_sun_altitude = 20
                    as_min_temperature = 25
                 [[[[leave_todark]]]]
                    as_max_brightness = 30000
                    as_min_delay = 1200
                 [[[[leave_azimut]]]
                    as_min_sun_azimut = 140
                    as_max_sun_azimut = 220
                    as_negate_sun_azimut = True                 
            [[[day]]]
                name = "Day (static)"
                as_set_height = value:0
                as_set_lamella = 100
                             
__Remarks:__
- Notice that there is no attribute `as_plugin` for these items. 
- The item to determine the temperature is configured in the default states. You can use conditions for this item in the defaults and in the specific state items which import default states.
- The item to determine the brightness is not configured in the default states. You need to make sure that every specific object that imports the default states has a definition for the brightness item. However, different objects can import the same default states but use different items for the brightness.
- Condition item "autoblind.default.night.enter": Time is negated, in this case the state can be entered between 19:00 and 09:00 o'clock if brightness is less than 500.
- State item "autoblind.default.suntrack" has two leave conditions. "leave_todark" is fulfilled if brightness is to low for at least 1200 seconds. "leave_azimut" is fulfilled if the sun position is out of range.                                 
                                 
                                 
Then we need the items for the blind we want to automate:

    [room1]
        [[raffstore]]
            name = Raffstore Room 1
            [[[auto_lock]]]
                type = bool
                knx_dpt = 1
                knx_send = 1/1/7
                knx_status = 1/1/8
                knx_listen = 1/1/7 | 1/0/7
                visu_acl = rw
                cache = on
            [[[auto_suspend]]]
                type = bool
                knx_dpt = 1
                knx_send = 1/1/9
                visu_acl = r  
            [[[auto_laststate_id]]]
                type = str
                visu_acl = r
                cache = on
            [[[auto_laststate_name]]]
                type = str
                visu_acl = r
                cache = on
            [[[updown]]]
                type = bool
                knx_dpt = 1
                knx_send = 1/1/1
                visu_acl = rw
                enforce_updates = on
            [[[stepstop]]]
                type = bool
                knx_dpt = 1
                knx_send = 1/1/2
                visu_acl = rw
                enforce_updates = on
            [[[height]]]
                type = num
                knx_dpt = 5.001
                knx_send = 1/1/3
                knx_init = 1/1/4
                visu_acl = rw
                cache = on
            [[[lamella]]]
                type = num
			    knx_dpt = 5.001
			    knx_send = 1/1/5
			    knx_init = 1/1/6
			    visu_acl = rw
			    cache = on
			
Now we can add our specific AutoBlind object item with all required subitems to controll this blind.            
            
    [myFirstAutoBlindControlledObject]
        type = bool
        name = Some very nice example
        as_plugin = active
        cycle = 300
        as_lock_item = room1.raffstore.auto_lock
        as_suspend_item = room1.raffstore.auto_suspend
        as_suspend_time = 7200
        as_suspend_watch = room1.raffstore.updown | room1.raffstore.stepstop
        as_laststate_item_id = room1.raffstore.auto_laststate_id
        as_laststate_item_name = room1.raffstore.auto_laststate_name        
        as_item_height = room1.raffstore.height
        as_item_lamella = room1.raffstore.lamella
        as_item_presence = room1.presence
        as_item_brightness = weatherstation.brightness
        [[night]]
            as_use = autoblind.default.night
            [[[enter_presence]]]
                as_max_brightness = 750
                as_min_time = 09:00
                as_max_time = 19:00
                as_negate_time = True
                as_value_presence = True
            [[[[enter]]]]
                as_value_presence = False
                                        
        [[dawn]]
            as_use = autoblind.default.dawn
        [[dusk]]
            as_use = autoblind.default.dusk            
        [[suntracking]]
            as_use = autoblind.default.suntracking
        [[day]]
            as_use = autoblind.default.day
            
__Remarks:__
- Notice that there is an attribute `as_plugin` for the object item 
- The state "night" is using the default configuration but changes are made:
    - The condition set "enter" is extended with an additional condition
    - An additional enter condition set "enter_presence" is added
- In this example, the plugin is triggered every 5 minutes (300 seconds). Instead of `cycle` you can also use `crontab` or `eval_trigger` to trigger the plugin.
    