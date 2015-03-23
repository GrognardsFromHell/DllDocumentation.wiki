### Globals
Sequence Array: 0x118A09A0 ActionSequences ActSeq_Array[32]

Current sequence pointer (global): 0x1186A8F0 ActionSequences *pActSeq_Cur

Callbacks 0x102CC5C8 void * pActionCallbacks[ 68,12]<br>
lkj

### Action Callbacks
pActionFuncs+0h   add to sequnce func (arg is D20A)

pActionFuncs+8h   check action func

pActionFuncs+Ch   check target func         if return is nonzero -> problem

pActionFuncs+10h  ?? func (was null for the spell I checked)  is Perform func for at least one case (perform standard attack)  (maybe it's actually a to hit perform?)

pActionFuncs+14h  perform action func

pActionFuncs+1Ch  ?? gets executed when the action idx exceeds the D20ANumItems

pActionFuncs+2Ch  action flags (doesn't seem like CAF flags)

pActionFuncs+2Eh  byte action flag 