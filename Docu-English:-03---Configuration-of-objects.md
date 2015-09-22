##Configuration of objects##
For each object which should be automated by the AutoBlind plugin an item containing all AutoBlind configuration for this object is required ("object item").
To tell the AutoBlind plugin which items contain AutoBlind configuration information add the attribute `as_plugin = active` to the item. For debugging you may set this the value of this attribute to something different. This will cause the AutoBlind plugin to ignore the configuration.

Inside the object configuration item, two attributes are mandatory:

    [myFirstAutoBlindControlledObject]
        type = bool
        as_plugin = active

Name           | Description
-------------- | -----------
type           | Data type of the item. Use "bool" here.
as_plugin      | Mark this item as "containing AutoBlind configuration"

The following general attributes are optional:

    [myFirstAutoBlindControlledObject]
        <...>
        name = Some very nice example
        as_startup_delay = 10
        as_laststate_item_id = room1.raffstore.auto_laststate_id
        as_laststate_item_name = room1.raffstore.auto_laststate_name
        

Name                   | Description | What happens if attribute is missing?
---------------------- | ----------- | -------------------------------------
name                   | A name for this item | Item Id will be used as name
as_startup_delay       | Delay on smarthome.py startup after which the first calculation of the current state is triggered (seconds). | The value from `startup_delay_default` in the plugin configuration is used as startup delay
as_laststate_item_id   | Id of the item which is used to store the id of the current state. | The current state is recorded internally and not preserved when restarting smarthome.py.
as_laststate_item_name | Id of the item which is used to store the name of the current state (use this item for display purposes) | The name of the current state is not available.

If used, the items used for `as_laststate_item_id` and `as_laststate_item_name` should be defined as following:

    [room1]
        [[raffstore]]
            name = Raffstore Room 1
            [[[auto_laststate_id]]]
                type = str
                visu_acl = r
                cache = on
            [[[auto_laststate_name]]]
                type = str
                visu_acl = r
                cache = on

###Triggering the calculation of the current state###
The calculation of the current state is performed every time the value for this item is set. You can therefore use smarthome.py standard functionality as cycle, crontab and eval_trigger to trigger the calculation of the current state. To keep the configuration simple, the plugin modifies some settings of the item so that it is not required to set them manually for each object config item.
    
    [myFirstAutoBlindControlledObject]
        <...>
        cycle = 300
        crontab = 0 5 * * | 0 6 * * 
        eval_trigger = room1.light.main | room1.light.wall
        
               
Name                  | Description
--------------------- | -----------
cycle                 | Trigger calculation on a regular base (in the example every 300 seconds) 
crontab               | Trigger calculation on certain times (in the example at 05:00 and 06:00 o'clock)
eval_trigger          | Trigger calculation if an item changes
        
See [smarthome.py documentation on these attributes](http://mknx.github.io/smarthome/config.html#crontab) for details.
Some additional hints regarding these settings: 
* It is not required so set values with cycle, crontab. The AutoBlind plugin adds them automatically if requred.
* It is not required to add an attribute "eval = <something>" when using eval_trigger. The AutoBlind plugin adds this automatically if required
* crontab = init is currently not working for the AutoBlind plugin. Use the `as_startup_delay` setting to run the first calculation of the current state after starting smarthome.py.
 
You may also use other ways to set the value for this item (such as for example assigning a KNX address to listen to) which also triggers the calculation of the current state.

__Important:__
__It is not recommended to use this any trigger method for security related states as for example moving blinds up at to much wind. Security related functions have to be as simple as possible. It is therefore highly recommended to use the lock functionality that all up-to-date blind actuators provide fur such functions.__
              
###Locking automatic control###
Automatic control can be locked via an item.

    [myFirstAutoBlindControlledObject]
        <...>
        as_lock_item = room1.raffstore.auto_lock

Name                  | Description | What happens if attribute is missing?
--------------------- | ----------- | -------------------------------------
as_lock_item          | Id of the item which is used to lock the automatic control. | The automatic control for this object is always unlocked

The item for `as_lock_item` should be defined as following (here with KNX group adresses):
                
    [room1]
        [[raffstore]]
            [[[auto_lock]]]
                type = bool
                knx_dpt = 1
                knx_send = 1/1/7
                knx_status = 1/1/8
                knx_listen = 1/1/7 | 1/0/7
                visu_acl = rw
                cache = on
             
If the item is set to "True", no automatic control will take place. When the item is set to "False" an update of the current state is triggered immediately. Afterwards the update of the current state will be triggered as defined in the object item.                 

###Suspending automatic control on manual actions###
Automatic control can be suspended for a certain time after manual actions have been detected. There are a couple of attributes to control this feature

    [myFirstAutoBlindControlledObject]
        <...>
        as_suspend_item = room1.raffstore.auto_suspend
        as_suspend_time = 10
        as_suspend_watch = watch.item.one | watch.item.two
                
Name                  | Description | What happens if attribute is missing?
--------------------- | ----------- | -------------------------------------
as_suspend_item       | Id of the item indication a suspension of the automatic control. | You have no possibility to see if the automatic control is suspended.
as_suspend_time       | Time (seconds) for which the automatic control should be suspended after detecting a manual action | Suspension time is taken from plugin configuration value suspend_time_default. If this variable is also missing, suspension time is 3600 seconds (1 hour)
as_suspend_watch      | List of items that are watched. Any change on these items is considered as manual change and triggers the suspension | Suspension functionality is inactive

The item for `as_suspend_item` should be defined as following (here with KNX group adresses):
                
    [room1]
        [[raffstore]]
            [[[auto_suspend]]]
                type = bool
                knx_dpt = 1
                knx_send = 1/1/9
                visu_acl = r          

To cancel the suspension, use the locking feature. Any change on the lock-item causes the suspension to be cancelled and the automatic control to behave like set by the lock-item.

###Repeating actions at unchanged state###
By default actions will be repeated every time when the state is being calculated. It does not matter if the state has been changed during the calculation or not.
This behavior can be changed via the attribute `as_repeat_actions = false`. If this attribute is set actions will only be performed if the state actually changed.
