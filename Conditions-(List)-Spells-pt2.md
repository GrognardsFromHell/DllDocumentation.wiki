
## sp-Keen Edge

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x90 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100dbbd0** 
BeginRound | &mdash; | 0x90 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x90 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x90 | 0x0 | 0x100cbab0 


## sp-Lesser Restoration

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ce590** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Longstrider

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x92 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x92 | 0x0 | 0x100dc100 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
GetMoveSpeedBase | &mdash; | 0xa | 0x129 | 0x100c8b00 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x92 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x92 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x23 | 0x0 | 0x100c3dd0 


## sp-Mage Armor

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x93 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0x93 | 0x0 | 0x100dc100 
GetAC | &mdash; | 0x1c | 0x95 | 0x100c4440 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x93 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x93 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x31 | 0x0 | 0x100c3dd0 


## sp-Magic Circle Inward

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x94 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ce6d0** 
BeginRound | &mdash; | 0x94 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | **0x100c8b30** 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | **0x100c8cc0** 
GetACBonus2 | &mdash; | 0xb | 0xcd | 0x100c4440 
SaveThrowSpellResistanceBonus | &mdash; | 0x2 | 0xcd | 0x100c5490 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x94 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x94 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x5b | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x41 | 0x0 | 0x100c3dd0 


## sp-Magic Circle Outward

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x95 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x95 | 0x0 | 0x100dc100 
GetAC | &mdash; | 0xb | 0xce | 0x100c4440 
SaveThrowLevel | &mdash; | 0x2 | 0xce | 0x100c5490 
SpellImmunityCheck | &mdash; | 0x0 | 0x0 | 0x100ed650 
TakingDamage2 | &mdash; | 0x95 | 0x0 | **0x100c8d60** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x95 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x95 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x41 | 0x0 | 0x100c3dd0 


## sp-Magic Fang

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x96 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x96 | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x1 | 0xd1 | 0x100c4850 
DealingDamage | &mdash; | 0x1 | 0xd1 | 0x100c4970 
DealingDamage | &mdash; | 0x1 | 0xd1 | 0x100c5b50 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x96 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x96 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x32 | 0x0 | 0x100c3dd0 


## sp-Magic Missile

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ce800** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Magic Stone

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x98 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x98 | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x1 | 0xed | 0x100c4850 
DealingDamage | &mdash; | 0x1 | 0xed | 0x100c4970 
DealingDamage | &mdash; | 0x1 | 0xed | 0x100c5b50 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x98 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x98 | 0x0 | 0x100cbab0 


## sp-Magic Vestment

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x99 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100dbc60** 
BeginRound | &mdash; | 0x99 | 0x0 | 0x100dc100 
GetAC | &mdash; | 0xc | 0xd5 | 0x100c4440 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x99 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x99 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x33 | 0x0 | 0x100c3dd0 


## sp-Magic Weapon

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x9a | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Obj_Is_Blessed | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100dbd00** 
BeginRound | &mdash; | 0x9a | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x9a | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x9a | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x34 | 0x0 | 0x100c3dd0 


