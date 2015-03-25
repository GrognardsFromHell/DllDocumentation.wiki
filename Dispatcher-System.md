The dispatcher system is in charge of handling Conditions. Things like spell effects, class/race abilities and modifiers, feats, immunities, etc.

Conditions are essentially a list of callbacks which you can tack onto an object's Dispatcher. They can be used to perform queries, store data (e.g. animal companion proto), send signals (e.g. d20_send_signal function), remove other conditions, etc.

![](https://github.com/CircleOf8/DllDocumentation/blob/master/images/Dispatcher%20Specs.png?raw=true)

Condition callbacks are looked up according to their Type in the proper context, and must match a Key to activate the callback (unless the key is null).<br>

Example: Dispatcher Type 0x10 are called from the To Hit Roll functions. Therefore, conditions that need to modify the To Hit chance need to define a callback of that type.<br>

The central function is the DispatcherProcessor, which is called with:<br>
```c
DispatcherProcessor( objHndl objHndCaller, Dispatcher * dispatcher, uint32_t dispType, uint32_t dispKey, void * dispIo )
```

The IO structure is generally 
```c
struct DispIO {
  uint32_t IOType // usually gets checked in the Callbacks
  uint32_t return_val
  uint32_t data[]
}
```
### Dispatcher Types:

Num | Meaning / Context
 ------------- |:--------------:
0x01 | Condition Init
0x03 | Condition Guard (checks this before applying condition, may prevent application; often used to prevent effect stacking)
0x10 | To Hit
0x12 | Before damage calculation
0x14 | Dealing damage
0x15 | Taking Damage
0x1F | Radial Menu Option Builder (e.g. for class abilities, craft stuff, etc)<br>
0x24 | Class ability check (key is class ability index starting from 4Bh); checks this when you attempt to execute the Radial menu option.<br>
0x25 | Class ability Perform (key is class ability index starting from 4Bh)<br>
0x26 | Class ability sthg??