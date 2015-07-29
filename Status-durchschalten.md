Das AutoBlind-Plugin kann verschiedene Status durchschalten. Jedesmal, wenn das Item astest.plugin getriggert wird, wird der nächste Status angesteuert. Nach dem letzten Status kehrt folgt wieder der erste Status:

    [astest]
        [[state]]
            type = num
            value = 0
            # evtl. cachen
        
        [[plugin]]
            type = bool
            as_plugin = active
            as_item_state = astest.state
            [[[state_0]]]
                as_set_state = value:1
                # Weitere Aktionen in Zustand 0
                [[[[enter]]]]
                    as_value_state = 0
            [[[state_1]]]
                as_set_state = value:2
                # Weitere Aktionen in Zustand 1
                [[[[enter]]]]
                    as_value_state = 1            
            [[[state_2]]]
                as_set_state = value:3
                # Weitere Aktionen in Zustand 2
                [[[[enter]]]]
                    as_value_state = 2            
            [[[state_3]]]
                as_set_state = value:0
                # Weitere Aktionen in Zustand 3
                [[[[enter]]]]
                    as_value_state = 3

Der Trick hierbei ist, das das Item astest.state sowohl in einer Bedingung als auch in einer Aktion verwendet wird. 