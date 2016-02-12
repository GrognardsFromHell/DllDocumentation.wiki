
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


## sp-Eagles Splendor

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x50 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x50 | 0x0 | 0x100dc100 
AbilityScoreLevel | &mdash; | 0x5 | 0x124 | 0x100c5c30 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x50 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x50 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0xe | 0x0 | 0x100c3dd0 


## sp-Emotion Despair

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Emotion Hope (Cond Ref) | 0x0 | 0x100dba20 
DispelCheck | &mdash; | 0x51 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Emotion Despair (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x51 | 0x0 | 0x100cd390 
BeginRound | &mdash; | 0x51 | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x2 | 0x103 | 0x100c4b30 
DealingDamage | &mdash; | 0x2 | 0x103 | 0x100c4d00 
SkillLevel | &mdash; | 0x2 | 0x103 | 0x100c4e50 
AbilityCheckModifier | &mdash; | 0x2 | 0x103 | 0x100c5020 
SaveThrowLevel | &mdash; | 0x2 | 0x103 | 0x100c5380 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x51 | 0x0 | 0x100d75d0 
D20Signal | DK_SIG_Concentration_Broken | 0x51 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0x51 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x51 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x51 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x70 | 0x0 | 0x100c3dd0 


## sp-Emotion Fear

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Emotion Rage (Cond Ref) | 0x0 | 0x100dba20 
DispelCheck | &mdash; | 0x52 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Emotion Fear (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x52 | 0x0 | 0x100cd390 
BeginRound | &mdash; | 0x52 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x52 | 0x0 | 0x100d75d0 
D20Signal | DK_SIG_Concentration_Broken | 0x52 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0x52 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x52 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x52 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x74 | 0x0 | 0x100c3dd0 


## sp-Emotion Friendship

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Emotion Hate (Cond Ref) | 0x0 | 0x100dba20 
DispelCheck | &mdash; | 0x53 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Emotion Friendship (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x53 | 0x0 | 0x100cd390 
BeginRound | &mdash; | 0x53 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x53 | 0x0 | 0x100d75d0 
D20Signal | DK_SIG_Concentration_Broken | 0x53 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0x53 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x53 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x53 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x71 | 0x0 | 0x100c3dd0 


## sp-Emotion Hate

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Emotion Friendship (Cond Ref) | 0x0 | 0x100dba20 
DispelCheck | &mdash; | 0x54 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Emotion Hate (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x54 | 0x0 | 0x100cd390 
BeginRound | &mdash; | 0x54 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x54 | 0x0 | 0x100d75d0 
D20Signal | DK_SIG_Concentration_Broken | 0x54 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0x54 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x54 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x54 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x72 | 0x0 | 0x100c3dd0 


## sp-Emotion Hope

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Emotion Despair (Cond Ref) | 0x0 | 0x100dba20 
DispelCheck | &mdash; | 0x55 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Emotion Hope (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x55 | 0x0 | 0x100cd390 
BeginRound | &mdash; | 0x55 | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x2 | 0x104 | 0x100c4b30 
DealingDamage | &mdash; | 0x2 | 0x104 | 0x100c4d00 
SkillLevel | &mdash; | 0x2 | 0x104 | 0x100c4e50 
AbilityCheckModifier | &mdash; | 0x2 | 0x104 | 0x100c5020 
SaveThrowLevel | &mdash; | 0x2 | 0x104 | 0x100c5380 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x55 | 0x0 | 0x100d75d0 
D20Signal | DK_SIG_Concentration_Broken | 0x55 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0x55 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x55 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x55 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x1e | 0x0 | 0x100c3dd0 


## sp-Emotion Rage

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x56 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Emotion Rage (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
ConditionAdd | &mdash; | 0x56 | 0x0 | 0x100cd390 
BeginRound | &mdash; | 0x56 | 0x0 | 0x100dc100 
AbilityScoreLevel | &mdash; | 0x0 | 0x105 | **0x100c74d0** 
AbilityScoreLevel | &mdash; | 0x2 | 0x105 | **0x100c74d0** 
GetAC | &mdash; | 0x0 | 0x105 | 0x100c4440 
SaveThrowLevel | &mdash; | 0x1 | 0x105 | **0x100c7490** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x56 | 0x0 | 0x100d75d0 
D20Signal | DK_SIG_Concentration_Broken | 0x56 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Concentration_Broken | 0x56 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x56 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x56 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x73 | 0x0 | 0x100c3dd0 


## sp-Endurance

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x57 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x57 | 0x0 | 0x100dc100 
AbilityScoreLevel | &mdash; | 0x2 | 0xba | 0x100c5c30 
D20Signal | DK_SIG_Killed | 0x57 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x57 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x1f | 0x0 | 0x100c3dd0 


## sp-Endure Elements

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Endure Elements (Cond Ref) | 0x0 | 0x100c77d0 
DispelCheck | &mdash; | 0x58 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Endure_Elements | 0x0 | 0x0 | 0x100c7820 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cd4b0** 
BeginRound | &mdash; | 0x58 | 0x0 | 0x100dc100 
BeginRound | &mdash; | 0x58 | 0x0 | **0x100c7510** 
TakingDamage | &mdash; | 0x0 | 0x0 | **0x100c7530** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x58 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x58 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x5c | 0x58 | 0x100c3630 
EffectTooltip | &mdash; | 0x20 | 0x0 | 0x100c3dd0 
D20Query | DK_QUE_AI_Fireball_OK | 0x0 | 0x0 | 0x100c7860 


## sp-Enlarge

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Enlarge (Cond Ref) | 0x0 | 0x100dc0a0 
ConditionAddPre | &mdash; | sp-Reduce (Cond Ref) | 0x0 | 0x100dba20 
DispelCheck | &mdash; | 0x59 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Enlarge (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd430 
BeginRound | &mdash; | 0x59 | 0x0 | 0x100dc100 
AbilityScoreLevel | &mdash; | 0x0 | 0xf4 | 0x100c7950 
AbilityScoreLevel | &mdash; | 0x1 | 0xf4 | 0x100c7950 
GetAttackDice | &mdash; | 0x0 | 0xf4 | 0x100ca2b0 
GetSizeCategory | &mdash; | 0x0 | 0xf4 | 0x100c6140 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x59 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x59 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x21 | 0x0 | 0x100c3dd0 


## sp-Entangle

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x5a | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cd5b0** 
BeginRound | &mdash; | 0x5a | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d45e0 
D20Signal | DK_SIG_Spell_End | 0x5a | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Dismiss_Spells | 0x1 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Entangle Off

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Entangle Off (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Entangle Off (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x5c | 0x0 | **0x100d4440** 
GetMoveSpeed | &mdash; | 0x0 | 0xe4 | 0x100c7040 
ObjectEvent | &mdash; | 0x5c | 0x0 | 0x100d45e0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x5c | sp-Entangle (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x5c | 0x0 | 0x100cbab0 


## sp-Entangle On

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Entangle On (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | **0x100c79e0** 
D20Query | DK_QUE_Critter_Has_Condition | sp-Entangle On (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cce10 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100c4420 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Query | DK_QUE_Is_BreakFree_Possible | 0x0 | 0x0 | 0x00965e0d 
ToHitBonus2 | &mdash; | 0x2 | 0xe4 | 0x100c6200 
AbilityScoreLevel | &mdash; | 0x1 | 0xe4 | 0x100c7890 
GetMoveSpeedBase | &mdash; | 0x0 | 0xe4 | **0x100c78d0** 
ObjectEvent | &mdash; | 0x5b | 0x0 | 0x100d45e0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_BreakFree | 0x5b | 0x0 | **0x100d4220** 
D20Signal | DK_SIG_Spell_End | 0x5b | sp-Entangle (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x5b | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x63 | 0x0 | 0x100ed150 
RadialMenuEntry | &mdash; | 0x5b | 0x0 | 0x100c6fa0 
EffectTooltip | &mdash; | 0x69 | 0x0 | 0x100c3dd0 


## sp-Entropic Shield

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x5d | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0x5d | 0x0 | 0x100dc100 
GetDefenderConcealmentMissChance | &mdash; | 0x14 | 0x0 | **0x100c7a00** 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x5d | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x5d | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x22 | 0x0 | 0x100c3dd0 


## sp-Expeditious Retreat

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x5e | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0x5e | 0x0 | 0x100dc100 
GetMoveSpeed | &mdash; | 0x1e | 0x11b | 0x100c8b00 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x5e | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x5e | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x23 | 0x0 | 0x100c3dd0 


## sp-Faerie Fire

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x5f | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Faerie Fire (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0x5f | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x5f | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x5f | 0x0 | 0x100cbab0 


## sp-False Life

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x60 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-False Life (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cd6d0** 
BeginRound | &mdash; | 0x60 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Temporary_Hit_Points_Removed | 0x60 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Temporary_Hit_Points_Removed | 0x60 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x60 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x60 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x49 | 0x0 | 0x100c3dd0 


## sp-Fear

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x61 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Is_Afraid | 0x0 | 0x0 | 0x100c5cd0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc4c0 
BeginRound | &mdash; | 0x61 | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x2 | 0xac | 0x100c4b30 
SaveThrowLevel | &mdash; | 0x2 | 0xac | 0x100c51d0 
SkillLevel | &mdash; | 0x2 | 0xac | 0x100c4e50 
AbilityCheckModifier | &mdash; | 0x2 | 0xac | 0x100c5020 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x61 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x61 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x34 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x74 | 0x0 | 0x100c3dd0 


## sp-Feeblemind

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100dc0a0 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Mute | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_CannotUseIntSkill | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_CannotUseChaSkill | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
AbilityScoreLevel | DK_STAT_INTELLIGENCE | 0x1 | 0x0 | 0x100c7a60 
AbilityScoreLevel | DK_STAT_CHARISMA | 0x1 | 0x0 | 0x100c7a60 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | **0x100c7a90** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x62 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x62 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x76 | 0x0 | 0x100c3dd0 


## sp-Find Traps

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x63 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Can_Find_Traps | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x63 | 0x0 | 0x100dc100 
SkillLevel | &mdash; | 0x0 | 0x11c | **0x100c7ad0** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x63 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x63 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x24 | 0x0 | 0x100c3dd0 


## sp-Fire Shield

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x64 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0x64 | 0x0 | 0x100dc100 
ReflexThrow | &mdash; | 0x0 | 0x0 | **0x100c7b70** 
TakingDamage | &mdash; | 0x0 | 0x0 | **0x100c7bd0** 
TakingDamage2 | &mdash; | 0x64 | 0x0 | **0x100c7c40** 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x64 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x64 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x5f | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x25 | 0x0 | 0x100c3dd0 
D20Query | DK_QUE_AI_Fireball_OK | 0x0 | 0x0 | 0x100c7180 


## sp-Flare

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x65 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cce50 
BeginRound | &mdash; | 0x65 | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x1 | 0xab | 0x100c58a0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x65 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x65 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x48 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x9f | 0x0 | 0x100c3dd0 


## sp-Fog Cloud

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x66 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cd7d0** 
BeginRound | &mdash; | 0x66 | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d4830 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Spell_End | 0x66 | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Fog Cloud Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Fog Cloud Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Fog Cloud Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ca8a0 
GetDefenderConcealmentMissChance | &mdash; | 0x0 | 0x0 | **0x100c7da0** 
ObjectEvent | &mdash; | 0x67 | 0x0 | 0x100d4830 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x67 | sp-Fog Cloud (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x67 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x58 | 0x0 | 0x100c3dd0 


## sp-Foxs Cunning

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x68 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x68 | 0x0 | 0x100dc100 
AbilityScoreLevel | &mdash; | 0x3 | 0x125 | 0x100c5c30 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x68 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x68 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0xe | 0x0 | 0x100c3dd0 


## sp-Freedom of Movement

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x69 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Freedom_of_Movement | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x69 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x69 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x69 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x26 | 0x0 | 0x100c3dd0 


## sp-Frog Tongue

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Critter_Is_Grappling | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Condition | sp-Frog Tongue (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100d0730** 
BeginRound | &mdash; | 0xf0 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Spell_Grapple_Removed | 0xf0 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_HP_Changed | 0xf0 | 0x0 | 0x100de090 
D20Signal | DK_SIG_Critter_Killed | 0xf0 | 0x0 | 0x100dc800 
D20Signal | DK_SIG_Killed | 0xf0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xf0 | 0x0 | 0x100cbab0 


## sp-Frog Tongue Grappled

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Frog Tongue Swallowed (Cond Ref) | 0x0 | 0x100dc0a0 
D20Query | DK_QUE_Critter_Is_Grappling | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Condition | sp-Frog Tongue Grappled (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Query | DK_QUE_Is_BreakFree_Possible | 0x0 | 0x0 | 0x100c7180 
D20Signal | DK_SIG_Spell_End | 0xf1 | sp-Frog Tongue Grappled (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_BreakFree | 0xf1 | 0x0 | 0x100d71a0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Critter_Killed | 0xf1 | 0x0 | 0x100dc800 
D20Signal | DK_SIG_Killed | 0xf1 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xf1 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100ed030 


## sp-Frog Tongue Swallowed

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100d08a0** 
D20Query | DK_QUE_Critter_Has_Condition | sp-Frog Tongue Swallowed (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Query | DK_QUE_Is_BreakFree_Possible | 0x0 | 0x0 | 0x100ecf10 
BeginRound | &mdash; | 0xf2 | 0x0 | **0x100de2a0** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_HP_Changed | 0xf2 | 0x0 | 0x100de090 
D20Signal | DK_SIG_BreakFree | 0xf2 | 0x0 | 0x100d71a0 
D20Signal | DK_SIG_Spell_Grapple_Removed | 0xf2 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_Grapple_Removed | 0xf2 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Critter_Killed | 0xf2 | 0x0 | 0x100dc800 
D20Signal | DK_SIG_Killed | 0xf2 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xf2 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0xf2 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 


## sp-Frog Tongue Swallowing

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Query | DK_QUE_Critter_Has_Condition | sp-Frog Tongue Swallowing (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
GetMoveSpeedBase | &mdash; | 0x0 | 0xe8 | 0x100cb890 
GetMoveSpeed | &mdash; | 0x0 | 0xe8 | 0x100cb890 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_HP_Changed | 0xf3 | 0x0 | 0x100de090 
D20Signal | DK_SIG_Killed | 0xf3 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xf3 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Critter_Killed | 0xf3 | 0x0 | 0x100dc800 
D20Signal | DK_SIG_Spell_Grapple_Removed | 0xf3 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 


## sp-Gaseous Form

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x6a | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Is_Immune_Poison | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | **0x100c7f00** 
D20Query | DK_QUE_Critter_Is_Immune_Critical_Hits | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Condition | sp-Gaseous Form (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cd8f0** 
BeginRound | &mdash; | 0x6a | 0x0 | 0x100dc100 
TakingDamage | &mdash; | 0xa | 0x4 | **0x100c7fb0** 
GetAC | &mdash; | 0x0 | 0x0 | **0x100c7ec0** 
GetMoveSpeedBase | &mdash; | 0xa | 0xe5 | 0x100c7e70 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x6a | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x6a | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x27 | 0x0 | 0x100c3dd0 


## sp-Ghoul Touch

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x6b | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_HoldingCharge | 0x0 | 0x0 | 0x100c93d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd0a0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_TouchAttack | 0x6b | 0x0 | **0x100d4a00** 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x6b | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x6b | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_TouchAttackAdded | 0x6b | 0x0 | 0x100dbe40 
Tooltip | &mdash; | 0x46 | 0x6b | 0x100c3390 
RadialMenuEntry | &mdash; | 0x6b | 0x0 | 0x100c3450 
EffectTooltip | &mdash; | 0x2 | 0x0 | 0x100c3dd0 


## sp-Ghoul Touch Paralyzed

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Remove Paralysis (Cond Ref) | 0x6c | 0x100db9c0 
DispelCheck | &mdash; | 0x6c | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Is_Held | 0x0 | 0x0 | 0x100c4300 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd920 
BeginRound | &mdash; | 0x6c | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Critter_Killed | 0x0 | 0x0 | 0x100dc920 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x6c | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x6c | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x78 | 0x0 | 0x100c3dd0 


## sp-Ghoul Touch Stench

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x6d | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cda00** 
BeginRound | &mdash; | 0x6d | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100c7fe0 
D20Signal | DK_SIG_Spell_End | 0x6d | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Ghoul Touch Stench Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Ghoul Touch Stench Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAddPre | &mdash; | sp-Remove Curse (Cond Ref) | 0x0 | 0x100dba20 
ConditionAddPre | &mdash; | sp-Neutralize Poison (Cond Ref) | 0x0 | 0x100dba20 
ConditionAddPre | &mdash; | sp-Ghoul Touch Stench Hit (Cond Ref) | 0x0 | 0x100c7e20 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d03b0 
ObjectEvent | &mdash; | 0x6e | 0x0 | 0x100c7fe0 
ToHitBonus2 | &mdash; | 0x2 | 0x100 | 0x100c58a0 
DealingDamage | &mdash; | 0x2 | 0x100 | 0x100c5990 
SkillLevel | &mdash; | 0x2 | 0x100 | 0x100c5a30 
AbilityCheckModifier | &mdash; | 0x2 | 0x100 | 0x100c5a30 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x6e | sp-Ghoul Touch Stench (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x6e | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x61 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x8d | 0x0 | 0x100c3dd0 


## sp-Glibness

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x6f | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Glibness (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0x6f | 0x0 | 0x100dc100 
SkillLevel | DK_SKILL_Bluff | 0x1e | 0x128 | **0x100c8200** 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x6f | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x6f | 0x0 | 0x100cbab0 


## sp-Glitterdust

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x71 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Glitterdust (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x71 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x71 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x71 | 0x0 | 0x100cbab0 


## sp-Glitterdust Blindness

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100dc0a0 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Is_Blinded | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAddPre | &mdash; | sp-Remove Blindness (Cond Ref) | 0x0 | 0x100dba20 
DispelCheck | &mdash; | 0xe | 0x0 | 0x100db690 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc2e0 
BeginRound | &mdash; | 0xe | 0x0 | 0x100dc100 
SkillLevel | &mdash; | 0x0 | 0x4 | 0x100efcf0 
SkillLevel | &mdash; | 0x1 | 0x4 | 0x100efcf0 
GetMoveSpeed | &mdash; | 0x0 | 0x0 | 0x100efd60 
GetAttackerConcealmentMissChance | &mdash; | 0x32 | 0xbd | 0x100efda0 
ToHitBonusFromDefenderCondition | &mdash; | 0x2 | 0x0 | 0x100efca0 
GetAC | &mdash; | 0xbd | 0x0 | 0x100ed2f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xe | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xe | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x4c | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x7a | 0x0 | 0x100c3dd0 


## sp-Goodberry

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cdb10** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Goodberry Tally

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Goodberry (Cond Ref) | 0x0 | **0x100c8240** 
ConditionAddPre | &mdash; | sp-Goodberry Tally (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cdc00** 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100cc800 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100cbab0 


## sp-Grease

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x74 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cdc30** 
BeginRound | &mdash; | 0x74 | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d4c90 
D20Signal | DK_SIG_Spell_End | 0x74 | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Grease Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Grease Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Grease Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100c8270 
GetMoveSpeedBase | &mdash; | 0x0 | 0xea | 0x100cabc0 
ObjectEvent | &mdash; | 0x75 | 0x0 | 0x100d4c90 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Combat_Critter_Moved | 0x0 | 0x0 | 0x100c8270 
D20Signal | DK_SIG_Spell_End | 0x75 | sp-Grease (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x75 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x9e | 0x0 | 0x100c3dd0 


## sp-Greater Heroism

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x76 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cdd50** 
BeginRound | &mdash; | 0x76 | 0x0 | 0x100dc100 
SpellImmunityCheck | &mdash; | 0x0 | 0x0 | 0x100ed650 
ToHitBonus2 | &mdash; | 0x4 | 0x12b | 0x100c4b30 
SaveThrowLevel | &mdash; | 0x4 | 0x12b | 0x100c5380 
SkillLevel | &mdash; | 0x4 | 0x12b | 0x100c4e50 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x76 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x76 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x3d | 0x0 | 0x100c3dd0 


## sp-Greater Magic Fang

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x77 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x77 | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x0 | 0xd2 | 0x100c4850 
DealingDamage | &mdash; | 0x0 | 0xd2 | 0x100c4970 
DealingDamage | &mdash; | 0x0 | 0xd2 | 0x100c5b50 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x77 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x77 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x28 | 0x0 | 0x100c3dd0 


## sp-Greater Magic Weapon

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x78 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Obj_Is_Blessed | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100dbb30** 
BeginRound | &mdash; | 0x78 | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x0 | 0xd4 | 0x100c4850 
DealingDamage | &mdash; | 0x0 | 0xd4 | 0x100c4970 
DealingDamage | &mdash; | 0x0 | 0xd4 | 0x100c5b50 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x78 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x78 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x29 | 0x0 | 0x100c3dd0 


## sp-Guidance

Arguments: 5

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Guidance (Cond Ref) | 0x0 | 0x100dc0a0 
DispelCheck | &mdash; | 0x79 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cde50** 
BeginRound | &mdash; | 0x79 | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x1 | 0xdb | **0x100dd240** 
SaveThrowLevel | &mdash; | 0x1 | 0xdb | **0x100dd2d0** 
SkillLevel | &mdash; | 0x1 | 0xdb | **0x100dd360** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x79 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x79 | 0x0 | 0x100cbab0 
RadialMenuEntry | &mdash; | 0x79 | 0x0 | **0x100c8340** 
EffectTooltip | &mdash; | 0x2a | 0x0 | 0x100c3dd0 


## sp-Gust of Wind

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x7a | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x7a | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | **0x100c85b0** 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
SkillLevel | &mdash; | 0x4 | 0x115 | 0x100c8530 
ToHitBonus2 | &mdash; | 0x4 | 0x115 | **0x100c8570** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x7a | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x7a | 0x0 | 0x100cbab0 


## sp-Halt Undead

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x7c | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Is_Held | 0x0 | 0x0 | 0x100c4300 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd920 
BeginRound | &mdash; | 0x7c | 0x0 | 0x100dc100 
TakingDamage2 | &mdash; | 0x7c | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Critter_Killed | 0x0 | 0x0 | 0x100dc920 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Action_Recipient | 0x7c | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_End | 0x0 | 0x0 | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x7c | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x7c | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x7b | 0x0 | 0x100c3dd0 


## sp-Harm

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100cdeb0** 


## sp-Haste

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Slow (Cond Ref) | 0x0 | 0x100dba20 
DispelCheck | &mdash; | 0x7b | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cde90 
BeginRound | &mdash; | 0x7b | 0x0 | 0x100dc100 
SaveThrowLevel | &mdash; | 0x1 | 0xae | **0x100c8780** 
GetBonusAttacks | &mdash; | 0x0 | 0x0 | 0x100c87c0 
GetAC | &mdash; | 0x8 | 0xae | 0x100c4440 
ToHitBonus2 | &mdash; | 0x1 | 0xae | 0x100c58a0 
GetMoveSpeedBase | &mdash; | 0x0 | 0xae | 0x100c86f0 
GetMoveSpeed | &mdash; | 0x0 | 0xae | 0x100c8720 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x7b | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x7b | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x2b | 0x0 | 0x100c3dd0 


## sp-Heal

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ce010** 


## sp-Heat Metal

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Chill Metal (Cond Ref) | 0x0 | 0x100dc0a0 
DispelCheck | &mdash; | 0x7f | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x7f | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x7f | 0x0 | **0x100c88a0** 
TakingDamage | &mdash; | 0x0 | 0x0 | **0x100c87e0** 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x7f | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x7f | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0xa4 | 0x0 | 0x100c3dd0 


## sp-Heroism

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x80 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
BeginRound | &mdash; | 0x80 | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x2 | 0x12a | 0x100c4b30 
SaveThrowLevel | &mdash; | 0x2 | 0x12a | 0x100c5380 
SkillLevel | &mdash; | 0x2 | 0x12a | 0x100c4e50 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x80 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x80 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x3d | 0x0 | 0x100c3dd0 


## sp-Hold Animal

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Remove Paralysis (Cond Ref) | 0x0 | 0x100db9c0 
DispelCheck | &mdash; | 0x81 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Is_Held | 0x0 | 0x0 | 0x100c4300 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd920 
BeginRound | &mdash; | 0x81 | 0x0 | 0x100c3fe0 
BeginRound | &mdash; | 0x81 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100dc9b0 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Critter_Killed | 0x0 | 0x0 | 0x100dc920 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x81 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x81 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x7c | 0x0 | 0x100c3dd0 


## sp-Hold Monster

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Remove Paralysis (Cond Ref) | 0x0 | 0x100db9c0 
DispelCheck | &mdash; | 0x82 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0x0 | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Is_Held | 0x0 | 0x0 | 0x100c4300 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd920 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0x82 | 0x0 | 0x100c3fe0 
BeginRound | &mdash; | 0x82 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100dc9b0 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Critter_Killed | 0x0 | 0x0 | 0x100dc920 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x82 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x82 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x7d | 0x0 | 0x100c3dd0 


## sp-Hold Person

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Remove Paralysis (Cond Ref) | 0x0 | 0x100db9c0 
DispelCheck | &mdash; | 0x83 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Is_Held | 0x0 | 0x0 | 0x100c4300 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd920 
BeginRound | &mdash; | 0x83 | 0x0 | 0x100c3fe0 
BeginRound | &mdash; | 0x83 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100dc9b0 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Critter_Killed | 0x0 | 0x0 | 0x100dc920 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x83 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x83 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x7e | 0x0 | 0x100c3dd0 


## sp-Hold Portal

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x84 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
BeginRound | &mdash; | 0x84 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x84 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x84 | 0x0 | 0x100cbab0 


## sp-Hold Touch Spell

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x0 | 0x0 | 0x100db690 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd0a0 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Query | DK_QUE_HoldingCharge | 0x0 | 0x0 | 0x100c93d0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_TouchAttack | 0x0 | 0x0 | **0x100dc680** 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Spell_Cast | 0x0 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_TouchAttackAdded | 0x0 | 0x0 | 0x100dbe40 
Tooltip | &mdash; | 0x46 | 0x0 | 0x100c3390 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100c3450 
EffectTooltip | &mdash; | 0x2 | 0x0 | 0x100c3dd0 


## sp-Holy Smite

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100dc0a0 
ConditionAddPre | &mdash; | sp-Remove Blindness (Cond Ref) | 0x0 | 0x100dba20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Is_Blinded | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc2e0 
BeginRound | &mdash; | 0xe | 0x0 | 0x100dc100 
SkillLevel | &mdash; | 0x0 | 0x4 | 0x100efcf0 
SkillLevel | &mdash; | 0x1 | 0x4 | 0x100efcf0 
GetMoveSpeed | &mdash; | 0x0 | 0x0 | 0x100efd60 
GetAttackerConcealmentMissChance | &mdash; | 0x32 | 0xbd | 0x100efda0 
ToHitBonusFromDefenderCondition | &mdash; | 0x2 | 0x0 | 0x100efca0 
GetAC | &mdash; | 0xbd | 0x0 | 0x100ed2f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0xe | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xe | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x4c | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x7f | 0x0 | 0x100c3dd0 


## sp-Ice Storm

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x86 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ce170** 
BeginRound | &mdash; | 0x86 | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d4e60 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Spell_End | 0x86 | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Ice Storm Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Ice Storm Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Ice Storm Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100c89c0** 
ObjectEvent | &mdash; | 0x87 | 0x0 | 0x100d4e60 
SkillLevel | &mdash; | 0x4 | 0x11f | 0x100c8530 
GetMoveSpeedBase | &mdash; | 0x0 | 0x11f | 0x100cabc0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x87 | sp-Ice Storm (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x87 | 0x0 | 0x100cbab0 


## sp-Improved Invisibility

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x8f | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Invisibility (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ce290 
BeginRound | &mdash; | 0x8f | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x8f | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x8f | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x2c | 0x0 | 0x100c3dd0 


## sp-Invisibility

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x88 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Invisibility (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ce290 
BeginRound | &mdash; | 0x88 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Sequence | 0x88 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x88 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x88 | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x30 | 0x0 | 0x100c3dd0 


## sp-Invisibility Purge

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x89 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ce320** 
BeginRound | &mdash; | 0x89 | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d5010 
D20Signal | DK_SIG_Spell_End | 0x89 | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Invisibility Purge Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Invisibility Purge Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Invisibility Purge Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
ObjectEvent | &mdash; | 0x8a | 0x0 | 0x100d5010 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x8a | sp-Invisibility Purge (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x8a | 0x0 | 0x100cbab0 


## sp-Invisibility Sphere

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x8b | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ce470** 
BeginRound | &mdash; | 0x8b | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d51e0 
D20Signal | DK_SIG_Spell_End | 0x8b | 0x0 | 0x100d3430 
D20Signal | DK_SIG_Combat_End | 0x1 | 0x0 | 0x100de560 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Invisibility Sphere Hit

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Invisibility Sphere Hit (Cond Ref) | 0x0 | 0x100c7e20 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Invisibility Sphere Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100c8a70** 
ObjectEvent | &mdash; | 0x8c | 0x0 | 0x100d51e0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0x8c | sp-Invisibility (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0x8c | 0x0 | 0x100cbab0 


## sp-Invisibility to Animals

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x8d | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Invisibility (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ce290 
BeginRound | &mdash; | 0x8d | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Sequence | 0x8d | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x8d | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x8d | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x30 | 0x0 | 0x100c3dd0 


## sp-Invisibility to Undead

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x8e | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | sp-Invisibility (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ce290 
BeginRound | &mdash; | 0x8e | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Sequence | 0x8e | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x8e | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x8e | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x30 | 0x0 | 0x100c3dd0 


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
