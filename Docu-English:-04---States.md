##States##
All subitems of a object item are considered as object states ("state item"). Their ids are arbitrary and used as values for the item given as `as_laststate_item_id`. If you configure names for the items, they are used as values for the item given as `as_laststate_item_name`. (otherwise the item id is used here, too)

###Condition sets###
Every state can have an arbitrary number of "enter" and "leave" condition sets. In general, there are two types of condition sets:
- **Enter condition sets**: Condition sets that are checked if the current state is calculated.
- **Leave condition sets**: Condition sets that are checked in order to determine if a state can be left.

Every condition set is represented by a subitem ("condition set item") of the state item. Whether a subitem is an enter or a leave condition set is determined by the id of the subitem. 
- If the id is "enter" or starts with "enter_", it is an enter condition set. 
- The id of a leave condition set is always "leave" or starts with "leave_".

An condition set can contain an arbitrary number if conditions. Conditions are represented as attributes if the condition set item. Details on conditions are explained in section [Docu English: 05 Conditions](https://github.com/i-am-offline/smarthome.plugin.autoblind/wiki/Docu-English:-05---Conditions).

The following rules apply:
- States and conditions are checked in the order they are defined in the configuration file.
- A single condition set is fulfilled if each condition defined in the condition set is being matched ("AND"). Possible limits that are not defined in this condition are not checked.
- A state can be left if any of the defined leave condition sets is fulfilled ("OR"). Checking stops at the first fulfilled condition set.
- A state can be entered if any of the defined enter condition sets is fulfilled ("OR"). Checking stops at the first fulfilled condition set.
- A state that does not have condition sets can always be entered and left. You can define such a state as last state in the list to have a default state

###Actions###
Every state can have an arbitray number of actions defined. Once the state becomes current, all actions are performed. If an state stays current in further checks, the actions are reperformed under several conditions. 
Details on actions are explained in section [Docu English: 06 Actions](https://github.com/i-am-offline/smarthome.plugin.autoblind/wiki/Docu-English:-06---Actions).

###Items###
Conditions and actions usually relate to items. These items have to be defined in the object item as `as_item_(condition_name/action_name)`

###Example###
    
    [myFirstAutoBlindControlledObject]
        <general object configuration>
        as_item_height = room1.raffstore.height
        as_item_lamella = room1.raffstore.lamella
        [[day]]
            type = foo
            name = Day (static)
            as_use = some.default.item
            [[[enter]]]
                <Conditions>
            [[[leave]]]
                <Conditions>
            as_set_height = value:100
            as_set_lamella = value:0      
        [[night]]
            type = foo
            name = Night                
            as_use = some.default.item
            [[[enter_todark]]]
                <some conditions to enter this state if it is to dark>
            [[enter_tolate]]]
                <some conditions to enter this state if it is to late>
            [[[leave]]]
                <some conditions to leave the state>
            as_set_height = value:100
            as_set_lamella = value:0


Object | Function
------ | --------
Attributes `as_item_height`, `as_item_lamella` | Items wich are changed by actions `as_set_height` and `as_set_lamella`
Attribute `name` | Name of state. Will be written in item `as_laststate_item_name` if state is current and can be displayed in visualization
Attribute `as_use` | Import settings from a different item. If the current item also contains enter/leave condition sets, these settings change/append the imported settings   
Child items  `enter` or `enter_(some name)` | Condition sets of which one has to be fulfilled before the state can become current
Child items `leave` or `leave_(some_name)` | Condition sets of which one has to be fulfilled before the state can be left
Attributes `as_set_height`and `as_set_leave` | New static values for `as_item_height` and `as_item_leave` 


###Data Type "AbValue"###
For a lot of attributes in conditions and actions, the plugin specific data type "AbValue" is being used.
This data type allows three ways to specify values:
- As static value:  
`value: [Wert]`
- As value of an item:  
 `item: [Name des Items, dass den Wert enthält]`
- As result of evaluating a function:  
 `eval: [Funktion, die den Wert liefert]`
Attributes which use this data type are marked accordingly.