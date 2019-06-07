
## sp-Aid

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x3 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cbe00** 
BeginRound | &mdash; | 0x3 | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x1 | 0x8e | 0x100c4b30 
SaveThrowLevel | &mdash; | 0x1 | 0x8e | 0x100c51d0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Temporary_Hit_Points_Removed | 0x3 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Temporary_Hit_Points_Removed | 0x3 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x3 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x3 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x8 | 0x0 | 0x100c3dd0 


## sp-Animal Friendship

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x4 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Animal Friendship (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Is_Charmed | 0x0 | 0x0 | 0x100c4370 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cbf10** 
D20Signal | DK_SIG_Spell_End | 0x0 | 0x0 | 0x100d75d0 
D20Signal | DK_SIG_Critter_Killed | 0x0 | 0x0 | 0x100dc920 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Action_Recipient | 0x4 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x4 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x4 | 0x0 | 0x100cbab0 


## sp-Animal Growth

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Animal Growth (Cond Ref) | 0x0 | 0x100dc0a0 
DispelCheck | &mdash; | 0x5 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x5 | 0x0 | 0x100dc100 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd430 
ToHitBonus2 | &mdash; | 0x1 | 0x112 | 0x100c60b0 
GetAC | &mdash; | 0x1 | 0x112 | 0x100c6050 
GetAC | &mdash; | 0x2 | 0x112 | **0x100c6080** 
AbilityScoreLevel | &mdash; | 0x0 | 0x8 | **0x100c60e0** 
AbilityScoreLevel | &mdash; | 0x2 | 0x4 | **0x100c60e0** 
AbilityScoreLevel | &mdash; | 0x1 | 0x2 | **0x100c60e0** 
SaveThrowLevel | &mdash; | 0x4 | 0x112 | 0x100c5490 
TakingDamage | &mdash; | 0xa | 0x4 | **0x100c6020** 
GetAttackDice | &mdash; | 0x0 | 0x112 | **0x100c5ee0** 
GetSizeCategory | &mdash; | 0x0 | 0x112 | 0x100c6140 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x5 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x5 | 0x0 | 0x100cbab0 


## sp-Animal Trance

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x6 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Animal Trance (Cond Ref) | 0x0 | 0x100c43d0 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cbfa0** 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x6 | sp-Animal Trance (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Concentration_Broken | 0x6 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0x6 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Spell_End | 0x0 | 0x0 | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x6 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x6 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x59 | 0x0 | 0x100ed150 


## sp-Animate Dead

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Animate Dead (Cond Ref) | 0x0 | 0x10262530 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cc040** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x7 | 0x0 | 0x100cbab0 


## sp-Bane

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Bless (Cond Ref) | 0x0 | 0x100dba20 
DispelCheck | &mdash; | 0x8 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cc220** 
BeginRound | &mdash; | 0x8 | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x1 | 0x98 | 0x100c4b30 
SaveThrowLevel | &mdash; | 0x1 | 0x98 | 0x100c51d0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x8 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x8 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x5c | 0x0 | 0x100c3dd0 


## sp-Barkskin

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x9 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x9 | 0x0 | 0x100dc100 
GetAC | &mdash; | 0xa | 0x8d | 0x100c4440 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x9 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x9 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x9 | 0x0 | 0x100c3dd0 


## sp-Bestow Curse Ability

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Remove Curse (Cond Ref) | 0x0 | 0x100dba20 
DispelCheck | &mdash; | 0xa | 0x0 | 0x100db380 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cc240** 
D20Query | DK_QUE_Critter_Has_Condition | sp-Bestow Curse Ability (Cond Ref) | 0x0 | 0x100c43d0 
AbilityScoreLevel | &mdash; | 0x0 | 0xf3 | **0x100c6230** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
Tooltip | &mdash; | 0x33 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x6a | 0x0 | **0x100c3f20** 


## sp-Bestow Curse Actions

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Remove Curse (Cond Ref) | 0x0 | 0x100dba20 
DispelCheck | &mdash; | 0xc | 0x0 | 0x100db380 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Bestow Curse Ability (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc2a0 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | **0x100c6160** 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
Tooltip | &mdash; | 0x33 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x6a | 0xc4 | 0x100c3dd0 


## sp-Bestow Curse Rolls

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Remove Curse (Cond Ref) | 0x0 | 0x100dba20 
DispelCheck | &mdash; | 0xb | 0x0 | 0x100db380 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Bestow Curse Rolls (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc2a0 
ToHitBonus2 | &mdash; | 0x4 | 0xf3 | 0x100c6200 
SaveThrowLevel | &mdash; | 0x4 | 0xf3 | **0x100c61d0** 
AbilityCheckModifier | &mdash; | 0x4 | 0xf3 | 0x100eba70 
SkillLevel | &mdash; | 0x4 | 0xf3 | **0x100c61a0** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
Tooltip | &mdash; | 0x33 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x6a | 0xc5 | 0x100c3e70 


## sp-Bless

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Vrock Spores (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | sp-Bane (Cond Ref) | 0x0 | 0x100dba20 
DispelCheck | &mdash; | 0xd | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Obj_Is_Blessed | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cc2c0** 
BeginRound | &mdash; | 0xd | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x1 | 0x8e | 0x100c4b30 
SaveThrowLevel | &mdash; | 0x1 | 0x8e | 0x100c51d0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xd | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xd | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0xa | 0x0 | 0x100c3dd0 


## sp-Blindness

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100dc0a0 
ConditionAddPre | &mdash; | sp-Blindness (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | sp-Remove Blindness (Cond Ref) | 0x0 | 0x100dba20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Blindness (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Is_Blinded | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc2e0 
BeginRound | &mdash; | 0xbd | 0x0 | 0x100dc100 
SkillLevel | &mdash; | 0x0 | 0x4 | 0x100efcf0 
SkillLevel | &mdash; | 0x1 | 0x4 | 0x100efcf0 
GetMoveSpeed | &mdash; | 0x0 | 0x0 | 0x100efd60 
GetAttackerConcealmentMissChance | &mdash; | 0x32 | 0xbd | 0x100efda0 
ToHitBonusFromDefenderCondition | &mdash; | 0x2 | 0x0 | 0x100efca0 
GetAC | &mdash; | 0xbd | 0x0 | 0x100ed2f0 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xe | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xe | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x4c | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x5d | 0x4c | 0x100c3e70 


## sp-Blink

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xf | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | **0x100c6350** 
D20Query | DK_QUE_Critter_Has_Condition | sp-Blink (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
BeginRound | &mdash; | 0xf | 0x0 | 0x100dc100 
GetMoveSpeed | &mdash; | 0x0 | 0x0 | **0x100c6280** 
GetDefenderConcealmentMissChance | &mdash; | 0x0 | 0xfe | **0x100c62d0** 
GetAttackerConcealmentMissChance | &mdash; | 0x14 | 0x0 | **0x100c62a0** 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xf | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xf | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x6e | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0xb | 0x0 | 0x100c3dd0 


## sp-Blur

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x10 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0x10 | 0x0 | 0x100dc100 
GetDefenderConcealmentMissChance | &mdash; | 0x14 | 0x0 | 0x100c5be0 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x10 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x10 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0xc | 0x0 | 0x100c3dd0 


## sp-Break Enchantment

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x11 | 0x0 | **0x100cc300** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x11 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x11 | 0x0 | 0x100cbab0 


## sp-Bulls Strength

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x12 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x12 | 0x0 | 0x100dc100 
AbilityScoreLevel | &mdash; | 0x0 | 0xd9 | 0x100c5c30 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x12 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x12 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0xd | 0x0 | 0x100c3dd0 


## sp-Call Lightning

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Call Lightning (Cond Ref) | 0x0 | 0x100ecf30 
DispelCheck | &mdash; | 0x13 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Can_Call_Lightning | 0x0 | 0x0 | 0x100c6440 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc360 
BeginRound | &mdash; | 0x13 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_Call_Lightning | 0x13 | 0x0 | 0x100dca80 
D20Signal | DK_SIG_Killed | 0x13 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x13 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x6c | 0x13 | 0x100c6490 
RadialMenuEntry | &mdash; | 0x13 | 0x0 | **0x100c6530** 
EffectTooltip | &mdash; | 0x57 | 0x0 | 0x100c3dd0 


## sp-Call Lightning Storm

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Call Lightning Storm (Cond Ref) | 0x0 | 0x100ecf30 
DispelCheck | &mdash; | 0x13 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Can_Call_Lightning | 0x0 | 0x0 | 0x100c6440 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc360 
BeginRound | &mdash; | 0x13 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_Call_Lightning | 0x13 | 0x0 | 0x100dca80 
D20Signal | DK_SIG_Killed | 0x13 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x13 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x6c | 0x13 | 0x100c6490 
RadialMenuEntry | &mdash; | 0x13 | 0x0 | **0x100c65b0** 
EffectTooltip | &mdash; | 0x5a | 0x0 | 0x100c3dd0 


## sp-Calm Animals

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100dc0a0 
DispelCheck | &mdash; | 0x14 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Calm Animals (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc400 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
ToHitBonusFromDefenderCondition | &mdash; | 0x2 | 0x0 | 0x100cb8e0 
GetAC | &mdash; | 0xe0 | 0x0 | 0x100ed2f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Concentration_Broken | 0x14 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0x14 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Action_Recipient | 0x14 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_End | 0x0 | 0x0 | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x14 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x14 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x59 | 0x0 | 0x100ed150 


## sp-Calm Emotions

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x15 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Calm Emotions (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_IsActionInvalid_CheckAction | sp-Calm Emotions (Cond Ref) | 0x0 | **0x100c6630** 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cc420** 
D20Signal | DK_SIG_Dismiss_Spells | 0x1 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x15 | sp-Calm Emotions (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Concentration_Broken | 0x15 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0x15 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Action_Recipient | 0x15 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x15 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x15 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x69 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x5e | 0x0 | 0x100c3dd0 


## sp-Cats Grace

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x16 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x16 | 0x0 | 0x100dc100 
AbilityScoreLevel | &mdash; | 0x1 | 0xda | 0x100c5c30 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x16 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x16 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0xe | 0x0 | 0x100c3dd0 


## sp-Cause Fear

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x17 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Is_Afraid | 0x0 | 0x0 | 0x100c5cd0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc4c0 
BeginRound | &mdash; | 0x17 | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x2 | 0xac | 0x100c4b30 
SaveThrowLevel | &mdash; | 0x2 | 0xac | 0x100c51d0 
SkillLevel | &mdash; | 0x2 | 0xac | 0x100c4e50 
AbilityCheckModifier | &mdash; | 0x2 | 0xac | 0x100c5020 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x17 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x17 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x34 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x75 | 0x0 | 0x100c3dd0 


## sp-Chaos Hammer

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x18 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0x0 | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Chaos Hammer (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cc500** 
BeginRound | &mdash; | 0x18 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | **0x100c6690** 
ToHitBonus2 | &mdash; | 0x2 | 0x11a | **0x100c40a0** 
DealingDamage | &mdash; | 0x2 | 0x11a | **0x100c40f0** 
SaveThrowLevel | &mdash; | 0x2 | 0x11a | 0x100c4140 
GetAC | &mdash; | 0x2 | 0x11a | **0x100c4190** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x18 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x18 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x41 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0xa6 | 0x0 | 0x100c3dd0 


## sp-Charm Monster

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Charm Monster (Cond Ref) | 0x0 | 0x100dc0a0 
DispelCheck | &mdash; | 0x19 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Charm Monster (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Is_Charmed | 0x0 | 0x0 | 0x100c4370 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cc520** 
BeginRound | &mdash; | 0x19 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Critter_Killed | 0x0 | 0x0 | 0x100dc920 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Action_Recipient | 0x19 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_End | 0x0 | 0x0 | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x19 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x19 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Spell_End | 0x19 | sp-Charm Monster (Cond Ref) | 0x100d75d0 
EffectTooltip | &mdash; | 0x5f | 0x0 | 0x100c3dd0 


## sp-Charm Person

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Charm Person (Cond Ref) | 0x0 | 0x100dc0a0 
DispelCheck | &mdash; | 0x1a | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Charm Person (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Is_Charmed | 0x0 | 0x0 | 0x100c4370 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cc5b0** 
BeginRound | &mdash; | 0x1a | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Critter_Killed | 0x0 | 0x0 | 0x100dc920 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Action_Recipient | 0x1a | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_End | 0x0 | 0x0 | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x1a | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x1a | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Spell_End | 0x1a | sp-Charm Person (Cond Ref) | 0x100d75d0 
EffectTooltip | &mdash; | 0x61 | 0x0 | 0x100c3dd0 


## sp-Charm Person or Animal

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Charm Person or Animal (Cond Ref) | 0x0 | 0x100dc0a0 
DispelCheck | &mdash; | 0x1b | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Charm Person or Animal (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Is_Charmed | 0x0 | 0x0 | 0x100c4370 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cc640** 
BeginRound | &mdash; | 0x1b | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Critter_Killed | 0x0 | 0x0 | 0x100dc920 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Action_Recipient | 0x1b | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_End | 0x0 | 0x0 | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x1b | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x1b | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Spell_End | 0x1b | sp-Charm Person or Animal (Cond Ref) | 0x100d75d0 
EffectTooltip | &mdash; | 0x60 | 0x0 | 0x100c3dd0 


## sp-Chill Metal

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heat Metal (Cond Ref) | 0x0 | 0x100dc0a0 
DispelCheck | &mdash; | 0x1c | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x1c | 0x0 | 0x100dc100 
BeginRound | &mdash; | 0x1c | 0x0 | **0x100c6790** 
TakingDamage | &mdash; | 0x0 | 0x0 | **0x100c66d0** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x1c | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x1c | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0xa5 | 0x0 | 0x100c3dd0 


## sp-Chill Touch

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x1d | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_HoldingCharge | 0x0 | 0x0 | 0x100c93d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd0a0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_TouchAttack | 0x1d | 0x0 | **0x100dcb80** 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x1d | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x1d | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_TouchAttackAdded | 0x1d | 0x0 | 0x100dbe40 
D20Signal | DK_SIG_Spell_End | 0x1d | sp-Chill Touch (Cond Ref) | 0x100d75d0 
Tooltip | &mdash; | 0x46 | 0x1d | 0x100c3390 
RadialMenuEntry | &mdash; | 0x1d | 0x0 | 0x100c3450 
EffectTooltip | &mdash; | 0x2 | 0x0 | 0x100c3dd0 


## sp-Clairaudience Clairvoyance

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x1e | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Clairaudience Clairvoyance (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cc6d0** 
BeginRound | &mdash; | 0x1e | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x1e | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x1e | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x56 | 0x0 | 0x100c3dd0 


## sp-Cloudkill

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x1f | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cc6e0** 
BeginRound | &mdash; | 0x1f | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d36b0 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Spell_End | 0x1f | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Cloudkill-Damage

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Cloudkill-Damage (Cond Ref) | 0x0 | **0x100c68b0** 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Query | DK_QUE_Critter_Has_Condition | sp-Cloudkill-Damage (Cond Ref) | 0x0 | 0x100c43d0 
BeginRound | &mdash; | 0x0 | 0x0 | **0x100c6900** 
ObjectEvent | &mdash; | 0x20 | 0x0 | 0x100d36b0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x20 | sp-Cloudkill (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x20 | 0x0 | 0x100cbab0 


## sp-Color Spray Blind

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100dc0a0 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cc820** 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Color Spray Blind (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Is_Blinded | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x21 | 0x0 | 0x100dc100 
SkillLevel | &mdash; | 0x0 | 0x4 | 0x100efcf0 
SkillLevel | &mdash; | 0x1 | 0x4 | 0x100efcf0 
GetMoveSpeed | &mdash; | 0x0 | 0x0 | 0x100efd60 
GetAttackerConcealmentMissChance | &mdash; | 0x32 | 0xbd | 0x100efda0 
ToHitBonusFromDefenderCondition | &mdash; | 0x2 | 0x0 | 0x100efca0 
GetAC | &mdash; | 0xbd | 0x0 | 0x100ed2f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x21 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x21 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x4c | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x64 | 0x0 | 0x100c3dd0 


## sp-Color Spray Stun

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100dc0a0 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cc930** 
BeginRound | &mdash; | 0x22 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
ToHitBonusFromDefenderCondition | &mdash; | 0x2 | 0x0 | 0x100cb8e0 
GetAC | &mdash; | 0xe0 | 0x0 | 0x100ed2f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x22 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x22 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x59 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x65 | 0x0 | 0x100c3dd0 


## sp-Color Spray Unconscious

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Helpless | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_SneakAttack | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_CoupDeGrace | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Unconscious | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cca00** 
BeginRound | &mdash; | 0x23 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x23 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x23 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x26 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x66 | 0x0 | 0x100c3dd0 


## sp-Command

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x24 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Command (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Query | DK_QUE_Critter_Is_Afraid | 0x0 | 0x0 | **0x100c6b80** 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | **0x100c6c00** 
BeginRound | &mdash; | 0x24 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x24 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x24 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0xa3 | 0x0 | 0x100c3dd0 


## sp-Concentrating

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Concentrating (Cond Ref) | 0x0 | 0x100ecfa0 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Is_Concentrating | 0x0 | 0x0 | 0x100c93d0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Concentrating (Cond Ref) | 0x0 | 0x100c43d0 
TakingDamage2 | &mdash; | 0x2 | 0x0 | **0x100d31f0** 
D20Signal | DK_SIG_Sequence | 0x2 | 0x0 | **0x100d3100** 
D20Signal | DK_SIG_Action_Recipient | 0x2 | 0x0 | **0x100d32b0** 
D20Signal | DK_SIG_Remove_Concentration | 0x2 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x2 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x62 | 0x0 | **0x100c3530** 
RadialMenuEntry | &mdash; | 0x2 | 0x0 | **0x100c34c0** 


## sp-Confusion

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100dc0a0 
ConditionAddPre | &mdash; | sp-Calm Emotions (Cond Ref) | 0x0 | 0x100ecf30 
DispelCheck | &mdash; | 0x25 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_AI_Has_Spell_Override | 0x0 | 0x0 | **0x100c6d10** 
D20Query | DK_QUE_Critter_Is_Confused | 0x0 | 0x0 | **0x100c6d60** 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x10262530 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc800 
BeginRound | &mdash; | 0x25 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | **0x100c6dc0** 
D20Signal | DK_SIG_Action_Recipient | 0x25 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x0 | 0x0 | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x25 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x25 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x71 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x68 | 0x0 | 0x100c3dd0 


## sp-Consecrate

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x26 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ccb10** 
BeginRound | &mdash; | 0x26 | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d3850 
D20Signal | DK_SIG_Spell_End | 0x26 | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Consecrate Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Consecrate Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Consecrate Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Is_On_Consecrate_Ground | 0x3 | 0x6 | 0x100c6f70 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ObjectEvent | &mdash; | 0x27 | 0x0 | 0x100d3850 
D20Signal | DK_SIG_Spell_End | 0x27 | sp-Consecrate (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x27 | 0x0 | 0x100cbab0 


## sp-Consecrate Hit Undead

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Consecrate Hit Undead (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Consecrate Hit Undead (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ToHitBonus2 | &mdash; | 0x1 | 0xec | **0x100c6f10** 
DealingDamage | &mdash; | 0x1 | 0xec | **0x100c6f40** 
SaveThrowLevel | &mdash; | 0x1 | 0xec | **0x100c6ee0** 
ObjectEvent | &mdash; | 0x28 | 0x0 | 0x100d3850 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x28 | sp-Consecrate (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x28 | 0x0 | 0x100cbab0 


## sp-Control Plants

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x29 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ccc30** 
BeginRound | &mdash; | 0x29 | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d3de0 
D20Signal | DK_SIG_Spell_End | 0x29 | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Control Plants Charm

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Control Plants Charm (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Control Plants Charm (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Is_Charmed | 0x0 | 0x0 | 0x100c4370 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ccd80** 
ObjectEvent | &mdash; | 0x2b | 0x0 | 0x100d3de0 
D20Signal | DK_SIG_Critter_Killed | 0x0 | 0x0 | 0x100dc920 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x2b | sp-Control Plants (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x2b | 0x0 | 0x100cbab0 


## sp-Control Plants Disentangle

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Control Plants Disentangle (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Control Plants Disentangle (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ObjectEvent | &mdash; | 0x2c | 0x0 | 0x100d3de0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x2c | sp-Control Plants (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x2c | 0x0 | 0x100cbab0 


## sp-Control Plants Entangle

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Control Plants Entangle (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | **0x100c70c0** 
D20Query | DK_QUE_Critter_Has_Condition | sp-Control Plants Entangle (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cce10 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100c4420 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Query | DK_QUE_Is_BreakFree_Possible | 0x0 | 0x0 | 0x100c7180 
ToHitBonus2 | &mdash; | 0x2 | 0xe4 | 0x100c6200 
AbilityScoreLevel | &mdash; | 0x1 | 0xe4 | 0x100c7890 
GetMoveSpeed | &mdash; | 0x0 | 0xe4 | **0x100c7080** 
ObjectEvent | &mdash; | 0x2e | 0x0 | 0x100d3de0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_BreakFree | 0x2e | 0x0 | **0x100d3bc0** 
D20Signal | DK_SIG_Spell_End | 0x2e | sp-Control Plants (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x2e | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x63 | 0x0 | 0x100ed150 
RadialMenuEntry | &mdash; | 0x2e | 0x0 | 0x100c6fa0 
EffectTooltip | &mdash; | 0x69 | 0x0 | 0x100c3dd0 


## sp-Control Plants Entangle Pre

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Control Plants Entangle Pre (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Control Plants Entangle Pre (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x2d | 0x0 | **0x100d3a20** 
GetMoveSpeed | &mdash; | 0x0 | 0xe4 | 0x100c7040 
ObjectEvent | &mdash; | 0x2d | 0x0 | 0x100d3de0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x2d | sp-Control Plants (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x2d | 0x0 | 0x100cbab0 


## sp-Control Plants Tracking

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x2a | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
SkillLevel | &mdash; | 0xa | 0xe2 | **0x100c7140** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x2a | sp-Control Plants (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x2a | 0x0 | 0x100cbab0 


## sp-Darkvision

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x2f | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Can_See_Darkvision | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x2f | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x2f | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x2f | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x10 | 0x0 | 0x100c3dd0 


## sp-Daze

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100dc0a0 
DispelCheck | &mdash; | 0x30 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cce50 
BeginRound | &mdash; | 0x30 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x30 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x30 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x48 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x6b | 0x0 | 0x100c3dd0 


## sp-Deafness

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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cce30 
InitiativeMod | &mdash; | 0x4 | 0xbe | 0x100c5b00 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x33 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x33 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x4d | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0xa2 | 0x4d | 0x100c3e70 


## sp-Death Knell

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x31 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cce70** 
BeginRound | &mdash; | 0x31 | 0x0 | 0x100dc100 
BaseCasterLevelMod | &mdash; | 0x31 | 0x1 | **0x100c71a0** 
AbilityScoreLevel | &mdash; | 0x0 | 0xbc | 0x100c5c30 
D20Signal | DK_SIG_Temporary_Hit_Points_Removed | 0x31 | 0x0 | 0x100c71c0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x31 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x31 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x11 | 0x0 | 0x100c3dd0 


## sp-Death Ward

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x32 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Negative Energy Protection (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x32 | 0x0 | 0x100dc100 
SpellImmunityCheck | &mdash; | 0x0 | 0x0 | 0x100ed650 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x32 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x32 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x12 | 0x0 | 0x100c3dd0 


## sp-Delay Poison

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Vrock Spores (Cond Ref) | 0x0 | 0x100ecf30 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Delay Poison (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x34 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x34 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x34 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x13 | 0x0 | 0x100c3dd0 


## sp-Desecrate

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x35 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ccf80** 
BeginRound | &mdash; | 0x35 | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d4050 
D20Signal | DK_SIG_Spell_End | 0x35 | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Desecrate Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Desecrate Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Desecrate Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Is_On_Desecrate_Ground | 0x3 | 0x6 | 0x100c6f70 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ObjectEvent | &mdash; | 0x36 | 0x0 | 0x100d4050 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x36 | sp-Desecrate (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x36 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x6d | 0x0 | 0x100c3dd0 


## sp-Desecrate Hit Undead

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Desecrate Hit Undead (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Desecrate Hit Undead (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x1 | 0x2 | **0x100c71f0** 
ToHitBonus2 | &mdash; | 0x1 | 0xeb | **0x100c7330** 
DealingDamage | &mdash; | 0x1 | 0xeb | **0x100c7360** 
SaveThrowLevel | &mdash; | 0x1 | 0xeb | **0x100c7300** 
ObjectEvent | &mdash; | 0x37 | 0x0 | 0x100d4050 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Temporary_Hit_Points_Removed | 0x37 | 0x0 | 0x100c71c0 
D20Signal | DK_SIG_Spell_End | 0x37 | sp-Desecrate (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x37 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x6c | 0x0 | 0x100c3dd0 


## sp-Detect Chaos

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x38 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Can_Detect_Chaos | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0x38 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Concentration_Broken | 0x38 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0x38 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x38 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x38 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x14 | 0x0 | 0x100c3dd0 


## sp-Detect Evil

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x39 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Can_Detect_Evil | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0x39 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Concentration_Broken | 0x39 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0x39 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x39 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x39 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x15 | 0x0 | 0x100c3dd0 


## sp-Detect Good

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x3a | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Can_Detect_Good | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0x3a | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Concentration_Broken | 0x3a | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0x3a | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x3a | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x3a | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x15 | 0x0 | 0x100c3dd0 


## sp-Detect Law

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x3b | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Can_Detect_Law | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0x3b | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Concentration_Broken | 0x3b | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0x3b | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x3b | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x3b | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x16 | 0x0 | 0x100c3dd0 


## sp-Detect Magic

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x3c | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Can_Detect_Magic | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0x3c | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Concentration_Broken | 0x3c | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0x3c | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x3c | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x3c | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x17 | 0x0 | 0x100c3dd0 


## sp-Detect Secret Doors

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x3d | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0x3d | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Concentration_Broken | 0x3d | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0x3d | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x3d | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x3d | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x18 | 0x0 | 0x100c3dd0 


## sp-Detect Undead

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x3e | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Can_Detect_Undead | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0x3e | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Concentration_Broken | 0x3e | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0x3e | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x3e | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x3e | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x19 | 0x0 | 0x100c3dd0 


## sp-Dimensional Anchor

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x3f | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Dimensional Anchor (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x3f | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x3f | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x3f | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0xa1 | 0x0 | 0x100c3dd0 


## sp-Discern Lies

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x40 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Can_Discern_Lies | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x40 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x40 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x40 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x1a | 0x0 | 0x100c3dd0 


## sp-Dispel Air

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x41 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_HoldingCharge | 0x0 | 0x0 | 0x100c93d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd0a0 
BeginRound | &mdash; | 0x41 | 0x0 | 0x100dc100 
GetAC | &mdash; | 0x4 | 0x10c | 0x100c41f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_TouchAttack | 0x41 | 0x0 | 0x100dcf10 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x41 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x41 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_TouchAttackAdded | 0x41 | 0x0 | 0x100dbe40 
Tooltip | &mdash; | 0x46 | 0x41 | 0x100c3390 
EffectTooltip | &mdash; | 0x2 | 0x0 | 0x100c3dd0 
RadialMenuEntry | &mdash; | 0x41 | 0x0 | 0x100c3450 


## sp-Dispel Chaos

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x45 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_HoldingCharge | 0x0 | 0x0 | 0x100c93d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd0a0 
BeginRound | &mdash; | 0x45 | 0x0 | 0x100dc100 
GetAC | &mdash; | 0x4 | 0xaf | 0x100c41f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_TouchAttack | 0x45 | 0x0 | 0x100dcf10 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x45 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x45 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_TouchAttackAdded | 0x45 | 0x0 | 0x100dbe40 
EffectTooltip | &mdash; | 0x2 | 0x0 | 0x100c3dd0 
Tooltip | &mdash; | 0x46 | 0x45 | 0x100c3390 
RadialMenuEntry | &mdash; | 0x45 | 0x0 | 0x100c3450 


## sp-Dispel Earth

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x42 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_HoldingCharge | 0x0 | 0x0 | 0x100c93d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd0a0 
BeginRound | &mdash; | 0x42 | 0x0 | 0x100dc100 
GetAC | &mdash; | 0x4 | 0x10d | 0x100c41f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_TouchAttack | 0x42 | 0x0 | 0x100dcf10 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x42 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x42 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_TouchAttackAdded | 0x42 | 0x0 | 0x100dbe40 
Tooltip | &mdash; | 0x46 | 0x42 | 0x100c3390 
EffectTooltip | &mdash; | 0x2 | 0x0 | 0x100c3dd0 
RadialMenuEntry | &mdash; | 0x42 | 0x0 | 0x100c3450 


## sp-Dispel Evil

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x46 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_HoldingCharge | 0x0 | 0x0 | 0x100c93d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd0a0 
BeginRound | &mdash; | 0x46 | 0x0 | 0x100dc100 
GetAC | &mdash; | 0x4 | 0xb0 | 0x100c41f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_TouchAttack | 0x46 | 0x0 | 0x100dcf10 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x46 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x46 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_TouchAttackAdded | 0x46 | 0x0 | 0x100dbe40 
EffectTooltip | &mdash; | 0x2 | 0x0 | 0x100c3dd0 
Tooltip | &mdash; | 0x46 | 0x46 | 0x100c3390 
RadialMenuEntry | &mdash; | 0x46 | 0x0 | 0x100c3450 


## sp-Dispel Fire

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x43 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_HoldingCharge | 0x0 | 0x0 | 0x100c93d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd0a0 
BeginRound | &mdash; | 0x43 | 0x0 | 0x100dc100 
GetAC | &mdash; | 0x4 | 0x10e | 0x100c41f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_TouchAttack | 0x43 | 0x0 | 0x100dcf10 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x43 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x43 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_TouchAttackAdded | 0x43 | 0x0 | 0x100dbe40 
Tooltip | &mdash; | 0x46 | 0x43 | 0x100c3390 
EffectTooltip | &mdash; | 0x2 | 0x0 | 0x100c3dd0 
RadialMenuEntry | &mdash; | 0x43 | 0x0 | 0x100c3450 


## sp-Dispel Good

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x47 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_HoldingCharge | 0x0 | 0x0 | 0x100c93d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd0a0 
BeginRound | &mdash; | 0x47 | 0x0 | 0x100dc100 
GetAC | &mdash; | 0x4 | 0xb1 | 0x100c41f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_TouchAttack | 0x47 | 0x0 | 0x100dcf10 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x47 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x47 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_TouchAttackAdded | 0x47 | 0x0 | 0x100dbe40 
EffectTooltip | &mdash; | 0x2 | 0x0 | 0x100c3dd0 
Tooltip | &mdash; | 0x46 | 0x47 | 0x100c3390 
RadialMenuEntry | &mdash; | 0x47 | 0x0 | 0x100c3450 


## sp-Dispel Law

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x48 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_HoldingCharge | 0x0 | 0x0 | 0x100c93d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd0a0 
BeginRound | &mdash; | 0x48 | 0x0 | 0x100dc100 
GetAC | &mdash; | 0x4 | 0xb2 | 0x100c41f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_TouchAttack | 0x48 | 0x0 | 0x100dcf10 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x48 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x48 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_TouchAttackAdded | 0x48 | 0x0 | 0x100dbe40 
EffectTooltip | &mdash; | 0x2 | 0x0 | 0x100c3dd0 
Tooltip | &mdash; | 0x46 | 0x48 | 0x100c3390 
RadialMenuEntry | &mdash; | 0x48 | 0x0 | 0x100c3450 


## sp-Dispel Magic

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x49 | 0x0 | **0x100dba80** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x49 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x49 | 0x0 | 0x100cbab0 


## sp-Dispel Water

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x44 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_HoldingCharge | 0x0 | 0x0 | 0x100c93d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd0a0 
BeginRound | &mdash; | 0x44 | 0x0 | 0x100dc100 
GetAC | &mdash; | 0x4 | 0x10f | 0x100c41f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_TouchAttack | 0x44 | 0x0 | 0x100dcf10 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x44 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x44 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_TouchAttackAdded | 0x44 | 0x0 | 0x100dbe40 
Tooltip | &mdash; | 0x46 | 0x44 | 0x100c3390 
EffectTooltip | &mdash; | 0x2 | 0x0 | 0x100c3dd0 
RadialMenuEntry | &mdash; | 0x44 | 0x0 | 0x100c3450 


## sp-Displacement

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x4a | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x4a | 0x0 | 0x100dc100 
GetDefenderConcealmentMissChance | &mdash; | 0x32 | 0x0 | 0x100c5be0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x4a | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x4a | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x1b | 0x0 | 0x100c3dd0 


## sp-Divine Favor

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x4b | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cd0e0** 
BeginRound | &mdash; | 0x4b | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x0 | 0xaa | **0x100c4a90** 
DealingDamage | &mdash; | 0x0 | 0xaa | **0x100c4af0** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x4b | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x4b | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x1c | 0x0 | 0x100c3dd0 


## sp-Divine Power

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x4c | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cd100** 
BeginRound | &mdash; | 0x4c | 0x0 | 0x100dc100 
ToHitBonusBase | &mdash; | 0x0 | 0xfa | **0x100c7390** 
AbilityScoreLevel | &mdash; | 0x0 | 0xfa | **0x100c7450** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x4c | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x4c | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x1d | 0x0 | 0x100c3dd0 


## sp-Dominate Animal

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x4d | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Dominate Animal (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Is_Charmed | 0x0 | 0x0 | 0x100c4370 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cd230** 
BeginRound | &mdash; | 0x4d | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Critter_Killed | 0x0 | 0x0 | 0x100dc920 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x4d | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x4d | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0xa0 | 0x0 | 0x100c3dd0 


## sp-Dominate Person

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x4e | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Dominate Person (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Is_Charmed | 0x0 | 0x0 | 0x100c4370 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cd2d0** 
BeginRound | &mdash; | 0x4e | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Critter_Killed | 0x0 | 0x0 | 0x100dc920 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x4e | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x4e | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0xa0 | 0x0 | 0x100c3dd0 


## sp-Doom

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x4f | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cd370** 
BeginRound | &mdash; | 0x4f | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x2 | 0xa9 | 0x100c4b30 
DealingDamage | &mdash; | 0x2 | 0xa9 | 0x100c4d00 
SkillLevel | &mdash; | 0x2 | 0xa9 | 0x100c4e50 
AbilityCheckModifier | &mdash; | 0x2 | 0xa9 | 0x100c5020 
SaveThrowLevel | &mdash; | 0x2 | 0xa9 | 0x100c4140 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x4f | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x4f | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x6f | 0x0 | 0x100c3dd0 


## sp-Dust of Disappearance

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xfa | 0x0 | 0x100db690 
D20Query | DK_QUE_Critter_Has_Condition | sp-Invisibility (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ce290 
BeginRound | &mdash; | 0xfa | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xfa | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xfa | 0x0 | 0x100cbab0 

