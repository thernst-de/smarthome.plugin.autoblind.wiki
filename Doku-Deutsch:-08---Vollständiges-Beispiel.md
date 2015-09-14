##Vollständiges Beispiel##

Zunächst definieren wir ein paar Vorgabezustände:

    [autoblind]
        [[default]]            
            as_item_temperature = weatherstation.temperature
            [[[night]]]
                name = Nacht
                as_set_height = value:100
                as_set_lamella = 0
                [[[[enter]]]]
                    as_max_brightness = 500
                    as_min_time = 09:00
                    as_max_time = 19:00
                    as_negate_time = True
            [[[dawn]]]
                name = Morgendämmerung
                as_set_height = value:100
                as_set_lamella = 25          
                [[[[enter]]]]
                    as_min_brightness = 500
                    as_max_brightness = 1000      
            [[[dusk]]]
                name = Abenddämmerung
                as_set_height = value:100
                as_set_lamella = 75
                [[[[enter]]]]
                    as_min_brightness = 500
                    as_max_brightness = 1000
            [[[suntrack]]]
                name =  Tag (Sonnernstand nachführen)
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
                name = Tag (statisch)
                as_set_height = value:0
                as_set_lamella = 100
                             
__Anmerkungen:__
- Keines dieser Items hat das Attribut `as_plugin`.
- Das Item zur Ermittlung der Temperatur ist eine Ebene über den Vorgabezuständen definiert. Bedingungen zu diesem Item können in den Vorgabezuständen, aber auch in den konkreten Zuständen, die die Vorgabezustände importieren, verwendet werden.
- Das Item zur Ermittlung der Helligkeit ist nicht eine Ebene über den Vorgabezuständen definiert. Es muss sichergestellt werden, dass jedes konkrete Objekt, das einen entsprechenden Vorgabezustand definiert, ein Attribut `as_item_brightness` zur Angabe des Items, über das die Helligkeit ermittelt wird, hat. Es ist dabei möglich, das verschiedene konkrete Zustände den gleichen Vorgabezustand importieren, aber unterschiedliche Items zur Ermittlung der Helligkeit definiert haben.
- Einstiegsbedingung "autoblind.default.night.enter": Die Zeitbedingung wird negiert. In diesem Fall kann der Zustand zwischen 19:00 und 09:00 Uhr aktiver Zustand werden, wenn die Helligkeit unter 500 liegt.
- Der Zustand "autoblind.default.suntrack" hat zwei Ausstiegsbedingungen. "leave_todark" ist erfüllt, wenn die Helligkeit für mindestens 1200 Sekunden zu niedrig ist.  "leave_azimut" ist erfüllt, wenn die Sonnenposition außerhalb des angegebenen Bereichs ist, unabhängig von der Helligkeit.
                                 
Nun brauchen wir die Items für den Raffstore, der gesteuert werden soll:

    [raum1]
        [[raffstore]]
            name = Raffstore Raum 1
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
			
Wir können nun unser spezifisches Autoblind Objekt-Item mit allen erforderlichen untergeordneten Items zur Steuerung dieses Raffstores anlegen
            
    [myFirstAutoBlindControlledObject]
        type = bool
        name = Ein nettes Beispiel
        as_plugin = active
        cycle = 300
        as_lock_item = raum1.raffstore.auto_lock
        as_suspend_item = raum1.raffstore.auto_suspend
        as_suspend_time = 7200
        as_suspend_watch = raum1.raffstore.updown | raum1.raffstore.stepstop
        as_laststate_item_id = raum1.raffstore.auto_laststate_id
        as_laststate_item_name = raum1.raffstore.auto_laststate_name        
        as_item_height = raum1.raffstore.height
        as_item_lamella = raum1.raffstore.lamella
        as_item_presence = raum1.presence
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
- Das Attribut `as_plugin` ist für das Objekt-Item angegeben
- Der Zustand "night" verwendet den Vorgabezustand, es werden jedoch einige Änderungen vorgenommen:
    - Die Einstiegsbedingungsgruppe "enter" wird um eine weitere Bedingung erweitert
    - Eine weitere Einstiegsbedingungsgruppe "enter_presence" wird hinzugefügt
- In diesem Beispiel wird die Neuermittlung des aktuellen Zustands alle 5 Minuten (300 Sekunden) ausgelöst. Anstatt `cycle` kann auch `crontab` oder `eval_trigger` verwendet werden, um die Neuermittlung des aktuellen Zustands auszulösen.