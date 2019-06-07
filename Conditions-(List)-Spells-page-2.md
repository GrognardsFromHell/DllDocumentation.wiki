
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