## sp-Meld Into Stone

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x9b | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Meld Into Stone (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Helpless | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ce8d0** 
BeginRound | &mdash; | 0x9b | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
TakingDamage | &mdash; | 0x0 | 0x0 | **0x100c8f40** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Concentration_Broken | 0x9b | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0x9b | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x9b | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x9b | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x53 | 0x0 | 0x100c3dd0 


## sp-Melfs Acid Arrow

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x9c | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ce940** 
BeginRound | &mdash; | 0x9c | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x9c | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x9c | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x80 | 0x0 | 0x100c3dd0 


## sp-Mind Fog

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x9f | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ceb20** 
BeginRound | &mdash; | 0x9f | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d5560 
D20Signal | DK_SIG_Spell_End | 0x9f | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Mind Fog Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Mind Fog Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Mind Fog Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
ObjectEvent | &mdash; | 0xa0 | 0x0 | 0x100d5560 
AbilityCheckModifier | &mdash; | 0xa | 0x109 | **0x100c9060** 
SaveThrowLevel | &mdash; | 0xa | 0x109 | **0x100c9020** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0xa0 | sp-Mind Fog (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xa0 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x68 | 0x0 | 0x100c3dd0 


## sp-Minor Globe of Invulnerability

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x9d | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cea00** 
BeginRound | &mdash; | 0x9d | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d53b0 
D20Signal | DK_SIG_Spell_End | 0x9d | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Dismiss_Spells | 0x1 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Query | DK_QUE_AI_Fireball_OK | 0x0 | 0x0 | 0x100c7180 
EffectTooltip | &mdash; | 0x52 | 0x0 | 0x100c3dd0 


## sp-Minor Globe of Invulnerability Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Minor Globe of Invulnerability Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
TYPE_63 | &mdash; | sp-Minor Globe of Invulnerability Hit (Cond Ref) | 0x0 | **0x100c8f90** 
SpellImmunityCheck | &mdash; | 0x0 | 0x0 | 0x100ed650 
D20Query | DK_QUE_Critter_Has_Condition | sp-Minor Globe of Invulnerability Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
ObjectEvent | &mdash; | 0x9e | 0x0 | 0x100d53b0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x9e | sp-Minor Globe of Invulnerability (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x9e | 0x0 | 0x100cbab0 


## sp-Mirror Image

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Mirror Image (Cond Ref) | 0x0 | 0x100dc0a0 
DispelCheck | &mdash; | 0xa1 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Mirror_Image | 0x0 | 0x0 | **0x100c9160** 
D20Query | DK_QUE_Critter_Has_Condition | sp-Mirror Image (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cec40** 
BeginRound | &mdash; | 0xa1 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_Mirror_Image_Struck | 0xa1 | 0x0 | **0x100dd3f0** 
D20Signal | DK_SIG_Killed | 0xa1 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xa1 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x6d | 0x0 | **0x100c90a0** 
EffectTooltip | &mdash; | 0x35 | 0x0 | 0x100c3dd0 


## sp-Mordenkainens Faithful Hound

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Can_See_Invisible | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ced20** 
BeginRound | &mdash; | 0xa2 | 0x0 | 0x100dc100 
GetMoveSpeedBase | &mdash; | 0x0 | 0x65 | 0x100c7e70 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xa2 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xa2 | 0x0 | 0x100cbab0 


## sp-Negative Energy Protection

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xa3 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Negative Energy Protection (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0xa3 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xa3 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xa3 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x36 | 0x0 | 0x100c3dd0 


## sp-Neutralize Poison

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xa4 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100dbdf0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0xa4 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xa4 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xa4 | 0x0 | 0x100cbab0 


## sp-Obscuring Mist

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xa5 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cedd0** 
BeginRound | &mdash; | 0xa5 | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d5780 
D20Signal | DK_SIG_Spell_End | 0xa5 | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Obscuring Mist Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Obscuring Mist (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Obscuring Mist (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ca8a0 
GetDefenderConcealmentMissChance | &mdash; | 0x0 | 0x0 | **0x100c91a0** 
ObjectEvent | &mdash; | 0xa6 | 0x0 | 0x100d5780 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0xa6 | sp-Obscuring Mist (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xa6 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x58 | 0x0 | 0x100c3dd0 


## sp-Orders Wrath

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100dc0a0 
DispelCheck | &mdash; | 0xa7 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cce50 
BeginRound | &mdash; | 0xa7 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xa7 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xa7 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x48 | 0x0 | 0x100ed150 


## sp-Otilukes Resilient Sphere

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xa8 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Otilukes Resilient Sphere (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Helpless | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0xa8 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
TakingDamage | &mdash; | 0x0 | 0x0 | **0x100c9220** 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xa8 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xa8 | 0x0 | 0x100cbab0 
D20Query | DK_QUE_AI_Fireball_OK | 0x0 | 0x0 | 0x100c7180 
EffectTooltip | &mdash; | 0x51 | 0x0 | 0x100c3dd0 


## sp-Owls Wisdom

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xa9 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0xa9 | 0x0 | 0x100dc100 
AbilityScoreLevel | &mdash; | 0x4 | 0x126 | 0x100c5c30 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xa9 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xa9 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0xe | 0x0 | 0x100c3dd0 


## sp-Potion of Enlarge

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Enlarge (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | sp-Reduce (Cond Ref) | 0x0 | 0x100dba20 
D20Query | DK_QUE_Critter_Has_Condition | sp-Enlarge (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0xf7 | 0x0 | 0x100dc100 
AbilityScoreLevel | &mdash; | 0x0 | 0xf4 | 0x100c7950 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xf7 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xf7 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x21 | 0x0 | 0x100c3dd0 


## sp-Potion of Haste

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Slow (Cond Ref) | 0x0 | 0x100dba20 
DispelCheck | &mdash; | 0xf8 | 0x0 | 0x100db690 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cde90 
BeginRound | &mdash; | 0xf8 | 0x0 | 0x100dc100 
GetBonusAttacks | &mdash; | 0x0 | 0x0 | 0x100c87c0 
GetAC | &mdash; | 0x8 | 0xae | 0x100c4440 
ToHitBonus2 | &mdash; | 0x1 | 0xae | 0x100c58a0 
GetMoveSpeedBase | &mdash; | 0x0 | 0xae | 0x100c86f0 
GetMoveSpeed | &mdash; | 0x0 | 0xae | 0x100c8720 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xf8 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xf8 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x2b | 0x0 | 0x100c3dd0 


## sp-Potion of charisma

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d2a90 
AbilityScoreLevel | DK_STAT_CHARISMA | 0x0 | 0x0 | **0x100d2ac0** 
BeginRound | &mdash; | 0x1 | 0x0 | 0x100ed290 
ConditionRemove | &mdash; | 0x0 | 0x0 | 0x100d2c80 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Potion of glibness

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d2a90 
SkillLevel | DK_SKILL_Bluff | 0x0 | 0x0 | **0x100d2b00** 
BeginRound | &mdash; | 0x1 | 0x0 | 0x100ed290 
ConditionRemove | &mdash; | 0x0 | 0x0 | 0x100d2c80 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Potion of heroism

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d2a90 
SkillLevel | &mdash; | 0x2 | 0x0 | 0x100d2b40 
SaveThrowLevel | &mdash; | 0x2 | 0x0 | 0x100d2ba0 
ToHitBonus2 | &mdash; | 0x2 | 0x0 | 0x100d2b70 
BeginRound | &mdash; | 0x1 | 0x0 | 0x100ed290 
ConditionRemove | &mdash; | 0x0 | 0x0 | 0x100d2c80 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Potion of hiding

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d2a90 
SkillLevel | DK_SKILL_Hide | 0x0 | 0x0 | 0x100d2b20 
BeginRound | &mdash; | 0x1 | 0x0 | 0x100ed290 
ConditionRemove | &mdash; | 0x0 | 0x0 | 0x100d2c80 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Potion of protection from energy

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d2a90 
TakingDamage2 | &mdash; | 0x0 | 0x0 | **0x100d2bd0** 
BeginRound | &mdash; | 0x1 | 0x0 | 0x100ed290 
ConditionRemove | &mdash; | 0x0 | 0x0 | 0x100d2c80 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Potion of sneaking

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d2a90 
SkillLevel | DK_SKILL_Move_Silently | 0x0 | 0x0 | 0x100d2b20 
BeginRound | &mdash; | 0x1 | 0x0 | 0x100ed290 
ConditionRemove | &mdash; | 0x0 | 0x0 | 0x100d2c80 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Potion of super-heroism

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d2a90 
SkillLevel | &mdash; | 0x4 | 0x0 | 0x100d2b40 
SaveThrowLevel | &mdash; | 0x4 | 0x0 | 0x100d2ba0 
ToHitBonus2 | &mdash; | 0x4 | 0x0 | 0x100d2b70 
BeginRound | &mdash; | 0x1 | 0x0 | 0x100ed290 
ConditionRemove | &mdash; | 0x0 | 0x0 | 0x100d2c80 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Prayer

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xaa | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0xaa | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x1 | 0x0 | **0x100c9280** 
DealingDamage | &mdash; | 0x1 | 0x0 | **0x100c92d0** 
SaveThrowLevel | &mdash; | 0x1 | 0x0 | **0x100c9320** 
SkillLevel | &mdash; | 0x1 | 0x0 | **0x100c9370** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xaa | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xaa | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x37 | 0x0 | 0x100c3dd0 


## sp-Produce Flame

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xab | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_HoldingCharge | 0x0 | 0x0 | 0x100c93d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd0a0 
BeginRound | &mdash; | 0xab | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_TouchAttack | 0xab | 0x0 | **0x100c9410** 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0xab | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xab | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_TouchAttackAdded | 0xab | 0x0 | 0x100dbe40 
Tooltip | &mdash; | 0x46 | 0xab | 0x100c3390 
RadialMenuEntry | &mdash; | 0xab | 0x0 | 0x100c3450 
EffectTooltip | &mdash; | 0x2 | 0x0 | 0x100c3dd0 


## sp-Protection From Alignment

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xad | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0xad | 0x0 | 0x100dc100 
GetAC | &mdash; | 0xb | 0xcf | 0x100c4440 
SaveThrowLevel | &mdash; | 0x2 | 0xcf | 0x100c5490 
TakingDamage2 | &mdash; | 0xad | 0x0 | **0x100c9580** 
SpellImmunityCheck | &mdash; | 0x0 | 0x0 | 0x100ed650 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xad | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xad | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x38 | 0x0 | 0x100c3dd0 


## sp-Protection From Arrows

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xac | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0xac | 0x0 | 0x100dc100 
TakingDamage | &mdash; | 0xa | 0x4 | **0x100dd4d0** 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xac | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xac | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x4b | 0xac | 0x100c3630 
EffectTooltip | &mdash; | 0x39 | 0x0 | 0x100c3dd0 


## sp-Protection From Elements

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Protection From Elements (Cond Ref) | 0x0 | 0x100c77d0 
DispelCheck | &mdash; | 0xae | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Protection_From_Elements | 0x0 | 0x0 | 0x100c7820 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ceef0** 
BeginRound | &mdash; | 0xae | 0x0 | 0x100dc100 
TakingDamage | &mdash; | 0x0 | 0x0 | **0x100dd6b0** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xae | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xae | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x5e | 0xae | 0x100c3630 
EffectTooltip | &mdash; | 0x3a | 0x0 | 0x100c3dd0 
D20Query | DK_QUE_AI_Fireball_OK | 0x0 | 0x0 | 0x100c7860 


## sp-Protection From Magic

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100d2e30** 
SpellResistanceMod | &mdash; | 0x13b8 | 0x0 | **0x100d2e50** 
D20Query | DK_QUE_Critter_Has_Spell_Resistance | 0x0 | 0x0 | 0x100ca9f0 
Tooltip | &mdash; | 0x13b8 | 0x0 | 0x100d2e90 
DispelCheck | &mdash; | 0xfd | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
BeginRound | &mdash; | 0xfd | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xfd | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xfd | 0x0 | 0x100cbab0 


## sp-Protection From Monster

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xfc | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0xfc | 0x0 | 0x100dc100 
GetAC | &mdash; | 0xb | 0x108 | 0x100c4440 
SaveThrowLevel | &mdash; | 0x2 | 0x108 | 0x100c5490 
TakingDamage2 | &mdash; | 0xad | 0x0 | **0x100d2ca0** 
SpellImmunityCheck | &mdash; | 0x0 | 0x0 | 0x100ed650 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xfc | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xfc | 0x0 | 0x100cbab0 


## sp-Rage

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xaf | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Rage (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cf070** 
AbilityScoreLevel | DK_STAT_STRENGTH | 0x2 | 0x110 | 0x100c9760 
AbilityScoreLevel | DK_STAT_CONSTITUTION | 0x2 | 0x110 | 0x100c9760 
SaveThrowLevel | DK_SAVE_WILL | 0x1 | 0x110 | **0x100c9790** 
GetAC | &mdash; | 0x2 | 0x110 | **0x100c97c0** 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Concentration_Broken | 0xaf | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0xaf | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0xaf | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xaf | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x7f | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x0 | 0x0 | 0x100c3dd0 


## sp-Raise Dead

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cf110** 


## sp-Ray of Enfeeblement

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xb1 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cf260** 
BeginRound | &mdash; | 0xb1 | 0x0 | 0x100dc100 
AbilityScoreLevel | &mdash; | 0x0 | 0xc6 | 0x100c5c30 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xb1 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xb1 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x83 | 0x0 | 0x100c3dd0 


## sp-Reduce

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Reduce (Cond Ref) | 0x0 | 0x100dc0a0 
ConditionAddPre | &mdash; | sp-Enlarge (Cond Ref) | 0x0 | 0x100dba20 
DispelCheck | &mdash; | 0xb3 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Reduce (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cf2c0 
BeginRound | &mdash; | 0xb3 | 0x0 | 0x100dc100 
AbilityScoreLevel | &mdash; | 0x1 | 0xf5 | 0x100c9950 
AbilityScoreLevel | &mdash; | 0x0 | 0xf5 | 0x100c9950 
GetAttackDice | &mdash; | 0x0 | 0xf5 | 0x100c9810 
GetSizeCategory | &mdash; | 0x0 | 0xf5 | 0x100c97f0 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xb3 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xb3 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x84 | 0x0 | 0x100c3dd0 


## sp-Reduce Animal

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Reduce Animal (Cond Ref) | 0x0 | 0x100dc0a0 
DispelCheck | &mdash; | 0xb2 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Reduce Animal (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cf2c0 
BeginRound | &mdash; | 0xb2 | 0x0 | 0x100dc100 
AbilityScoreLevel | &mdash; | 0x1 | 0x127 | 0x100c9950 
AbilityScoreLevel | &mdash; | 0x0 | 0x127 | 0x100c9950 
GetAttackDice | &mdash; | 0x0 | 0x127 | 0x100c9810 
GetSizeCategory | &mdash; | 0x0 | 0x127 | 0x100c97f0 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xb2 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xb2 | 0x0 | 0x100cbab0 


## sp-Remove Blindness

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xb4 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100dbdf0 
BeginRound | &mdash; | 0xb4 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xb4 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xb4 | 0x0 | 0x100cbab0 


## sp-Remove Curse

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Bestow Curse Ability (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | sp-Bestow Curse Rolls (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | sp-Bestow Curse Actions (Cond Ref) | 0x0 | 0x100ecf30 
DispelCheck | &mdash; | 0xb5 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100dbdf0 
BeginRound | &mdash; | 0xb5 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xb5 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xb5 | 0x0 | 0x100cbab0 


## sp-Remove Deafness

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xb6 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100dbdf0 
BeginRound | &mdash; | 0xb6 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xb6 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xb6 | 0x0 | 0x100cbab0 


## sp-Remove Disease

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xb7 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100dbd90** 
BeginRound | &mdash; | 0xb7 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xb7 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xb7 | 0x0 | 0x100cbab0 


## sp-Remove Fear

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xb8 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100dbdf0 
BeginRound | &mdash; | 0xb8 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xb8 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xb8 | 0x0 | 0x100cbab0 


## sp-Remove Paralysis

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xb9 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100dbdf0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Repel Vermin

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xba | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cf340** 
BeginRound | &mdash; | 0xba | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d5950 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Spell_End | 0xba | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Repel Vermin Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Repel Vermin Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Repel Vermin Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100c99e0** 
ObjectEvent | &mdash; | 0xbb | 0x0 | 0x100d5950 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0xbb | sp-Repel Vermin (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xbb | 0x0 | 0x100cbab0 


## sp-Resist Elements

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Resist Elements (Cond Ref) | 0x0 | 0x100c77d0 
DispelCheck | &mdash; | 0xbd | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Resist_Elements | 0x0 | 0x0 | 0x100c7820 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cf460** 
BeginRound | &mdash; | 0xbd | 0x0 | 0x100dc100 
TakingDamage | &mdash; | 0x0 | 0x0 | **0x100c9aa0** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xbd | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xbd | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x5d | 0xbd | 0x100c3630 
EffectTooltip | &mdash; | 0x3b | 0x0 | 0x100c3dd0 
D20Query | DK_QUE_AI_Fireball_OK | 0x0 | 0x0 | 0x100c7860 


## sp-Resistance

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xbc | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0xbc | 0x0 | 0x100dc100 
SaveThrowLevel | &mdash; | 0x1 | 0xc7 | 0x100c5490 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xbc | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xbc | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x3c | 0x0 | 0x100c3dd0 


## sp-Restoration

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cf560** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Resurrection

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100dbdf0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Righteous Might

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Righteous Might (Cond Ref) | 0x0 | 0x100dc0a0 
DispelCheck | &mdash; | 0xbf | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0xbf | 0x0 | 0x100dc100 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd430 
ToHitBonus2 | &mdash; | 0x1 | 0xff | 0x100c60b0 
GetAC | &mdash; | 0x1 | 0xff | 0x100c6050 
AbilityScoreLevel | &mdash; | 0x0 | 0xff | **0x100ca440** 
AbilityScoreLevel | &mdash; | 0x2 | 0xff | **0x100ca440** 
TakingDamage | &mdash; | 0x5 | 0x0 | **0x100ca3f0** 
GetAttackDice | &mdash; | 0x0 | 0xff | 0x100ca2b0 
GetSizeCategory | &mdash; | 0x0 | 0xff | 0x100c6140 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xbf | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xbf | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x3d | 0x0 | 0x100c3dd0 


## sp-Ring of Freedom of Movement

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xf6 | 0x0 | 0x100db690 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
D20Query | DK_QUE_Critter_Has_Freedom_of_Movement | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Magical_Item_Deactivate | 0x0 | 0x0 | **0x100c35f0** 
D20Signal | DK_SIG_Killed | 0xf6 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xf6 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x26 | 0x0 | 0x100c3dd0 


## sp-Sanctuary

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Sanctuary (Cond Ref) | 0x0 | 0x100dc0a0 
DispelCheck | &mdash; | 0xc0 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_CanBeAffected_PerformAction | sp-Sanctuary (Cond Ref) | 0x0 | **0x100c9c60** 
D20Query | DK_QUE_CanBeAffected_ActionFrame | sp-Sanctuary (Cond Ref) | 0x0 | **0x100c9e90** 
D20Query | DK_QUE_Critter_Has_Condition | sp-Sanctuary (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Signal | DK_SIG_Spell_Sanctuary_Attempt_Save | 0x0 | 0x0 | **0x100ca140** 
BeginRound | &mdash; | 0xc0 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Sequence | 0xc0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xc0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xc0 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x3e | 0x0 | 0x100c3dd0 


## sp-Sanctuary Save Failed

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Sanctuary Save Failed (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0xc2 | sp-Sanctuary (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xc2 | 0x0 | 0x100cbab0 


## sp-Sanctuary Save Succeeded

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Sanctuary Save Succeeded (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0xc1 | sp-Sanctuary (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xc1 | 0x0 | 0x100cbab0 


## sp-See Invisibility

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xc3 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Can_See_Invisible | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0xc3 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xc3 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xc3 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x3f | 0x0 | 0x100c3dd0 


## sp-Shield

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xc4 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Shield (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0xc4 | 0x0 | 0x100dc100 
GetAC | &mdash; | 0x1d | 0xfd | 0x100c4440 
TakingDamage | &mdash; | 0x0 | 0x0 | **0x100ca4a0** 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xc4 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xc4 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x41 | 0x0 | 0x100c3dd0 


## sp-Shield of Faith

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xc5 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0xc5 | 0x0 | 0x100dc100 
GetAC | &mdash; | 0xb | 0xc8 | 0x100c4440 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xc5 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xc5 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x40 | 0x0 | 0x100c3dd0 


## sp-Shillelagh

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xc6 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0xc6 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xc6 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xc6 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x42 | 0x0 | 0x100c3dd0 


## sp-Shocking Grasp

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xc7 | 0x0 | 0x100db690 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd0a0 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_HoldingCharge | 0x0 | 0x0 | 0x100c93d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_TouchAttack | 0xc7 | 0x0 | **0x100dd8f0** 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0xc7 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xc7 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_TouchAttackAdded | 0xc7 | 0x0 | 0x100dbe40 
Tooltip | &mdash; | 0x46 | 0xc7 | 0x100c3390 
RadialMenuEntry | &mdash; | 0xc7 | 0x0 | 0x100c3450 
EffectTooltip | &mdash; | 0x2 | 0x0 | 0x100c3dd0 


## sp-Shout

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100dc0a0 
ConditionAddPre | &mdash; | sp-Remove Deafness (Cond Ref) | 0x0 | 0x100dba20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Is_Deafened | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | 0x100c5d90 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cce30 
BeginRound | &mdash; | 0x33 | 0x0 | 0x100dc100 
InitiativeMod | &mdash; | 0x4 | 0xbe | 0x100c5b00 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x33 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x33 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x4d | 0x0 | 0x100ed150 


## sp-Silence

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xc9 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cf760** 
BeginRound | &mdash; | 0xc9 | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d5b60 
D20Signal | DK_SIG_Spell_End | 0xc9 | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Silence Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Silence Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | **0x100ca4f0** 
D20Query | DK_QUE_Critter_Has_Condition | sp-Silence Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ca4d0** 
ObjectEvent | &mdash; | 0xca | 0x0 | 0x100d5b60 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0xca | sp-Silence (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xca | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x74 | 0xca | 0x100ed150 
EffectTooltip | &mdash; | 0x85 | 0x0 | 0x100c3dd0 


## sp-Sleep

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xcb | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Unconscious | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cf880** 
BeginRound | &mdash; | 0xcb | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_QUE_SneakAttack | 0x0 | 0x0 | **0x0096443b** 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | **0x100dda90** 
D20Signal | DK_SIG_Killed | 0xcb | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xcb | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x87 | 0x0 | 0x100c3dd0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Sleep (Cond Ref) | 0x0 | 0x00960e1c 


## sp-Sleet Storm

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xcc | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cf920** 
BeginRound | &mdash; | 0xcc | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d5d90 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Spell_End | 0xcc | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Sleet Storm Hit

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Sleet Storm Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Query | DK_QUE_Critter_Has_Condition | sp-Sleet Storm Hit (Cond Ref) | 0x0 | 0x100c43d0 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cfa40** 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | **0x100ca620** 
GetMoveSpeedBase | &mdash; | 0x0 | 0x101 | **0x100ca5e0** 
ObjectEvent | &mdash; | 0xcd | 0x0 | 0x100d5d90 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0xcd | sp-Sleet Storm (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xcd | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x88 | 0x0 | 0x100c3dd0 


## sp-Slippery Mind

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100d0960** 
BeginRound | &mdash; | 0xfb | 0x0 | **0x100d7450** 
D20Signal | DK_SIG_Killed | 0xfb | 0x0 | 0x100cbab0 


## sp-Slow

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Haste (Cond Ref) | 0x0 | 0x100dba20 
ConditionAddPre | &mdash; | sp-Slow (Cond Ref) | 0x0 | 0x100ecf30 
DispelCheck | &mdash; | 0xce | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cfaf0** 
BeginRound | &mdash; | 0xce | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | **0x100ca740** 
GetMoveSpeedBase | &mdash; | 0x0 | 0xad | 0x100cabc0 
GetAC | &mdash; | 0x0 | 0xad | 0x100c4440 
ToHitBonus2 | &mdash; | 0x1 | 0xad | 0x100c58a0 
SaveThrowLevel | &mdash; | 0x1 | 0xad | **0x100c5a80** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xce | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xce | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x89 | 0x0 | 0x100c3dd0 


## sp-Soften Earth and Stone

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xcf | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cfb10** 
BeginRound | &mdash; | 0xcf | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d5f60 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Spell_End | 0xcf | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Soften Earth and Stone Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Soften Earth and Stone Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Soften Earth and Stone Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | 0x100cabc0 
ObjectEvent | &mdash; | 0xd0 | 0x0 | 0x100d5f60 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ca7a0** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0xd0 | sp-Soften Earth and Stone (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xd0 | 0x0 | 0x100cbab0 


## sp-Soften Earth and Stone Hit Save Failed

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Soften Earth and Stone Hit Save Failed (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Soften Earth and Stone Hit Save Failed (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ObjectEvent | &mdash; | 0xd1 | 0x0 | 0x100d5f60 
BeginRound | &mdash; | 0xd1 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0xd1 | sp-Soften Earth and Stone (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xd1 | 0x0 | 0x100cbab0 


## sp-Solid Fog

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xd2 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cfc30** 
BeginRound | &mdash; | 0xd2 | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d6110 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Spell_End | 0xd2 | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Solid Fog Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Solid Fog Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Solid Fog Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ca8a0 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100c4420 
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | **0x100ca8c0** 
GetDefenderConcealmentMissChance | &mdash; | 0x0 | 0x0 | **0x100ca920** 
ToHitBonus2 | &mdash; | 0x2 | 0x102 | 0x100c58a0 
DealingDamage | &mdash; | 0x2 | 0x102 | 0x100c5990 
TakingDamage | &mdash; | 0x0 | 0x102 | **0x100ca9a0** 
ObjectEvent | &mdash; | 0xd3 | 0x0 | 0x100d6110 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0xd3 | sp-Solid Fog (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xd3 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x8a | 0x0 | 0x100c3dd0 


## sp-Sound Burst

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc400 
BeginRound | &mdash; | 0xd4 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
ToHitBonusFromDefenderCondition | &mdash; | 0x2 | 0x0 | 0x100cb8e0 
GetAC | &mdash; | 0xe0 | 0x0 | 0x100ed2f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xd4 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xd4 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x59 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0xac | 0x0 | 0x100c3dd0 


## sp-Spell Resistance

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xd5 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cfd50** 
BeginRound | &mdash; | 0xd5 | 0x0 | 0x100dc100 
D20Query | DK_QUE_Critter_Has_Spell_Resistance | 0x0 | 0x0 | 0x100ca9f0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
SpellResistanceMod | &mdash; | 0x13b8 | 0x0 | **0x100caa30** 
SpellImmunityCheck | &mdash; | 0x0 | 0x0 | 0x100ed650 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xd5 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xd5 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x13b8 | 0x0 | 0x100d2e90 
EffectTooltip | &mdash; | 0x3c | 0x0 | 0x100c3dd0 


## sp-Spike Growth

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xd6 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cfe70** 
BeginRound | &mdash; | 0xd6 | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d62e0 
D20Signal | DK_SIG_Spell_End | 0xd6 | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Dismiss_Spells | 0x1 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Spike Growth Damage

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Spike Growth Damage (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Spike Growth Damage (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
GetMoveSpeed | &mdash; | sp-Spike Growth Damage (Cond Ref) | 0x0 | 0x100cabe0 
ObjectEvent | &mdash; | 0xd8 | 0x0 | 0x100d62e0 
D20Signal | DK_SIG_HealSkill | 0x0 | 0x0 | 0x100d64d0 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100d64d0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xd8 | 0x0 | 0x100cbab0 


## sp-Spike Growth Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Spike Growth Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Spike Growth Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | 0x100cabc0 
ObjectEvent | &mdash; | 0xd7 | 0x0 | 0x100d62e0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Combat_Critter_Moved | 0x0 | 0x0 | **0x100caa70** 
D20Signal | DK_SIG_Spell_End | 0xd7 | sp-Spike Growth (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xd7 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x8b | 0x0 | 0x100c3dd0 


## sp-Spike Stones

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xd9 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cff90** 
BeginRound | &mdash; | 0xd9 | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d6660 
D20Signal | DK_SIG_Spell_End | 0xd9 | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Dismiss_Spells | 0x1 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Spike Stones Damage

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Spike Stones Damage (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Spike Stones Damage (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
GetMoveSpeed | &mdash; | sp-Spike Stones Damage (Cond Ref) | 0x0 | 0x100cabe0 
ObjectEvent | &mdash; | 0xdb | 0x0 | 0x100d6660 
D20Signal | DK_SIG_HealSkill | 0x0 | 0x0 | 0x100d64d0 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100d64d0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xdb | 0x0 | 0x100cbab0 


## sp-Spike Stones Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Spike Stones Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Spike Stones Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | 0x100cabc0 
ObjectEvent | &mdash; | 0xda | 0x0 | 0x100d6660 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Combat_Critter_Moved | 0x0 | 0x0 | **0x100cac00** 
D20Signal | DK_SIG_Spell_End | 0xda | sp-Spike Stones (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xda | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x8c | 0x0 | 0x100c3dd0 


## sp-Spiritual Weapon

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xdc | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cfdb0** 
BeginRound | &mdash; | 0xdc | 0x0 | 0x100dc100 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
SpellImmunityCheck | &mdash; | 0x0 | 0x0 | 0x100ed650 
ToHitBonus2 | &mdash; | 0x0 | 0x65 | **0x100cadd0** 
DealingDamage | &mdash; | 0x0 | 0x65 | **0x100cad50** 
GetCriticalHitRange | &mdash; | 0x0 | 0x0 | **0x100cae70** 
GetCriticalHitExtraDice | &mdash; | 0x0 | 0x0 | **0x100caea0** 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0xdc | sp-Spiritual Weapon (Cond Ref) | 0x100d75d0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Spiritual Weapon (Cond Ref) | 0x0 | 0x00960e1c 


## sp-Stinking Cloud

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xdd | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100d00b0** 
BeginRound | &mdash; | 0xdd | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100caf30 
D20Signal | DK_SIG_Spell_End | 0xdd | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Stinking Cloud Hit

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Stinking Cloud Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Stinking Cloud Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100caed0** 
BeginRound | &mdash; | 0xde | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | **0x100ed0b0** 
ObjectEvent | &mdash; | 0xde | 0x0 | 0x100caf30 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0xde | sp-Stinking Cloud (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xde | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x61 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x8d | 0x0 | 0x100c3dd0 


## sp-Stinking Cloud Hit Pre

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Stinking Cloud Hit Pre (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Stinking Cloud Hit Pre (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0xdf | 0x0 | **0x100d6850** 
ObjectEvent | &mdash; | 0xdf | 0x0 | 0x100caf30 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0xdf | sp-Stinking Cloud (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xdf | 0x0 | 0x100cbab0 


## sp-Stoneskin

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xe0 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0xe0 | 0x0 | 0x100dc100 
TakingDamage | &mdash; | 0xa | 0x80 | **0x100ddb90** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xe0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xe0 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x4b | 0xe0 | 0x100c3630 
EffectTooltip | &mdash; | 0x43 | 0x0 | 0x100c3dd0 


## sp-Suggestion

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Suggestion (Cond Ref) | 0x0 | 0x100dc0a0 
DispelCheck | &mdash; | 0xe1 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Suggestion (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Is_AIControlled | 0x0 | 0x0 | **0x100cb150** 
D20Query | DK_QUE_Critter_Is_Charmed | 0x0 | 0x0 | **0x100cb1a0** 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100d01d0** 
BeginRound | &mdash; | 0xe1 | 0x0 | **0x100cb1f0** 
BeginRound | &mdash; | 0xe1 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Critter_Killed | 0x0 | 0x0 | 0x100dc920 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Action_Recipient | 0xe1 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_End | 0x0 | 0x0 | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xe1 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xe1 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x95 | 0x0 | 0x100c3dd0 


## sp-Summon Swarm

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xe2 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Summon Swarm (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100d0280** 
BeginRound | &mdash; | 0xe2 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0xe2 | sp-Summon Swarm (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Concentration_Broken | 0xe2 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0xe2 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0xe2 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xe2 | 0x0 | 0x100cbab0 


## sp-Summoned

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cba10** 
DispelCheck | &mdash; | 0xef | 0x0 | 0x100db690 
D20Query | DK_QUE_Critter_Has_Condition | sp-Summoned (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_ExperienceExempt | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0xef | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
Tooltip | &mdash; | 0x40 | 0x0 | 0x100ed150 
D20Query | DK_QUE_ExperienceExempt | 0x0 | 0x0 | 0x100c7180 


## sp-Tashas Hideous Laughter

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xe3 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100d0310** 
BeginRound | &mdash; | 0xe3 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xe3 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xe3 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x8e | 0x0 | 0x100c3dd0 


## sp-Tree Shape

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xe4 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100d0340** 
BeginRound | &mdash; | 0xe4 | 0x0 | 0x100dc100 
GetAC | &mdash; | 0x9 | 0xde | 0x100c4440 
AbilityScoreLevel | &mdash; | 0x1 | 0xde | **0x100cb2e0** 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Concentration_Broken | 0xe4 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0xe4 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0xe4 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xe4 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x44 | 0x0 | 0x100c3dd0 


## sp-True Seeing

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xe5 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Can_See_Invisible | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_True_Seeing | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0xe5 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xe5 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xe5 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x45 | 0x0 | 0x100c3dd0 


## sp-True Strike

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xe6 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-True Strike (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0xe6 | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x14 | 0xfb | **0x100ddd20** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xe6 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xe6 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x46 | 0x0 | 0x100c3dd0 


## sp-Unholy Blight

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100dc0a0 
ConditionAddPre | &mdash; | sp-Remove Curse (Cond Ref) | 0x0 | 0x100dba20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Unholy Blight (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d03b0 
BeginRound | &mdash; | 0xe7 | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x2 | 0xdf | 0x100c58a0 
DealingDamage | &mdash; | 0x2 | 0xdf | 0x100c5990 
SkillLevel | &mdash; | 0x2 | 0xdf | 0x100c5a30 
AbilityCheckModifier | &mdash; | 0x2 | 0xdf | 0x100c5a30 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xe7 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xe7 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x61 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x98 | 0x0 | 0x100c3dd0 


## sp-Vampiric Touch

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xe8 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Vampiric Touch (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd0a0 
BeginRound | &mdash; | 0xe8 | 0x0 | 0x100dc100 
DealingDamage2 | &mdash; | 0xe8 | 0x0 | **0x100cb480** 
TakingDamage2 | &mdash; | 0xe8 | 0x0 | 0x100e8fd0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Temporary_Hit_Points_Removed | 0xe8 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xe8 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xe8 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Temporary_Hit_Points_Removed | 0xe8 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x46 | 0xe8 | 0x100c3390 
Tooltip | &mdash; | 0x4a | 0x0 | 0x100e9150 
RadialMenuEntry | &mdash; | 0xe8 | 0x0 | 0x100c3450 
EffectTooltip | &mdash; | 0x47 | 0x0 | 0x100c3dd0 


## sp-Virtue

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xe9 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100d03d0** 
BeginRound | &mdash; | 0xe9 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Temporary_Hit_Points_Removed | 0xe9 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Temporary_Hit_Points_Removed | 0xe9 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0xe9 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xe9 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x48 | 0x0 | 0x100c3dd0 


## sp-Vrock Screech

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100dc0a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
BeginRound | &mdash; | 0xf4 | 0x0 | 0x100dc100 
D20Query | DK_QUE_Critter_Is_Stunned | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_SneakAttack | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Helpless | 0x0 | 0x0 | 0x100c7180 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
GetAC | &mdash; | 0x0 | 0x0 | 0x100ed2f0 
ToHitBonusFromDefenderCondition | &mdash; | 0x2 | 0x0 | 0x100cb8e0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xf4 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xf4 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x59 | 0x0 | 0x100ed150 


## sp-Vrock Spores

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100dc0a0 
ConditionAddPre | &mdash; | sp-Bless (Cond Ref) | 0x0 | 0x100dba20 
ConditionAddPre | &mdash; | sp-Neutralize Poison (Cond Ref) | 0x0 | 0x100dba20 
ConditionAddPre | &mdash; | sp-Remove Disease (Cond Ref) | 0x0 | 0x100dba20 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0xf5 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0xf5 | 0x0 | **0x100cb910** 
D20Signal | DK_SIG_Killed | 0xf5 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xf5 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x37 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x82 | 0x0 | 0x100c3dd0 


## sp-Web

Arguments: 5

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xea | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100d04c0** 
BeginRound | &mdash; | 0xea | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d6d70 
D20Signal | DK_SIG_Web_Burning | 0xea | 0x0 | **0x100ddf40** 
D20Signal | DK_SIG_Spell_End | 0xea | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Dismiss_Spells | 0x1 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Web Off

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Web Off (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Web Off (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
TurnBasedStatusInit | &mdash; | 0xec | sp-Web Off (Cond Ref) | 0x100d69f0 
GetMoveSpeedBase | &mdash; | 0x0 | 0xe6 | **0x100cb5a0** 
ObjectEvent | &mdash; | 0xec | 0x0 | 0x100d6d70 
TakingDamage2 | &mdash; | 0xec | 0x0 | 0x100cb7d0 
D20Signal | DK_SIG_Dismiss_Spells | 0x1 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0xec | sp-Web (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xec | 0x0 | 0x100cbab0 


## sp-Web On

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Web On (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | **0x100cb760** 
D20Query | DK_QUE_Critter_Has_Condition | sp-Web On (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Query | DK_QUE_Is_BreakFree_Possible | 0x0 | 0x0 | 0x00965e0d 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100d05f0** 
ToHitBonus2 | &mdash; | 0x2 | 0xe6 | **0x100cb6b0** 
AbilityScoreLevel | &mdash; | 0x1 | 0xe6 | **0x100cb650** 
GetMoveSpeedBase | &mdash; | 0x0 | 0xe6 | **0x100cb700** 
ObjectEvent | &mdash; | 0xeb | 0x0 | 0x100d6d70 
TakingDamage2 | &mdash; | 0xeb | 0x0 | 0x100cb7d0 
D20Signal | DK_SIG_Dismiss_Spells | 0x1 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_BreakFree | 0xeb | sp-Web Off (Cond Ref) | 0x100d69f0 
D20Signal | DK_SIG_Spell_End | 0xeb | sp-Web (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xeb | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x65 | 0x0 | 0x100ed150 
RadialMenuEntry | &mdash; | 0xeb | 0x0 | **0x100cb4f0** 
EffectTooltip | &mdash; | 0x91 | 0x0 | 0x100c3dd0 


## sp-Wind Wall

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xed | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100d0610** 
BeginRound | &mdash; | 0xed | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d6ff0 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Spell_End | 0xed | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Wind Wall Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Wind Wall Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Wind Wall Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
ObjectEvent | &mdash; | 0xee | 0x0 | 0x100d6ff0 
GetDefenderConcealmentMissChance | &mdash; | 0x1e | 0x0 | **0x100cb850** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0xee | sp-Wind Wall (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xee | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x59 | 0x0 | 0x100c3dd0 
