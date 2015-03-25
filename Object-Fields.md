The game objects in ToEE are based on a generic object model that uses a field list. Each field has a numeric index. Those indices are documented here. The first 40-50 fields or so are mixed up and we are still trying to figure out why.

Confirmed fields:

 Field Name | Index           | Remarks
 ------------- |:-------------:| -----:
obj_f_flags | 22 | From debug msgs; as opposed to 19 in the DLL names list <br>
obj_f_speed_run | 36 | We manipulate this via script all the time for testing purposes (speedup() from batch.py)<br>
obj_f_dispatcher | 45 | Used all over the place<br>
obj_f_npc_pad_i_3 | 379 | This actually stores joinable NPCs' loot behavior type
