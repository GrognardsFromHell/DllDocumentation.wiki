The dispatcher system is in charge of handling Conditions. Things like spell effects, class/race abilities and modifiers, feats, immunities, etc.

Conditions are essentially a list of callbacks which you can tack onto an object's Dispatcher.

A Dispatcher Object contains its parent's objHandle and an array of linked lists (SubDispLstNode struct).<br>
Each SubDispLstNode contains a reference to a Condition callback, a Condition Node (CondNode struct), and a link to the next node.<br>
Objects store a pointer to their Dispatcher object in the field <b>obj_f_dispatcher</b>.

Condition callbacks are looked up according to their Type in the proper context, and must match a Key to activate the callback (unless the key is null).<br>

Example: Dispatcher Type 0x10 are called from the To Hit Roll functions. Therefore, conditions that need to modify the To Hit chance need to define a callback of that type.<br>

The central function is the DispatcherProcessor, which is called with:<br>
DispatcherProcessor( objHndl objHndCaller, Dispatcher * dispatcher, uint32_t dispType, uint32_t dispKey, void * dispIo )



Condition Specs:<br>
struct CondStruct{

### Dispatcher Types:

0x01 - Condition Init
0x03 - Condition Guard (checks this before applying condition, may prevent application; often used to prevent effect stacking)
0x10 - To Hit
0x12 - Before damage calculation
0x14 - Dealing damage
0x15 - Taking Damage
0x1F - Radial Menu Option Builder (e.g. for class abilities, craft stuff, etc)<br>
0x24 - Class ability check (key is class ability index starting from 4Bh); checks this when you attempt to execute the Radial menu option.<br>
0x25 - Class ability Perform (key is class ability index starting from 4Bh)<br>
0x26 - Class ability sthg??