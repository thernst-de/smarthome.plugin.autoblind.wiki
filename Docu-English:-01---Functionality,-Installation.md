##Description of functionality##

Via additional items objects can be defined that have an arbitrary number of user-defined states in items/*.conf files of smarthome.py. Each state can have a set of enter and leave conditions as well as several actions that are perfomed once the state becomes current. In regular intervals the states for each object are checked:
- If the conditions to leave the current state are not fulfilled, the object remains in the current state
- If the current condition can be left, all states are checked in the order they are defined in the configuration file.
- The first state that has all conditions to enter the state fulfilled gets current. Actions configured for this state are executed
- If no state matches, nothing happens, the objects remain in their current state.

He following conditions can be part of the condition sets:
- time of day (min, max)
- weekday (min, max)
- sun azimut (min, max)
- sun altitude (min, max)
- age of current state (min, max)
- delay of current state (min, max)
- random number (min, max)
Additionaly any number of items can be checked for value or min/max as condition.

Previously this plugins main intention was to control blinds. But as requirements grew, it developed to a plugin that can control nearly everything. Actually its a [finite state machine](https://en.wikipedia.org/wiki/Finite-state_machine).

##Installation##
To use the AutoBlind plugin, you can import it as a submodule in your own smarthome.py repository:

    cd [your smarthome.py base directory]/plugins
    git submodule add https://github.com/i-am-offline/smarthome.plugin.autoblind.git autoblind
    cd autoblind
    git checkout master

You can now do all required git actions (like fetch, pull, checkout, ...) on the submodule when inside the plugins/autoblind directory.

see [Git-Tools-Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) for more information on git submodules.

When having added the AutoBlind plugin as submodule, you need to update the submodule after cloning your own repository:
`git submodule init` initializes all submodules, 
`git submodule update` updates all submodules to the recorded version