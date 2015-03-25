Action Sequences contain a list of D20 Actions and associated information, such as spell information (SpellPacket), previous sequence, Performer ObjHandle, and so on.



### Globals
Sequence Array: 0x118A09A0 ActionSequences ActSeq_Array[32]

Current sequence pointer: 0x1186A8F0 ActionSequences *pActSeq_Cur

Callbacks 0x102CC5C8 void * actionFuncs[ 68,12]<br>


### Action Callbacks
actionFuncs+0h   add to sequnce func (arg is D20A)

actionFuncs+8h   check action func

actionFuncs+Ch   check target func         if return is nonzero -> problem

actionFuncs+10h  ?? func (was null for the spell I checked)  is Perform func for at least one case (perform standard attack)  (maybe it's actually a to hit perform?)

actionFuncs+14h  perform action func

actionFuncs+1Ch  ?? gets executed when the action idx exceeds the D20ANumItems

actionFuncs+2Ch  action flags (doesn't seem like CAF flags)

actionFuncs+2Eh  byte action flag 