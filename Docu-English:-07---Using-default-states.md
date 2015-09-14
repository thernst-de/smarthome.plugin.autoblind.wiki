##Using default states##
It is possible to define some default states inside the configuration and use them later for distinct object states. It is also possible to overwrite settings from the used default state.
Default states are defined as items ("default state items") at any position inside the item structure. It is advisable to combine the default states below a common item. Inside the default state items the same possibilities as in distinct state items are available. The parent item of the default state item must not have the attribute `as_plugin = active`. However, In the item above the default state item other items can be referenced via `as_item_<condition name|action name>` can be referenced. These are available in the default states as well as in all states that are derived from default states.
Inside a distict state item the default state item can be included via the attribute
    as_use = <if of default state item>

Default state items can be nestet, which means that default state items can be derived from other default state items via `as_use`. In order to prohibit complexity and circular references, the maximum depth is limited to 5 uses if `as_use`.

####Example####
                
    [autoblind]
        [[default]]
            <...>
            [[[night]]]
                <...>
                [[[[enter]]]]
                    <...>
                as_set_height = value:100
                as_set_lamella = 0
            [[[dawn]]]
                <...>
                [[[[enter]]]]
                    <...>
                as_set_height = value:100
                as_set_lamella = 25
                
            [[[dusk]]]
                <...>
                [[[[enter]]]]
                    <...>
                as_set_height = value:100
                as_set_lamella = 75
                    
            [[[day]]]
                <...>
                [[[[enter]]]]
                    <...>
                as_set_height = value:0
                as_set_lamella = 100
                                 
    [myFirstAutoBlindControlledObject]
            <...>
            as_item_height = room1.raffstore.height
            as_item_lamella = room1.raffstore.lamella
            [[night]]
                as_use = autoblind.default.night
                [[[enter_additional]]]
                    <... additional enter condition set ...>
            [[dawn]]
                as_use = autoblind.default.dawn
            [[dusk]]
                as_use = autoblind.default.dusk
                [[[enter]]]
                    <... changes on default enter condition ...>
            [[suntracking]]
                <...>
                as_set_height = value:100
                as_set_lamella = eval:autoblind_eval.SunTracking()
            [[day]]
                as_use = autoblind.default.day
            
As you can see here, the items and the values for actions can be defined at different places. Here the items are defined in the object item while the values are defined at the default items. The same can be done for conditions.