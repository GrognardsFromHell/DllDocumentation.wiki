The Dispatcher system is at the core of the game's gameplay system.

It is essentially an **Event system**, which is also coupled to a state keeping system applied to each game character / object via [**Conditions**](https://github.com/GrognardsFromHell/DllDocumentation/wiki/Conditions-(List)).

## Events
Events are most often just queries performed by the engine to obtain a value, such as getting a character's To Hit bonus. To illustrate, the game engine might do something like this:<br><br>
`toHitBonus = Dispatch(obj, dispTypeToHitBonusBase, eventObj) `

In this case, the **Event Type** (or **Dispatch Type**) is _dispTypeToHitBonusBase_. 

This function call triggers an Event that tells the engine that game object **obj** is looking to get its Base To Hit Bonus (BAB). It is then up to the various **Conditions** applied to the character to fill in the bonuses, e.g. from its [character class](https://github.com/GrognardsFromHell/DllDocumentation/wiki/Conditions-(List)#barbarian) or a [spell](https://github.com/GrognardsFromHell/DllDocumentation/wiki/Conditions-List-Pt2-(spell-effects)#sp-divine-power).

Let's take a look at the **[Barbarian](https://github.com/GrognardsFromHell/DllDocumentation/wiki/Conditions-(List)#barbarian)** condition for example.

***

### Barbarian
Arguments: 0

**Dispatcher Hooks:**

Event Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Barbarian (Cond Ref) | 0x0 | 0x100ecf30 
ToHitBonusBase | &mdash; | 0x7 | 0x0 | 0x100fdf90 
SaveThrowLevel | DK_SAVE_FORTITUDE | 0x7 | 0x0 | 0x100fe070 
SaveThrowLevel | DK_SAVE_REFLEX | 0x7 | 0x0 | 0x100fe0c0 
SaveThrowLevel | DK_SAVE_WILL | 0x7 | 0x0 | 0x100fe0c0 
GetAC | &mdash; | 0x7 | 0x0 | 0x100feac0 
GetAC | 0x8 | 0x7 | 0x0 | 0x100feb30 
TakingDamage2 | &mdash; | 0x0 | 0x0 | **0x100feba0** 

***

You can see it has various Event entries. Each Event entry is associated with a **callback hook** (a function address within temple.dll that specifies the callback to use), which is in charge of handling that Event.

How is information relayed from the callback to the calculation of value? This is done through the **Event Object**.

### Event Object
An Event Object is created whenever the game dispatches an event. It holds and aggregates various kinds of data, depending on the context. 

In the To Hit Bonus example, the Event Object happens to contain a **[Bonus List](https://github.com/GrognardsFromHell/TemplePlus/blob/master/TemplePlus/common.h#L110)**. This Bonus List, stored within the Event Object, is then modified by the various callback hooks which are attached to a character, such as from the above Barbarian Condition.

    // The event object for getting Attack Bonuses and Armor Class
    struct DispIoAttackBonus : DispIO { 
	    int field_4;
	    AttackPacket attackPacket;
	    BonusList bonlist;
    
	    DispIoAttackBonus();
	    int Dispatch(objHndl obj, objHndl obj2, enum_disp_type dispType, D20DispatcherKey key);
    };

Each Event Type has a particular Event Object associated with it. It may be initiated with various kinds and values of data, depending on context. See [dispatcher.h](https://github.com/GrognardsFromHell/TemplePlus/blob/master/TemplePlus/dispatcher.h) for more details.



## Conditions
As you can see from the [Condition Lists](https://github.com/GrognardsFromHell/DllDocumentation/wiki/Conditions-(List)), Conditions encompass things like spell effects, class/race abilities and modifiers, feats, immunities, etc. 

Each Condition definition (CondStruct) holds an array of callbacks associated with an Event, an event **Key**, and a couple of predefined parameters (**Data1, Data2**). 

The **Key** field is basically a sub-type of the Event Type. A common example is the Query type for a D20Query event.

**Data1/Data2** are generic pieces of data which may be used to customize a generic callback (e.g. Damage Type flags for a Damage Resistance callback), or contain a reference to a string or another Condition definition.

You've probably seen conditions applied to game characters in ToEE's various script files. For example, from the script file _scr\Spell001 - Aid.py_:

    target_item.obj.condition_add_with_args( 'sp-Aid', spell.id, spell.duration, 0 )

This creates an instance of the ['sp-Aid' condition](https://github.com/GrognardsFromHell/DllDocumentation/wiki/Conditions-List-Pt2-(spell-effects)#sp-aid), and applies it to the target along with three **Condition Arguments** - values unique to that instance.

### Condition Arguments 
Each Condition defines the number of Arguments it has - these are internal variables used for state keeping.

In the above example for 'sp-Aid', as with most other [Spell Effect conditions](https://github.com/GrognardsFromHell/DllDocumentation/wiki/Conditions-List-Pt2-(spell-effects)), the Spell ID is stored in the first argument, and the Remaining Duration is usually in the second argument. The third argument is usually a spell specific parameter, e.g. the for the Fire Shield spell it contains the Element type.

These values are accessible to the callback hooks. Thus they can be retrieved and/or manipulated. For example, you often use a D20Query event to retrieve data, and a D20SendSignal event to change data. In the python layer this might appear as

    obj.d20_send_signal(S_SetPowerAttack, 5)

As you can see, the [Power Attack](https://github.com/GrognardsFromHell/DllDocumentation/wiki/Conditions-(List)#power-attack) has a hook for D20SendSignal, which is in charge of setting the power attack level (in the above case it will try to set it to 5).

***
#### Power Attack
Arguments: 3

**Dispatcher Hooks:**

Event Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Power Attack (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100f8410** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100f84c0** 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100f8540** 
D20Signal | DK_SIG_SetPowerAttack | 0x0 | 0x0 | **0x100f8660** 

***


### Condition Nodes

Whenever a Condition is instantiated onto a character (a game object), it creates a **Condition Node**.

A Condition Node holds a reference to the general Condition Definition, and stores the argument values particular to that instance. 

A Condition Node can generally be instantiated multiple times, though most of the Conditions prevent that with a standard callback that checks if the condition had already been applied. The relevant event is ConditionAddPre, which is triggered at the beginning of Condition application and may abort it.


TODO: translate my weird names to standard event system parlance. Until then, this diagram should explain everything.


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

Num | Meaning / Context| Found in function...
 ------------- |:--------------:|:--------------:
0x01 | Condition Init | `0x100E22D0 ConditionAddDispatch`
0x02 | Condition Remove|`0x100E2240 ConditionRemoveDispatch`
0x03 | Condition Guard <br>Runs this dispatcher type before applying a new condition. <br>May prevent application; often used to prevent effect stacking.<br>Also used for overrides / cancellations and such.| `0x100E22D0 ConditionAddDispatch`
0x04 | Condition Remove - Secondary<br> Runs only after executing the type 2 callbacks for the condition| `0x100E2240 ConditionRemoveDispatch`
0x10 | To Hit
0x12 | Before damage calculation
0x14 | Dealing damage
0x15 | Taking Damage
0x1F | Radial Menu Option Builder (e.g. for class abilities, craft stuff, etc)<br>
0x24 | Class ability check (key is class ability index starting from 4Bh); checks this when you attempt to execute the Radial menu option.<br>
0x25 | Class ability Perform (key is class ability index starting from 4Bh)<br>
0x26 | Class ability sthg??
0x30 | Just before running spell OnBeginRound for spells on target (commonly used for spell duration decrementation / expirement)

### D20 Queries

The following table was extracted from the constants found in the Python global namespace. The numbers found in the Python constants are shifted by 207 by the d20_query function. The numbers here are already shifted.

Query Name|ID in DLL
---|---
Q_Helpless|207
Q_SneakAttack|208
Q_OpponentSneakAttack|209
Q_CoupDeGrace|210
Q_Mute|211
Q_CannotCast|212
Q_CannotUseIntSkill|213
Q_CannotUseChaSkill|214
Q_RapidShot|215
Q_Critter_Is_Concentrating|216
Q_Critter_Is_On_Consecrate_Ground|217
Q_Critter_Is_On_Desecrate_Ground|218
Q_Critter_Is_Held|219
Q_Critter_Is_Invisible|220
Q_Critter_Is_Afraid|221
Q_Critter_Is_Blinded|222
Q_Critter_Is_Charmed|223
Q_Critter_Is_Confused|224
Q_Critter_Is_AIControlled|225
Q_Critter_Is_Cursed|226
Q_Critter_Is_Deafened|227
Q_Critter_Is_Diseased|228
Q_Critter_Is_Poisoned|229
Q_Critter_Is_Stunned|230
Q_Critter_Is_Immune_Critical_Hits|231
Q_Critter_Is_Immune_Poison|232
Q_Critter_Has_Spell_Resistance|233
Q_Critter_Has_Condition|234
Q_Critter_Has_Freedom_of_Movement|235
Q_Critter_Has_Endure_Elements|236
Q_Critter_Has_Protection_From_Elements|237
Q_Critter_Has_Resist_Elements|238
Q_Critter_Has_True_Seeing|239
Q_Critter_Has_Spell_Active|240
Q_Critter_Can_Call_Lightning|241
Q_Critter_Can_See_Invisible|242
Q_Critter_Can_See_Darkvision|243
Q_Critter_Can_See_Ethereal|244
Q_Critter_Can_Discern_Lies|245
Q_Critter_Can_Detect_Chaos|246
Q_Critter_Can_Detect_Evil|247
Q_Critter_Can_Detect_Good|248
Q_Critter_Can_Detect_Law|249
Q_Critter_Can_Detect_Magic|250
Q_Critter_Can_Detect_Undead|251
Q_Critter_Can_Find_Traps|252
Q_Critter_Can_Dismiss_Spells|253
Q_Obj_Is_Blessed|254
Q_Unconscious|255
Q_Dying|256
Q_Dead|257
Q_AOOPossible|258
Q_AOOIncurs|259
Q_HoldingCharge|260
Q_Has_Temporary_Hit_Points|261
Q_SpellInterrupted|262
Q_ActionTriggersAOO|263
Q_ActionAllowed|264
Q_Prone|265
Q_RerollSavingThrow|266
Q_RerollAttack|267
Q_RerollCritical|268
Q_Commanded|269
Q_Turned|270
Q_Rebuked|271
Q_CanBeFlanked|272
Q_Critter_Is_Grappling|273
Q_Barbarian_Raged|274
Q_Barbarian_Fatigued|275
Q_NewRound_This_Turn|276
Q_Flatfooted|277
Q_Masterwork|278
Q_FailedDecipherToday|279
Q_Polymorphed|280
Q_IsActionInvalid_CheckAction|281
Q_CanBeAffected_PerformAction|282
Q_CanBeAffected_ActionFrame|283
Q_AOOWillTake|284
Q_Weapon_Is_Mighty_Cleaving|285
Q_Autoend_Turn|286
Q_ExperienceExempt|287
Q_FavoredClass|288
Q_IsFallenPaladin|289
Q_WieldedTwoHanded|290
Q_Critter_Is_Immune_Energy_Drain|291
Q_Critter_Is_Immune_Death_Touch|292
Q_Failed_Copy_Scroll|293
Q_Armor_Get_AC_Bonus|294
Q_Armor_Get_Max_DEX_Bonus|295
Q_Armor_Get_Max_Speed|296
Q_FightingDefensively|297
Q_Elemental_Gem_State|298
Q_Untripable|299
Q_Has_Thieves_Tools|300
Q_Critter_Is_Encumbered_Light|301
Q_Critter_Is_Encumbered_Medium|302
Q_Critter_Is_Encumbered_Heavy|303
Q_Critter_Is_Encumbered_Overburdened|304
Q_Has_Aura_Of_Courage|305
Q_BardicInstrument|306
Q_EnterCombat|307
Q_AI_Fireball_OK|308
Q_Critter_Cannot_Loot|309
Q_Critter_Cannot_Wield_Items|310
Q_Critter_Is_Spell_An_Ability|311
Q_Play_Critical_Hit_Anim|312
Q_Is_BreakFree_Possible|313
Q_Critter_Has_Mirror_Image|314
Q_Wearing_Ring_of_Change|315
Q_Critter_Has_No_Con_Score|316
Q_Item_Has_Enhancement_Bonus|317
Q_Item_Has_Keen_Bonus|318
Q_AI_Has_Spell_Override|319
Q_Weapon_Get_Keen_Bonus|320