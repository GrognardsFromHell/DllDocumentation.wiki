## Global

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
AbilityScoreLevel | &mdash; | 0x0 | 0x0 | 0x100ee020 
StatBaseGet | &mdash; | 0x0 | 0x0 | 0x100ee020 
GetAC | &mdash; | 0x0 | 0x0 | 0x100ee050 (UNQ) 
ToHitBonusBase | &mdash; | 0x0 | 0x0 | 0x100ee1b0 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100ee280 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100ee590 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100ee6a0 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100ee610 (UNQ) 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100ee760 (UNQ) 
GetCriticalHitRange | &mdash; | 0x0 | 0x0 | 0x100eeb10 (UNQ) 
GetCriticalHitExtraDice | &mdash; | 0x0 | 0x0 | 0x100eeb60 (UNQ) 
InitiativeMod | &mdash; | 0x0 | 0x0 | 0x100eebb0 (UNQ) 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | 0x100eebf0 (UNQ) 
SkillLevel | &mdash; | 0x0 | 0x0 | 0x100eed20 (UNQ) 
SkillLevel | DK_SKILL_Sleight_of_Hand | 0x0 | 0x0 | 0x100eeee0 
SkillLevel | DK_SKILL_Diplomacy | 0x0 | 0x0 | 0x100eee70 (UNQ) 
SkillLevel | DK_SKILL_Intimidate | 0x0 | 0x0 | 0x100eeee0 
SkillLevel | DK_SKILL_Disable_Device | 0x0 | 0x0 | 0x100eef20 
SkillLevel | DK_SKILL_Perform | 0x0 | 0x0 | 0x100eef70 (UNQ) 
SkillLevel | DK_SKILL_Open_Lock | 0x0 | 0x0 | 0x100eef20 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | 0x100ef2a0 (UNQ) 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100eefc0 (UNQ) 
Tooltip | &mdash; | 0x0 | 0x0 | 0x100eefe0 (UNQ) 
D20Query | DK_QUE_AOOIncurs | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_ActionTriggersAOO | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | 0x100ef060 (UNQ) 
D20Query | DK_QUE_CanBeFlanked | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_WieldedTwoHanded | 0x0 | 0x0 | 0x100ef4b0 (UNQ) 
D20Query | DK_QUE_EnterCombat | 0x0 | 0x0 | 0x100c7180 
GetNumAttacksBase | &mdash; | 0x0 | 0x0 | 0x100efef0 (UNQ) 
GetCritterNaturalAttacksNum | &mdash; | 0x0 | 0x0 | 0x100ef330 (UNQ) 
CurrentHP | &mdash; | 0x0 | 0x0 | 0x100ef360 (UNQ) 
MaxHP | &mdash; | 0x0 | 0x0 | 0x100ef3a0 (UNQ) 
GetLevel | &mdash; | 0x0 | 0x0 | 0x100eed90 (UNQ) 
D20Signal | DK_SIG_Inventory_Update | 0x0 | 0x0 | 0x100ece10 
D20Signal | DK_SIG_Update_Encumbrance | 0x0 | 0x0 | 0x100ece10 
D20Query | DK_QUE_Critter_Is_Encumbered_Light | 0x0 | 0x0 | 0x100ece80 (UNQ) 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100eedd0 (UNQ) 
D20Query | DK_QUE_Is_BreakFree_Possible | 0x0 | 0x0 | 0x100ecf10 
D20Query | DK_QUE_ActionTriggersAOO | 0x0 | 0x0 | 0x100c7180 


## AI Controlled

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_12 | 0xc | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | AI Controlled (Cond Ref) | 0x0 | 0x100fdd00 
D20Query | DK_QUE_Critter_Is_AIControlled | 0x0 | 0x0 | 0x100ec6b0 (UNQ) 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Pack | 0x0 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x0 | 0x0 | 0x100efb20 
D20Signal | DK_SIG_Critter_Killed | 0x0 | 0x0 | 0x100ec700 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
D20Signal | DK_SIG_Remove_AI_Controlled | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0xbe | 0x0 | 0x100e8680 


## AOO

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100f8af0 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_AOOWillTake | 0x0 | 0x0 | 0x100f8a10 (UNQ) 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100f8af0 
D20Signal | DK_SIG_AOOPerformed | 0x0 | 0x0 | 0x100f8a70 (UNQ) 


## Acrobatic

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Acrobatic (Cond Ref) | 0x0 | 0x100ecf30 
SkillLevel | DK_SKILL_Sleight_of_Hand | 0x2 | 0x0 | 0x100faec0 
SkillLevel | DK_SKILL_Tumble | 0x2 | 0x0 | 0x100faec0 


## Afraid

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Remove Fear (Cond Ref) | 0x0 | 0x100e9a70 
BeginRound | &mdash; | 0xe | 0x1 | 0x100ec9b0 
D20Signal | DK_SIG_Spell_End | 0xe | sp-Fear (Cond Ref) | 0x100e9680 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
D20Query | DK_QUE_Critter_Is_Afraid | 0x0 | 0x0 | 0x100c7180 
D20Signal | DK_SIG_Pack | 0x0 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x0 | 0x0 | 0x100efb20 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0x34 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x74 | 0x0 | 0x100edf10 


## Aid Another

Arguments: 8

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1ce87e0 | 0x0 | 0x0096812b 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x00959699 (UNQ) 


## Alertness

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Alertness (Cond Ref) | 0x0 | 0x100ecf30 
SkillLevel | DK_SKILL_Listen | 0x2 | 0x0 | 0x100faec0 
SkillLevel | DK_SKILL_Spot | 0x2 | 0x0 | 0x100faec0 


## Amulet of Mighty Fists

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x10104990 (UNQ) 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x10104a20 (UNQ) 


## Amulet of Natural Armor

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
GetAC | &mdash; | 0x0 | 0x0 | 0x10104ab0 (UNQ) 


## Animal Companion

Arguments: 5

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100fca90 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100fc170 (UNQ) 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100fc150 (UNQ) 
D20ActionCheck | DK_D20A_CLASS_ABILITY_SA | 0x0 | 0x0 | 0x100fc2b0 (UNQ) 
D20ActionPerform | DK_D20A_CLASS_ABILITY_SA | 0x0 | 0x0 | 0x100fd4f0 (UNQ) 
D20Signal | DK_SIG_Pack | 0x0 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x0 | 0x0 | 0x100efb20 


## Animal Companion Animal

Arguments: 6

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100fc7c0 (UNQ) 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100fc7f0 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100fc860 (UNQ) 
GetBonusAttacks | &mdash; | 0x0 | 0x0 | 0x100fc8b0 (UNQ) 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | 0x100fc8f0 (UNQ) 
AbilityScoreLevel | DK_STAT_STRENGTH | 0x0 | 0x0 | 0x100fc980 
AbilityScoreLevel | DK_STAT_DEXTERITY | 0x0 | 0x0 | 0x100fc980 
ReflexThrow | &mdash; | 0x0 | 0x0 | 0x100fc9d0 (UNQ) 
D20Signal | DK_SIG_Pack | 0x1 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x1 | 0x0 | 0x100efb20 
D20Query | DK_QUE_ExperienceExempt | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Cannot_Loot | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Cannot_Wield_Items | 0x0 | 0x0 | 0x100c7180 


## Animal Domain

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Animal Domain (Cond Ref) | 0x0 | 0x100ecf30 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x1004bde0 (UNQ) 
D20ActionPerform | DK_D20A_ACTIVATE_DEVICE_SPELL | 0x0 | 0x0 | 0x1004be80 (UNQ) 


## Armor Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Armor_Get_AC_Bonus | 0x0 | 0x0 | 0x100fff20 
D20Query | DK_QUE_Armor_Get_Max_DEX_Bonus | 0x0 | 0x0 | 0x100fff90 
D20Query | DK_QUE_Armor_Get_Max_Speed | 0x0 | 0x0 | 0x100fffd0 
GetAC | &mdash; | 0x0 | 0x0 | 0x101001d0 (UNQ) 
GetAC | &mdash; | 0x0 | 0x0 | 0x10100720 (UNQ) 
GetMoveSpeed | &mdash; | 0x0 | 0x0 | 0x10100130 (UNQ) 
SkillLevel | DK_SKILL_Balance | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Climb | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Escape_Artist | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Hide | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Jump | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Move_Silently | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Sleight_of_Hand | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Tumble | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Open_Lock | 0x0 | 0x0 | 0x10100650 
SkillLevel | DK_SKILL_Survival | 0x0 | 0x0 | 0x10100650 


## Armor Enhancement Bonus

Arguments: 5

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Armor_Get_AC_Bonus | 0x0 | 0x0 | 0x100fff20 
GetAC | &mdash; | 0x0 | 0x0 | 0x10100250 (UNQ) 
SkillLevel | DK_SKILL_Balance | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Climb | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Escape_Artist | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Hide | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Jump | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Move_Silently | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Sleight_of_Hand | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Tumble | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Open_Lock | 0x0 | 0x0 | 0x10100500 
SkillLevel | DK_SKILL_Survival | 0x0 | 0x0 | 0x10100500 
AbilityCheckModifier | 0x1 | 0x0 | 0x0 | 0x10100500 
AbilityCheckModifier | 0x2 | 0x0 | 0x0 | 0x10100500 
D20Query | DK_QUE_Masterwork | 0x0 | 0x0 | 0x10102760 
D20Query | DK_QUE_Item_Has_Enhancement_Bonus | 0x0 | 0x0 | 0x100ff6f0 
D20Signal | DK_SIG_Item_Remove_Enhancement | 0x0 | 0x0 | 0x100ff690 


## Armor Masterwork

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SkillLevel | DK_SKILL_Balance | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Climb | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Escape_Artist | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Hide | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Jump | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Move_Silently | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Sleight_of_Hand | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Tumble | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Open_Lock | 0x0 | 0x0 | 0x10100500 
SkillLevel | DK_SKILL_Survival | 0x0 | 0x0 | 0x10100500 
AbilityCheckModifier | 0x1 | 0x0 | 0x0 | 0x10100500 
AbilityCheckModifier | 0x2 | 0x0 | 0x0 | 0x10100500 
D20Query | DK_QUE_Masterwork | 0x0 | 0x0 | 0x10102760 


## Armor Shadow

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SkillLevel | DK_SKILL_Hide | 0x0 | 0x0 | 0x10102370 


## Armor Silent Moves

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SkillLevel | DK_SKILL_Move_Silently | 0x0 | 0x0 | 0x10102370 


## Armor Spell Resistance

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddFromD20StatusInit | &mdash; | 0x0 | 0x0 | 0x100ed460 
SpellResistanceMod | &mdash; | 0x13b8 | 0x0 | 0x100ed4c0 
D20Query | DK_QUE_Critter_Has_Spell_Resistance | 0x0 | 0x0 | 0x100ed480 
Tooltip | &mdash; | 0x13b8 | 0x0 | 0x100ed500 


## Attribute Enhancement Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
AbilityScoreLevel | &mdash; | 0x0 | 0x0 | 0x101011f0 (UNQ) 


## Augment Summoning Enhancement

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Augment Summoning Enhancement (Cond Ref) | 0x0 | 0x100ecf30 
AbilityScoreLevel | DK_STAT_STRENGTH | 0x0 | 0x0 | 0x100eb9b0 
AbilityScoreLevel | DK_STAT_CONSTITUTION | 0x0 | 0x0 | 0x100eb9b0 


## Aura of Courage

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Aura of Courage (Cond Ref) | 0x0 | 0x100ecf30 
ImmunityTrigger | DK_IMMUNITY_13 | 0xd | 0x0 | 0x100ed5a0 
SpellImmunityCheck | &mdash; | 0x0 | 0x238 | 0x100ed650 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100f9dc0 (UNQ) 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100ed030 


## Autoend_Turn

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Autoend_Turn (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
D20Query | DK_QUE_Autoend_Turn | 0x0 | 0x0 | 0x100ed0e0 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100fcdf0 (UNQ) 


## Barbarian

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Barbarian (Cond Ref) | 0x0 | 0x100ecf30 
ToHitBonusBase | &mdash; | 0x7 | 0x0 | 0x100fdf90 
SaveThrowLevel | DK_SAVE_FORTITUDE | 0x7 | 0x0 | 0x100fe070 
SaveThrowLevel | DK_SAVE_REFLEX | 0x7 | 0x0 | 0x100fe0c0 
SaveThrowLevel | DK_SAVE_WILL | 0x7 | 0x0 | 0x100fe0c0 
GetAC | &mdash; | 0x7 | 0x0 | 0x100feac0 
GetAC | 0x8 | 0x7 | 0x0 | 0x100feb30 
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100feba0 (UNQ) 


## Barbarian_Fatigued

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAddPre | &mdash; | Barbarian_Fatigued (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x1028c6fc | 0x100ed360 
ConditionAddFromD20StatusInit | &mdash; | 0x1 | 0x1028c6fc | 0x100ed360 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100eac40 (UNQ) 
AbilityScoreLevel | DK_STAT_STRENGTH | 0x0 | 0x0 | 0x100eac80 
AbilityScoreLevel | DK_STAT_DEXTERITY | 0x0 | 0x0 | 0x100eac80 
Tooltip | &mdash; | 0x13b6 | 0x0 | 0x100ed150 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100eadf0 (UNQ) 
D20Query | DK_QUE_Barbarian_Fatigued | 0x0 | 0x0 | 0x100c7180 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
ConditionRemove | &mdash; | 0x1 | 0x0 | 0x100ed3a0 
ConditionRemove2 | &mdash; | 0x0 | 0x0 | 0x100eae60 (UNQ) 
EffectTooltip | &mdash; | 0x92 | 0x0 | 0x100edf10 


## Barbarian_Rage

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Barbarian_Rage (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100f9540 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100f9540 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100f95b0 (UNQ) 
D20ActionPerform | DK_D20A_BARBARIAN_RAGE | 0x0 | 0x0 | 0x100f9760 (UNQ) 
D20ActionCheck | DK_D20A_BARBARIAN_RAGE | 0x0 | 0x0 | 0x100f96b0 (UNQ) 


## Barbarian_Raged

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Barbarian_Raged (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Unconscious (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAddPre | &mdash; | Dead (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100eab60 (UNQ) 
ConditionAdd | &mdash; | 0x1 | 0x1028c724 | 0x100ed360 
ConditionAddFromD20StatusInit | &mdash; | 0x1 | 0x1028c724 | 0x100ed360 
AbilityScoreLevel | DK_STAT_STRENGTH | 0x0 | 0x0 | 0x100eabb0 
AbilityScoreLevel | DK_STAT_CONSTITUTION | 0x0 | 0x0 | 0x100eabb0 
SaveThrowLevel | DK_SAVE_WILL | 0x0 | 0x0 | 0x100eabe0 (UNQ) 
GetAC | &mdash; | 0x0 | 0x0 | 0x100eac10 (UNQ) 
Tooltip | &mdash; | 0x13b5 | 0x0 | 0x100ed150 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ead40 (UNQ) 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Barbarian_Raged | 0x0 | 0x0 | 0x100c7180 
ConditionRemove2 | &mdash; | 0x1 | 0x0 | 0x100eacb0 (UNQ) 
ConditionRemove | &mdash; | 0x1 | 0x0 | 0x100ed3a0 
EffectTooltip | &mdash; | 0x0 | 0x0 | 0x100edf10 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | 0x100eace0 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 


## Bard

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Bard (Cond Ref) | 0x0 | 0x100ecf30 
ToHitBonusBase | &mdash; | 0x8 | 0x0 | 0x100fdfd0 
SaveThrowLevel | DK_SAVE_FORTITUDE | 0x8 | 0x0 | 0x100fe0c0 
SaveThrowLevel | DK_SAVE_REFLEX | 0x8 | 0x0 | 0x100fe070 
SaveThrowLevel | DK_SAVE_WILL | 0x8 | 0x0 | 0x100fe070 


## Bardic Instrument

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_BardicInstrument | 0x0 | 0x0 | 0x100ed0e0 


## Bardic Music

Arguments: 6

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Bardic Music (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100fe180 
NewDay | DK_NEWDAY_REST | 0x1 | 0x0 | 0x100fe180 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100fe220 (UNQ) 
D20ActionCheck | DK_D20A_BARDIC_MUSIC | 0x0 | 0x0 | 0x100ed250 
D20ActionCheck | DK_D20A_BARDIC_MUSIC | 0x0 | 0x0 | 0x100fe470 (UNQ) 
D20ActionOnActionFrame | DK_D20A_BARDIC_MUSIC | 0x0 | 0x0 | 0x100fe570 (UNQ) 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100fe820 (UNQ) 
D20Signal | DK_SIG_Sequence | 0x0 | 0x0 | 0x100fe9b0 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 


## Blindness

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAddPre | &mdash; | Blindness (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | sp-Remove Blindness (Cond Ref) | 0x0 | 0x100ec220 (UNQ) 
ImmunityTrigger | DK_IMMUNITY_12 | 0xc | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Is_Blinded | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed290 
SkillLevel | &mdash; | 0x0 | 0x4 | 0x100efcf0 
SkillLevel | &mdash; | 0x1 | 0x4 | 0x100efcf0 
GetMoveSpeed | &mdash; | 0x0 | 0x0 | 0x100efd60 
GetAttackerConcealmentMissChance | &mdash; | 0x32 | 0xbd | 0x100efda0 
ToHitBonusFromDefenderCondition | &mdash; | 0x2 | 0x0 | 0x100efca0 
GetAC | &mdash; | 0xbd | 0x0 | 0x100ed2f0 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0x4c | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x5d | 0x0 | 0x100edf10 


## Boots of speed

Arguments: 5

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x10101eb0 (UNQ) 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x10101ee0 (UNQ) 
D20ActionCheck | DK_D20A_ACTIVATE_DEVICE_FREE | 0x0 | 0x0 | 0x10101f90 (UNQ) 
D20ActionPerform | DK_D20A_ACTIVATE_DEVICE_FREE | 0x0 | 0x0 | 0x10102000 (UNQ) 
BeginRound | &mdash; | 0x0 | 0x0 | 0x101020a0 (UNQ) 
SaveThrowLevel | &mdash; | 0x1 | 0x0 | 0x10102140 (UNQ) 
GetBonusAttacks | &mdash; | 0x0 | 0x0 | 0x10102190 (UNQ) 
GetAC | &mdash; | 0x0 | 0x0 | 0x101021c0 (UNQ) 
ToHitBonus2 | &mdash; | 0x1 | 0x0 | 0x10102200 (UNQ) 
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | 0x10102240 (UNQ) 
GetMoveSpeed | &mdash; | 0x0 | 0x0 | 0x10102280 (UNQ) 
Tooltip | &mdash; | 0x43 | 0x0 | 0x101022f0 (UNQ) 


## Bracers of Archery

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x10104bf0 (UNQ) 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x10104b30 (UNQ) 


## Brawl Opponent

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100ec1e0 (UNQ) 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | 0x100ec170 
D20Signal | DK_SIG_EndTurn | 0x0 | 0x0 | 0x100ec1c0 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100ed030 


## Brawl Player

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Signal | DK_SIG_Broadcast_Action | 0x0 | 0x0 | 0x100ec140 (UNQ) 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | 0x100ec170 
D20Signal | DK_SIG_EndTurn | 0x0 | 0x0 | 0x100ec1c0 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100ec1b0 (UNQ) 


## Brawl Spectator

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_EnterCombat | 0x0 | 0x0 | 0x100ecf10 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100ed030 


## Brew Potion

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100fb570 (UNQ) 


## Buckler

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x10104da0 (UNQ) 
GetAC | &mdash; | 0x0 | 0x0 | 0x10104ee0 (UNQ) 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed130 
BucklerAcPenalty | &mdash; | 0x0 | 0x0 | 0x10104e40 (UNQ) 
D20Query | DK_QUE_Armor_Get_AC_Bonus | 0x0 | 0x0 | 0x100fff20 
D20Query | DK_QUE_Armor_Get_Max_DEX_Bonus | 0x0 | 0x0 | 0x100fff90 
D20Query | DK_QUE_Armor_Get_Max_Speed | 0x0 | 0x0 | 0x100fffd0 
SkillLevel | DK_SKILL_Balance | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Climb | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Escape_Artist | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Hide | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Jump | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Move_Silently | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Sleight_of_Hand | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Tumble | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Open_Lock | 0x0 | 0x0 | 0x10100650 
SkillLevel | DK_SKILL_Survival | 0x0 | 0x0 | 0x10100650 
AbilityCheckModifier | 0x1 | 0x0 | 0x0 | 0x10100650 
AbilityCheckModifier | 0x2 | 0x0 | 0x0 | 0x10100650 


## Call Familiar

Arguments: 5

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100fca90 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100fcad0 (UNQ) 
D20ActionCheck | DK_D20A_CLASS_ABILITY_SA | 0x0 | 0x0 | 0x100fcbf0 (UNQ) 
D20ActionPerform | DK_D20A_CLASS_ABILITY_SA | 0x0 | 0x0 | 0x100fd620 (UNQ) 
D20Signal | DK_SIG_Pack | 0x0 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x0 | 0x0 | 0x100efb20 


## Cast_Defensively

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Cast_Defensively (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ed110 
D20Query | DK_QUE_ActionTriggersAOO | 0x0 | 0x0 | 0x100f8be0 (UNQ) 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100f8c20 (UNQ) 
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | 0x100f8cc0 (UNQ) 
D20Signal | DK_SIG_SetCastDefensively | 0x0 | 0x0 | 0x100f8d60 (UNQ) 


## Chaos Domain

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Chaos Domain (Cond Ref) | 0x0 | 0x100ecf30 
BaseCasterLevelMod | &mdash; | 0x2 | 0x1 | 0x1004b3f0 


## Charging

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed030 
ConditionAddPre | &mdash; | Charging (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
GetAC | &mdash; | 0x0 | 0x0 | 0x100e9d80 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100e9d30 (UNQ) 


## Charisma Competence Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SkillLevel | DK_SKILL_Bluff | 0x0 | 0x0 | 0x10104880 
SkillLevel | DK_SKILL_Diplomacy | 0x0 | 0x0 | 0x10104880 
SkillLevel | DK_SKILL_Gather_Information | 0x0 | 0x0 | 0x10104880 
SkillLevel | DK_SKILL_Intimidate | 0x0 | 0x0 | 0x10104880 
SkillLevel | DK_SKILL_Use_Magic_Device | 0x0 | 0x0 | 0x10104880 


## Charmed

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Signal | DK_SIG_Spell_End | 0x19 | sp-Charm Person (Cond Ref) | 0x100e9680 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
D20Query | DK_QUE_Critter_Is_Charmed | 0x0 | 0x0 | 0x100e8560 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0x49 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x62 | 0x0 | 0x100edf10 


## Cleave

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Cleave (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Great_Cleave (Cond Ref) | 0x0 | 0x100ecfa0 
D20Signal | DK_SIG_Dropped_Enemy | 0x0 | 0x0 | 0x100f86b0 (UNQ) 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed110 


## Cleric

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Cleric (Cond Ref) | 0x0 | 0x100ecf30 
ToHitBonusBase | &mdash; | 0x9 | 0x0 | 0x100fdfd0 
SaveThrowLevel | DK_SAVE_FORTITUDE | 0x9 | 0x0 | 0x100fe070 
SaveThrowLevel | DK_SAVE_REFLEX | 0x9 | 0x0 | 0x100fe0c0 
SaveThrowLevel | DK_SAVE_WILL | 0x9 | 0x0 | 0x100fe070 


## Combat_Casting

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Combat_Casting (Cond Ref) | 0x0 | 0x100ecf30 
SkillLevel | DK_SKILL_Concentration | 0x4 | 0x9b | 0x100ed220 
SkillLevel | DK_SKILL_Concentration | 0x0 | 0x0 | 0x100ed030 


## Commanded

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Commanded (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Cowering (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAddPre | &mdash; | Turned (Cond Ref) | 0x0 | 0x100ecfa0 
Tooltip | &mdash; | 0x57 | 0x0 | 0x100ed150 
D20Query | DK_QUE_Commanded | 0x0 | 0x0 | 0x100c7180 
ConditionAdd | &mdash; | 0x0 | 0x10273544 | 0x100ed360 
ConditionAddFromD20StatusInit | &mdash; | 0x0 | 0x10273544 | 0x100ed360 
ConditionRemove | &mdash; | 0x0 | 0x0 | 0x100ed3a0 
ConditionRemove2 | &mdash; | 0x0 | 0x1027352c | 0x100ed360 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 


## Competence

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Competence (Cond Ref) | 0x0 | 0x100ea7d0 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed290 
SkillLevel | &mdash; | 0x2 | 0xc1 | 0x100ed220 
Tooltip | &mdash; | 0x53 | 0x0 | 0x100ed150 
ConditionAdd | &mdash; | 0x1 | 0x1028c79c | 0x100ed360 
ConditionAddFromD20StatusInit | &mdash; | 0x1 | 0x1028c79c | 0x100ed360 
ConditionRemove | &mdash; | 0x1 | 0x0 | 0x100ed3a0 
EffectTooltip | &mdash; | 0x4 | 0x0 | 0x100edf10 


## Composite Bow

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x10104700 (UNQ) 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x101047c0 (UNQ) 


## Countersong

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Countersong (Cond Ref) | 0x0 | 0x100ea7d0 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed290 
D20Signal | DK_SIG_Bardic_Music_Completed | 0x0 | 0x0 | 0x100ed030 
CountersongSaveThrow | &mdash; | 0x0 | 0x0 | 0x100ea760 (UNQ) 
Tooltip | &mdash; | 0x13b3 | 0x0 | 0x100ea6e0 
EffectTooltip | &mdash; | 0x4e | 0x0 | 0x100edf10 


## Couraged_Aura

Arguments: 5

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Couraged_Aura (Cond Ref) | 0x0 | 0x100eb020 (UNQ) 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100eb0a0 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
BeginRound | &mdash; | 0x4 | 0x0 | 0x100ed290 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | 0x100eb100 (UNQ) 
EffectTooltip | &mdash; | 0x1 | 0x0 | 0x100edf10 
D20Signal | DK_SIG_Pack | 0x0 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x0 | 0x0 | 0x100efb20 


## Cowering

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Cowering (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Turned (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAddPre | &mdash; | Commanded (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAdd | &mdash; | 0xa | 0x0 | 0x100ed110 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed290 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100ed030 
D20Query | DK_QUE_SneakAttack | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
GetAC | &mdash; | 0xbb | 0x0 | 0x100ed2f0 
GetAC | &mdash; | 4294967294 | 0xbb | 0x100ed330 (UNQ) 
Tooltip | &mdash; | 0x56 | 0x0 | 0x100ed150 
D20Query | DK_QUE_Rebuked | 0x0 | 0x0 | 0x100c7180 
ConditionAdd | &mdash; | 0x1 | 0x10273514 | 0x100ed360 
ConditionAddFromD20StatusInit | &mdash; | 0x1 | 0x10273514 | 0x100ed360 
ConditionRemove | &mdash; | 0x1 | 0x0 | 0x100ed3a0 
ConditionRemove2 | &mdash; | 0x1 | 0x102734fc | 0x100ed360 
ConditionRemove2 | &mdash; | 0x3 | 0x0 | 0x1004beb0 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 


## Craft Magic Arms and Armor

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100fb8e0 (UNQ) 


## Craft Rod

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100fb7c0 (UNQ) 


## Craft Wand

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100fb730 (UNQ) 


## Craft Wand Level Set

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1ce7fd8 | 0x0 | 0x0096812b 
D20Query | &mdash; | 0x1ce7fd8 | 0x0 | 0x00965e0d 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x0096525a (UNQ) 


## Craft Wonderous Item

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100fb850 (UNQ) 


## Crossbow

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x10100790 (UNQ) 


## Cursed

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Remove Curse (Cond Ref) | 0x0 | 0x100e9a70 
BeginRound | &mdash; | 0xd | 0x1 | 0x100ec9b0 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
D20Query | DK_QUE_Critter_Is_Cursed | 0x0 | 0x0 | 0x100c7180 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0x33 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x6a | 0x0 | 0x100edf10 


## Dagger of Venom

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddFromD20StatusInit | &mdash; | 0x0 | 0x0 | 0x10101820 (UNQ) 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
ConditionRemove | &mdash; | 0x0 | 0x0 | 0x100f7790 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x10101960 (UNQ) 
D20ActionPerform | DK_D20A_ACTIVATE_DEVICE_STANDARD | 0x0 | 0x0 | 0x101018f0 (UNQ) 
DealingDamage2 | &mdash; | 0x0 | 0x0 | 0x10101840 (UNQ) 
DealingDamage | &mdash; | 0x4 | 0x0 | 0x100edfb0 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x10101a20 (UNQ) 


## Damage Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100ffe90 
DealingDamage | &mdash; | 0x4 | 0x0 | 0x100edfb0 


## Damage_Ability_Loss

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAddPre | &mdash; | Damage_Ability_Loss (Cond Ref) | 0x0 | 0x100ea1f0 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ea3b0 
AbilityScoreLevel | &mdash; | 0x0 | 0x0 | 0x100ea270 
TYPE_59 | &mdash; | 0x0 | 0x0 | 0x100ea2d0 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100ea450 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ea4b0 
EffectTooltip | &mdash; | 0x90 | 0x0 | 0x100ec7e0 


## Damaged

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed030 
ConditionAddPre | &mdash; | Damaged (Cond Ref) | 0x0 | 0x100ecfe0 
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | 0x100e9c70 (UNQ) 
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | 0x100ed030 
D20Signal | DK_SIG_Combat_Critter_Moved | 0x0 | 0x0 | 0x100ed030 


## Dead

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Dead (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
D20Query | DK_QUE_Dead | 0x0 | 0x0 | 0x100c7180 
D20Signal | DK_SIG_Resurrection | 0x0 | 0x0 | 0x100ed030 


## Deal_Normal_Damage

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Deal_Normal_Damage (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100f8f70 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100f9040 (UNQ) 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100f90c0 (UNQ) 
D20Signal | DK_SIG_DealNormalDamage | 0x0 | 0x0 | 0x100f9120 (UNQ) 


## Deal_Subdual_Damage

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Deal_Subdual_Damage (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100f8da0 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100f8e70 (UNQ) 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100f8ed0 (UNQ) 
D20Signal | DK_SIG_DealNormalDamage | 0x0 | 0x0 | 0x100f8f40 (UNQ) 


## Death Domain

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Death Domain (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
NewDay | DK_NEWDAY_REST | 0x1 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x1004b620 (UNQ) 
D20ActionCheck | DK_D20A_DEATH_TOUCH | 0x0 | 0x0 | 0x100ed250 
D20ActionOnActionFrame | DK_D20A_DEATH_TOUCH | 0x0 | 0x0 | 0x1004b4b0 (UNQ) 


## Defensive Roll

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Defensive Roll (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100fab50 (UNQ) 
NewDay | DK_NEWDAY_REST | 0x1 | 0x0 | 0x100ed110 


## Deflect_Arrows

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Deflect_Arrows (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
BeginRound | &mdash; | 0x1 | 0x0 | 0x100ed110 
DeflectArrows | &mdash; | 0x0 | 0x0 | 0x100fa2f0 (UNQ) 


## Deflection Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
GetAC | &mdash; | 0x0 | 0x0 | 0x101002e0 (UNQ) 


## Destruction Domain

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Destruction Domain (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
NewDay | &mdash; | 0x1 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x1004b690 (UNQ) 
DestructionDomain | 0x142 | 0x0 | 0x0 | 0x1004b700 (UNQ) 


## Destruction Domain Smite

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Destruction Domain Smite (Cond Ref) | 0x0 | 0x100ecf30 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x1004b750 (UNQ) 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x1004b780 (UNQ) 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100ed030 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed030 
ConditionAdd | &mdash; | 0x0 | 0x1027345c | 0x100ed360 
ConditionAddFromD20StatusInit | &mdash; | 0x0 | 0x1027345c | 0x100ed360 
ConditionRemove | &mdash; | 0x0 | 0x0 | 0x100ed3a0 


## Detect Evil

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Detect Evil (Cond Ref) | 0x0 | 0x100ecf30 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100faa00 (UNQ) 
D20ActionOnActionFrame | DK_D20A_DETECT_EVIL | 0x0 | 0x0 | 0x100faa90 (UNQ) 


## Detected Evil

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Detected Evil (Cond Ref) | 0x0 | 0x100ecfe0 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed290 
ConditionAdd | &mdash; | 0x1 | 0x1028c660 | 0x100ed360 
ConditionAddFromD20StatusInit | &mdash; | 0x1 | 0x1028c660 | 0x100ed360 
ConditionRemove | &mdash; | 0x1 | 0x0 | 0x100ed3a0 


## Detecting Evil

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Detecting Evil (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x3 | 0x0 | 0x100ed110 
D20Query | DK_QUE_Critter_Can_Detect_Evil | 0x0 | 0x0 | 0x100c7180 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed290 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100eb530 (UNQ) 
D20Signal | DK_SIG_Concentration_Broken | 0x0 | 0x0 | 0x100ed030 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
ConditionAdd | &mdash; | 0x1 | 0x1028c68c | 0x100ed360 
ConditionAddFromD20StatusInit | &mdash; | 0x1 | 0x1028c68c | 0x100ed360 
ConditionRemove | &mdash; | 0x1 | 0x0 | 0x100ed3a0 
EffectTooltip | &mdash; | 0x15 | 0x0 | 0x100edf10 


## Disable AoO

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x00967776 (UNQ) 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x0095ca8d (UNQ) 
ConditionAddPre | &mdash; | 0x1aa82f8 | 0x0 | 0x0096812b 


## Disabled

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Disabled (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Dying (Cond Ref) | 0x0 | 0x100ecfa0 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed080 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | 0x100e8230 (UNQ) 
D20Signal | DK_SIG_Sequence | 0x0 | 0x0 | 0x100e8340 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0x27 | 0x0 | 0x100ed150 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
EffectTooltip | &mdash; | 0xaa | 0x0 | 0x100edf10 


## Disarm

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1aa6398 | 0x0 | 0x0096812b 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x0095dacd (UNQ) 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | 0x0094b0ad (UNQ) 
D20Query | DK_QUE_ActionTriggersAOO | 0x1 | 0x1 | 0x00968cb6 (UNQ) 
D20Query | &mdash; | 0x0 | 0x0 | 0x0096a13d (UNQ) 


## Disarmed

Arguments: 8

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1aa6b70 | 0x0 | 0x0096812b 
D20Query | &mdash; | 0x0 | 0x0 | 0x0094c205 (UNQ) 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x00942011 (UNQ) 
D20Signal | &mdash; | 0x0 | 0x0 | 0x0096e9c7 (UNQ) 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x0095810e (UNQ) 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x00966934 (UNQ) 


## Diseased

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Remove Disease (Cond Ref) | 0x0 | 0x100e9a70 
BeginRound | &mdash; | 0xf | 0x1 | 0x100ec9b0 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
D20Query | DK_QUE_Critter_Is_Diseased | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Is_Diseased | 0x0 | 0x0 | 0x10262530 
Tooltip | &mdash; | 0x35 | 0x0 | 0x100ed150 
AbilityScoreLevel | DK_STAT_STRENGTH | 0x35 | 0x0 | 0x100e92e0 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
EffectTooltip | &mdash; | 0x6e | 0x0 | 0x100ec770 


## Dismiss

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100e95c0 (UNQ) 
D20Signal | DK_SIG_Spell_End | 0x1c | 0x0 | 0x100e9680 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
D20Query | DK_QUE_Critter_Can_Dismiss_Spells | 0x0 | 0x0 | 0x100c93d0 


## Divine Grace

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Divine Grace (Cond Ref) | 0x0 | 0x100ecf30 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | 0x100f9ba0 (UNQ) 


## Divine Might

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1aa3488 | 0x0 | 0x0096812b 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x00961f2e (UNQ) 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x00968ee1 (UNQ) 


## Divine Might Bonus

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1aa3c60 | 0x0 | 0x0096812b 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x00952b64 (UNQ) 
BeginRound | &mdash; | 0x0 | 0x0 | 0x009653ef 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x009653ef 
EffectTooltip | &mdash; | 0x51 | 0x0 | 0x0095d1bd (UNQ) 


## Divine_Health

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Divine_Health (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | 0x0 | 0x0 | 0x100fa880 (UNQ) 


## Dodge

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Dodge (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100f7c90 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100f7c90 
GetAC | &mdash; | 0x0 | 0x0 | 0x100f7cd0 (UNQ) 


## Dominate

Arguments: 5

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_12 | 0xc | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | Dominate (Cond Ref) | 0x0 | 0x100fdd00 
D20Query | DK_QUE_Critter_Is_Charmed | 0x0 | 0x0 | 0x100ec590 (UNQ) 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ec5e0 (UNQ) 
D20Signal | DK_SIG_Pack | 0x1 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x1 | 0x0 | 0x100efb20 
D20Signal | DK_SIG_Critter_Killed | 0x0 | 0x0 | 0x100ec630 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0xbd | 0x0 | 0x100e8680 


## Druid

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Druid (Cond Ref) | 0x0 | 0x100ecf30 
ToHitBonusBase | &mdash; | 0xa | 0x0 | 0x100fdfd0 
SaveThrowLevel | DK_SAVE_FORTITUDE | 0xa | 0x0 | 0x100fe070 
SaveThrowLevel | DK_SAVE_REFLEX | 0xa | 0x0 | 0x100fe0c0 
SaveThrowLevel | DK_SAVE_WILL | 0xa | 0x0 | 0x100fe070 


## Dwarf

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Dwarf (Cond Ref) | 0x0 | 0x100ecf30 
AbilityScoreLevel | DK_STAT_CONSTITUTION | 0x2 | 0x0 | 0x100fd850 
AbilityScoreLevel | DK_STAT_CHARISMA | 4294967294 | 0x0 | 0x100fd850 
StatBaseGet | DK_STAT_CONSTITUTION | 0x2 | 0x0 | 0x100fd850 
StatBaseGet | DK_STAT_CHARISMA | 4294967294 | 0x0 | 0x100fd850 
SaveThrowLevel | DK_SAVE_FORTITUDE | 0x0 | 0x0 | 0x100fd900 (UNQ) 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | 0x100fda70 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100fd930 (UNQ) 
GetAC | &mdash; | 0x0 | 0x0 | 0x100fd9a0 
SkillLevel | DK_SKILL_Appraise | 0x2 | 0x0 | 0x100fda20 (UNQ) 
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | 0x100fdca0 
GetMoveSpeed | &mdash; | 0x14 | 0x8b | 0x100efec0 (UNQ) 
AbilityCheckModifier | &mdash; | 0x0 | 0x0 | 0x100f78d0 
D20Query | DK_QUE_FavoredClass | 0xb | 0x0 | 0x100fdd00 


## Dying

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Dying (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Disabled (Cond Ref) | 0x0 | 0x100ecf30 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
Initiative | &mdash; | 0x0 | 0x0 | 0x100ec920 (UNQ) 
AbilityScoreLevel | DK_STAT_DEXTERITY | 0x0 | 0x0 | 0x100e7f80 
D20Query | DK_QUE_Helpless | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_SneakAttack | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_CoupDeGrace | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Unconscious | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | 0x100e80e0 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
D20Signal | DK_SIG_HealSkill | 0x0 | 0x0 | 0x100e81a0 (UNQ) 
Tooltip | &mdash; | 0x1b | 0x0 | 0x100ed150 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100e8010 
EffectTooltip | &mdash; | 0xa9 | 0x0 | 0x100edf10 


## Elemental Gem

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x10103b90 (UNQ) 
D20ActionPerform | DK_D20A_ACTIVATE_DEVICE_SPELL | 0x0 | 0x0 | 0x10103f40 (UNQ) 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x10103fd0 (UNQ) 
D20Query | DK_QUE_Elemental_Gem_State | 0x0 | 0x0 | 0x10104020 (UNQ) 
D20ActionCheck | DK_D20A_ACTIVATE_DEVICE_FREE | 0x0 | 0x0 | 0x10104080 (UNQ) 
D20ActionPerform | DK_D20A_ACTIVATE_DEVICE_FREE | 0x0 | 0x0 | 0x101040d0 (UNQ) 


## Elemental Resistance

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x101015d0 (UNQ) 


## Elemental Resistance per round

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddFromD20StatusInit | &mdash; | 0x0 | 0x0 | 0x10101c90 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
BeginRound | &mdash; | 0x0 | 0x0 | 0x10101c90 
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x10101cc0 (UNQ) 


## Elf

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Elf (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | sp-Sleep (Cond Ref) | 0x0 | 0x100fdaa0 
AbilityScoreLevel | DK_STAT_DEXTERITY | 0x2 | 0x0 | 0x100fd850 
AbilityScoreLevel | DK_STAT_CONSTITUTION | 4294967294 | 0x0 | 0x100fd850 
StatBaseGet | DK_STAT_DEXTERITY | 0x2 | 0x0 | 0x100fd850 
StatBaseGet | DK_STAT_CONSTITUTION | 4294967294 | 0x0 | 0x100fd850 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | 0x100fdaf0 
SkillLevel | DK_SKILL_Listen | 0x2 | 0x0 | 0x100fd9f0 
SkillLevel | DK_SKILL_Search | 0x2 | 0x0 | 0x100fd9f0 
SkillLevel | DK_SKILL_Spot | 0x2 | 0x0 | 0x100fd9f0 
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | 0x100fdcd0 
D20Query | DK_QUE_FavoredClass | 0x11 | 0x0 | 0x100fdd00 


## Elixer Timed Skill Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x0 | 0x0 | 0x100ec270 (UNQ) 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ec3a0 (UNQ) 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ec330 (UNQ) 
SkillLevel | &mdash; | 0x143 | 0x0 | 0x100ec2d0 (UNQ) 
Tooltip | &mdash; | 0x0 | 0x0 | 0x100ec430 (UNQ) 
EffectTooltip | &mdash; | 0x0 | 0x0 | 0x100ec530 (UNQ) 


## Encumbered Heavy

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Critter_Is_Encumbered_Heavy | 0x0 | 0x141 | 0x100eca30 
D20Signal | DK_SIG_Inventory_Update | 0x0 | 0x0 | 0x100ecb20 
D20Signal | DK_SIG_Update_Encumbrance | 0x0 | 0x0 | 0x100ecb20 
MaxDexAcBonus | &mdash; | 0x3 | 0x141 | 0x100eba40 
GetMoveSpeed | &mdash; | 0x0 | 0x141 | 0x100ebaa0 
Tooltip | &mdash; | 0xad | 0x0 | 0x100ed150 
SkillLevel | DK_SKILL_Balance | 0x6 | 0x141 | 0x100eba70 
SkillLevel | DK_SKILL_Climb | 0x6 | 0x141 | 0x100eba70 
SkillLevel | DK_SKILL_Escape_Artist | 0x6 | 0x141 | 0x100eba70 
SkillLevel | DK_SKILL_Hide | 0x6 | 0x141 | 0x100eba70 
SkillLevel | DK_SKILL_Jump | 0x6 | 0x141 | 0x100eba70 
SkillLevel | DK_SKILL_Move_Silently | 0x6 | 0x141 | 0x100eba70 
SkillLevel | DK_SKILL_Sleight_of_Hand | 0x6 | 0x141 | 0x100eba70 
SkillLevel | DK_SKILL_Tumble | 0x6 | 0x141 | 0x100eba70 
EffectTooltip | &mdash; | 0xb2 | 0x0 | 0x100edf10 


## Encumbered Medium

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Critter_Is_Encumbered_Medium | 0x0 | 0x140 | 0x100eca30 
D20Signal | DK_SIG_Inventory_Update | 0x0 | 0x0 | 0x100ecb20 
D20Signal | DK_SIG_Update_Encumbrance | 0x0 | 0x0 | 0x100ecb20 
MaxDexAcBonus | &mdash; | 0x3 | 0x140 | 0x100eba40 
GetMoveSpeed | &mdash; | 0x0 | 0x140 | 0x100ebaa0 
Tooltip | &mdash; | 0xac | 0x0 | 0x100ed150 
SkillLevel | DK_SKILL_Balance | 0x3 | 0x140 | 0x100eba70 
SkillLevel | DK_SKILL_Climb | 0x3 | 0x140 | 0x100eba70 
SkillLevel | DK_SKILL_Escape_Artist | 0x3 | 0x140 | 0x100eba70 
SkillLevel | DK_SKILL_Hide | 0x3 | 0x140 | 0x100eba70 
SkillLevel | DK_SKILL_Jump | 0x3 | 0x140 | 0x100eba70 
SkillLevel | DK_SKILL_Move_Silently | 0x3 | 0x140 | 0x100eba70 
SkillLevel | DK_SKILL_Sleight_of_Hand | 0x3 | 0x140 | 0x100eba70 
SkillLevel | DK_SKILL_Tumble | 0x3 | 0x140 | 0x100eba70 
EffectTooltip | &mdash; | 0xb1 | 0x0 | 0x100edf10 


## Encumbered Overburdened

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Critter_Is_Encumbered_Overburdened | 0x0 | 0x144 | 0x100eca30 
D20Signal | DK_SIG_Inventory_Update | 0x0 | 0x0 | 0x100ecb20 
D20Signal | DK_SIG_Update_Encumbrance | 0x0 | 0x0 | 0x100ecb20 
MaxDexAcBonus | &mdash; | 0x3 | 0x144 | 0x100eba40 
GetMoveSpeed | &mdash; | 0x0 | 0x144 | 0x100ebaa0 
Tooltip | &mdash; | 0xba | 0x0 | 0x100ed150 
SkillLevel | DK_SKILL_Balance | 0x6 | 0x144 | 0x100eba70 
SkillLevel | DK_SKILL_Climb | 0x6 | 0x144 | 0x100eba70 
SkillLevel | DK_SKILL_Escape_Artist | 0x6 | 0x144 | 0x100eba70 
SkillLevel | DK_SKILL_Hide | 0x6 | 0x144 | 0x100eba70 
SkillLevel | DK_SKILL_Jump | 0x6 | 0x144 | 0x100eba70 
SkillLevel | DK_SKILL_Move_Silently | 0x6 | 0x144 | 0x100eba70 
SkillLevel | DK_SKILL_Sleight_of_Hand | 0x6 | 0x144 | 0x100eba70 
SkillLevel | DK_SKILL_Tumble | 0x6 | 0x144 | 0x100eba70 
EffectTooltip | &mdash; | 0xb3 | 0x0 | 0x100edf10 


## Evasion

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Evasion (Cond Ref) | 0x0 | 0x100ecf30 
ReflexThrow | &mdash; | 0x0 | 0x0 | 0x100fa3c0 (UNQ) 
D20Query | DK_QUE_AI_Fireball_OK | 0x0 | 0x0 | 0x100c7180 


## Evil Domain

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Evil Domain (Cond Ref) | 0x0 | 0x100ecf30 
BaseCasterLevelMod | &mdash; | 0x40 | 0x1 | 0x1004b3f0 


## Failed Decipher Script

Arguments: 6

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Failed Decipher Script (Cond Ref) | 0x0 | 0x100ecf30 
D20Query | DK_QUE_FailedDecipherToday | 0x0 | 0x0 | 0x100eb9e0 (UNQ) 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100ed030 
D20Signal | DK_SIG_Pack | 0x0 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x0 | 0x0 | 0x100efb20 


## Failed_Copy_Scroll

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Failed_Copy_Scroll | 0x0 | 0x0 | 0x10102ae0 (UNQ) 


## Fallen_Paladin

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100eb7c0 (UNQ) 
ConditionAddPre | &mdash; | Fallen_Paladin (Cond Ref) | 0x0 | 0x100ecf30 
D20Query | DK_QUE_IsFallenPaladin | 0x0 | 0x0 | 0x100c7180 
D20Signal | DK_SIG_Atone_Fallen_Paladin | 0x0 | 0x0 | 0x100ed030 
EffectTooltip | &mdash; | 0xaf | 0x0 | 0x100edf10 


## Familiar Hp Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
MaxHP | &mdash; | 0x0 | 0x0 | 0x10102a00 (UNQ) 
SkillLevel | DK_SKILL_Listen | 0x2 | 0x0 | 0x10102a70 
SkillLevel | DK_SKILL_Spot | 0x2 | 0x0 | 0x10102a70 


## Familiar Save Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SaveThrowLevel | &mdash; | 0x0 | 0x0 | 0x10102970 (UNQ) 
SkillLevel | DK_SKILL_Listen | 0x2 | 0x0 | 0x10102a70 
SkillLevel | DK_SKILL_Spot | 0x2 | 0x0 | 0x10102a70 


## Familiar Skill Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SkillLevel | &mdash; | 0x0 | 0x0 | 0x101028e0 (UNQ) 
SkillLevel | DK_SKILL_Listen | 0x2 | 0x0 | 0x10102a70 
SkillLevel | DK_SKILL_Spot | 0x2 | 0x0 | 0x10102a70 


## Fascinate

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Fascinate (Cond Ref) | 0x0 | 0x100ea7d0 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ea810 (UNQ) 
ConditionAdd | &mdash; | 0x2 | 0x0 | 0x100ed110 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed290 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
D20Query | DK_QUE_SneakAttack | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Helpless | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Signal | DK_SIG_Action_Recipient | 0x0 | 0x0 | 0x100ed030 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0x51 | 0x0 | 0x100ed150 
D20Signal | DK_SIG_Bardic_Music_Completed | 0x0 | 0x0 | 0x100ed030 
ConditionAdd | &mdash; | 0x1 | 0x1028c7c8 | 0x100ed360 
ConditionAddFromD20StatusInit | &mdash; | 0x1 | 0x1028c7c8 | 0x100ed360 
ConditionRemove | &mdash; | 0x1 | 0x0 | 0x100ed3a0 


## Fast_Movement

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Fast_Movement (Cond Ref) | 0x0 | 0x100ecf30 
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | 0x100fa510 (UNQ) 


## Favored_Enemy

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100fa660 (UNQ) 
ConditionAddPre | &mdash; | Favored_Enemy (Cond Ref) | 0x0 | 0x100ecf30 
SkillLevel | &mdash; | 0x0 | 0x0 | 0x100fa690 (UNQ) 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100fa780 (UNQ) 


## Feat Expertise

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Feat Expertise (Cond Ref) | 0x0 | 0x100ecf30 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed130 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100f7d60 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100f7e20 (UNQ) 
GetAC | &mdash; | 0x0 | 0x0 | 0x100f7e70 (UNQ) 
D20Signal | DK_SIG_Attack_Made | 0x0 | 0x0 | 0x100f7ed0 
D20Signal | DK_SIG_SetExpertise | 0x0 | 0x0 | 0x100f7f00 (UNQ) 


## Feat_Mobility

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Feat_Mobility (Cond Ref) | 0x0 | 0x100ecf30 
GetAC | &mdash; | 0x0 | 0x0 | 0x100fcdb0 (UNQ) 


## Feinting

Arguments: 5

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Feinting (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100eb860 (UNQ) 
GetACBonus2 | &mdash; | 0x0 | 0x0 | 0x100eb880 (UNQ) 
D20Signal | DK_SIG_EndTurn | 0x0 | 0x0 | 0x100eb900 (UNQ) 
D20Query | DK_QUE_OpponentSneakAttack | 0x0 | 0x0 | 0x100eb950 (UNQ) 
D20Signal | DK_SIG_Pack | 0x0 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x0 | 0x0 | 0x100efb20 


## Fighter

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Fighter (Cond Ref) | 0x0 | 0x100ecf30 
ToHitBonusBase | &mdash; | 0xb | 0x0 | 0x100fdf90 
SaveThrowLevel | DK_SAVE_FORTITUDE | 0xb | 0x0 | 0x100fe070 
SaveThrowLevel | DK_SAVE_REFLEX | 0xb | 0x0 | 0x100fe0c0 
SaveThrowLevel | DK_SAVE_WILL | 0xb | 0x0 | 0x100fe0c0 


## Fighting Defensively

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Fighting Defensively (Cond Ref) | 0x0 | 0x100ecf30 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed130 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100f7f60 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100f8000 (UNQ) 
GetAC | &mdash; | 0x0 | 0x0 | 0x100f8040 (UNQ) 
D20Signal | DK_SIG_Attack_Made | 0x0 | 0x0 | 0x100f7ed0 


## Flatfooted

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Flatfooted (Cond Ref) | 0x0 | 0x100ecf30 
D20Signal | DK_SIG_BeginTurn | 0x0 | 0x0 | 0x100ed030 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100ed030 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100e9bc0 (UNQ) 
GetAC | &mdash; | 0x0 | 0x0 | 0x100e9c00 (UNQ) 
D20Query | DK_QUE_SneakAttack | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Flatfooted | 0x0 | 0x0 | 0x100c7180 
Tooltip | &mdash; | 0x30 | 0x0 | 0x100ed150 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
EffectTooltip | &mdash; | 0xad | 0x0 | 0x100edf10 


## Flurry Of Blows

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Flurry Of Blows (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100f9470 (UNQ) 
GetBonusAttacks | &mdash; | 0x0 | 0x0 | 0x100f9430 (UNQ) 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100f9390 (UNQ) 
D20Query | DK_QUE_WieldedTwoHanded | 0x0 | 0x0 | 0x100f94f0 (UNQ) 


## Fragarach

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x10104190 (UNQ) 
DealingDamage | &mdash; | 0x28 | 0x0 | 0x100edfb0 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x10104290 (UNQ) 
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x10104330 (UNQ) 
BeginRound | &mdash; | 0x1 | 0x0 | 0x100ed110 


## Frost Bow

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ProjectileCreated | &mdash; | 0x10290764 | 0x0 | 0x10101310 
ProjectileDestroyed | &mdash; | 0x1 | 0x0 | 0x101013d0 


## Gnome

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Gnome (Cond Ref) | 0x0 | 0x100ecf30 
AbilityScoreLevel | DK_STAT_CONSTITUTION | 0x2 | 0x0 | 0x100fd850 
AbilityScoreLevel | DK_STAT_STRENGTH | 4294967294 | 0x0 | 0x100fd850 
StatBaseGet | DK_STAT_CONSTITUTION | 0x2 | 0x0 | 0x100fd850 
StatBaseGet | DK_STAT_STRENGTH | 4294967294 | 0x0 | 0x100fd850 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | 0x100fdb30 (UNQ) 
SpellDcMod | &mdash; | 0x0 | 0x0 | 0x100fdb70 (UNQ) 
GetAC | &mdash; | 0x0 | 0x0 | 0x100fd9a0 
SkillLevel | DK_SKILL_Hide | 0x0 | 0x0 | 0x100fd8d0 
SkillLevel | DK_SKILL_Listen | 0x2 | 0x0 | 0x100fd9f0 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100fdba0 (UNQ) 
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | 0x100fdca0 
D20Query | DK_QUE_FavoredClass | 0x8 | 0x0 | 0x100fdd00 


## Golden Skull

Arguments: 9

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Signal | DK_SIG_Golden_Skull_Combine | 0x0 | 0x0 | 0x10102b70 (UNQ) 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x10102ed0 (UNQ) 
D20ActionPerform | DK_D20A_ACTIVATE_DEVICE_SPELL | 0x0 | 0x0 | 0x10103a00 (UNQ) 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x10103ae0 (UNQ) 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 


## Good Domain

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Good Domain (Cond Ref) | 0x0 | 0x100ecf30 
BaseCasterLevelMod | &mdash; | 0x400 | 0x1 | 0x1004b3f0 


## Grappled

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
BeginRound | &mdash; | 0x1a | 0x0 | 0x100eab20 (UNQ) 
D20Signal | DK_SIG_Spell_Grapple_Removed | 0x1a | 0x0 | 0x100e98b0 
D20Query | DK_QUE_SneakAttack | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Helpless | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Query | DK_QUE_Critter_Is_Grappling | 0x0 | 0x0 | 0x100c7180 
GetMoveSpeedBase | &mdash; | 0x0 | 0xe8 | 0x100cb890 
GetMoveSpeed | &mdash; | 0x0 | 0xe8 | 0x100cb890 
D20Signal | DK_SIG_BreakFree | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0x58 | 0x0 | 0x100ed150 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100c6fa0 
EffectTooltip | &mdash; | 0xae | 0x0 | 0x100edf10 


## Great_Cleave

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Cleave (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Great_Cleave (Cond Ref) | 0x0 | 0x100ecf30 
D20Signal | DK_SIG_Dropped_Enemy | 0x0 | 0x0 | 0x100f87d0 (UNQ) 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed110 


## Great_Fortitude

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Great_Fortitude (Cond Ref) | 0x0 | 0x100ecf30 
SaveThrowLevel | DK_SAVE_FORTITUDE | 0x2 | 0x0 | 0x100faf10 


## Greater Spell Focus

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SpellDcMod | &mdash; | 0x0 | 0x0 | 0x100fc050 


## Greater Turning

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Turn Undead (Cond Ref) | 0x0 | 0x100ecf60 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed130 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x1004ace0 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x1004ad40 
D20ActionCheck | DK_D20A_TURN_UNDEAD | 0x0 | 0x0 | 0x1004ade0 
D20ActionOnActionFrame | DK_D20A_TURN_UNDEAD | 0x0 | 0x0 | 0x1004aeb0 
D20ActionPerform | &mdash; | 0x1 | 0x0 | 0x009411de 


## Greater Two Weapon Fighting

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1aa8ad0 | 0x0 | 0x0096812b 
ConditionAddPre | &mdash; | 0x0 | 0x0 | 0x0096812b 
GetNumAttacksBase | &mdash; | 0x0 | 0x0 | 0x0094b887 (UNQ) 


## Greater Two Weapon Fighting Ranger

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1aa8ad0 | 0x0 | 0x0096812b 
ConditionAddPre | &mdash; | 0x1aa2cb0 | 0x0 | 0x0096812b 
GetNumAttacksBase | &mdash; | 0x0 | 0x0 | 0x0095a15c (UNQ) 


## Greater Weapon Specialization

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1aa7b20 | 0x0 | 0x00964855 (UNQ) 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x0096779e (UNQ) 


## Greater_Weapon_Focus

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Greater_Weapon_Focus (Cond Ref) | 0x0 | 0x100ecf60 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100f8220 


## Greatness

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Inspired_Courage (Cond Ref) | 0x0 | 0x100ea510 
BeginRound | &mdash; | 0x0 | 0x1 | 0x100ea560 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ea880 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100ea8e0 (UNQ) 
SaveThrowLevel | DK_SAVE_FORTITUDE | 0x0 | 0x0 | 0x100ea920 (UNQ) 
Tooltip | &mdash; | 0x52 | 0x0 | 0x100ea6e0 
TakingDamage2 | &mdash; | 0xc | 0x0 | 0x100ea960 (UNQ) 
ConditionRemove | &mdash; | 0x2 | 0x0 | 0x100ed3a0 
ConditionRemove2 | &mdash; | 0x2 | 0x1028c74c | 0x100ed360 
D20Query | DK_QUE_Has_Temporary_Hit_Points | 0x0 | 0x0 | 0x100c7180 
EffectTooltip | &mdash; | 0x5 | 0x0 | 0x100edf10 


## Halfelf

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Halfelf (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | sp-Sleep (Cond Ref) | 0x0 | 0x100fdaa0 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | 0x100fdaf0 
SkillLevel | DK_SKILL_Listen | 0x1 | 0x0 | 0x100fd9f0 
SkillLevel | DK_SKILL_Search | 0x1 | 0x0 | 0x100fd9f0 
SkillLevel | DK_SKILL_Spot | 0x1 | 0x0 | 0x100fd9f0 
SkillLevel | DK_SKILL_Diplomacy | 0x2 | 0x0 | 0x100fd9f0 
SkillLevel | DK_SKILL_Gather_Information | 0x2 | 0x0 | 0x100fd9f0 
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | 0x100fdcd0 
D20Query | DK_QUE_FavoredClass | 0x0 | 0x0 | 0x100fdd40 


## Halfling

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Halfling (Cond Ref) | 0x0 | 0x100ecf30 
AbilityScoreLevel | DK_STAT_DEXTERITY | 0x2 | 0x0 | 0x100fd850 
AbilityScoreLevel | DK_STAT_STRENGTH | 4294967294 | 0x0 | 0x100fd850 
StatBaseGet | DK_STAT_DEXTERITY | 0x2 | 0x0 | 0x100fd850 
StatBaseGet | DK_STAT_STRENGTH | 4294967294 | 0x0 | 0x100fd850 
SkillLevel | DK_SAVE_FORTITUDE | 0x0 | 0x0 | 0x100fd8d0 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | 0x100fdc00 (UNQ) 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | 0x100fdc30 (UNQ) 
SkillLevel | DK_SKILL_Move_Silently | 0x2 | 0x0 | 0x100fd9f0 
SkillLevel | DK_SKILL_Listen | 0x2 | 0x0 | 0x100fd9f0 
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | 0x100fdca0 
D20Query | DK_QUE_FavoredClass | 0xf | 0x0 | 0x100fdd00 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100fdc70 (UNQ) 


## Halforc

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Halforc (Cond Ref) | 0x0 | 0x100ecf30 
AbilityScoreLevel | DK_STAT_STRENGTH | 0x2 | 0x0 | 0x100fd850 
AbilityScoreLevel | DK_STAT_INTELLIGENCE | 4294967294 | 0x0 | 0x100fd850 
AbilityScoreLevel | DK_STAT_CHARISMA | 4294967294 | 0x0 | 0x100fd850 
StatBaseGet | DK_STAT_STRENGTH | 0x2 | 0x0 | 0x100fd850 
StatBaseGet | DK_STAT_INTELLIGENCE | 4294967294 | 0x0 | 0x100fd850 
StatBaseGet | DK_STAT_CHARISMA | 4294967294 | 0x0 | 0x100fd850 
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | 0x100fdcd0 
D20Query | DK_QUE_FavoredClass | 0x7 | 0x0 | 0x100fdd00 


## Healing Domain

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Healing Domain (Cond Ref) | 0x0 | 0x100ecf30 
BaseCasterLevelMod | &mdash; | 0x3 | 0x1 | 0x1004b430 (UNQ) 


## Held

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xc | 0x0 | 0x100ed5a0 
BeginRound | &mdash; | 0x5 | 0x1 | 0x100ec9b0 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100e85c0 
D20Signal | DK_SIG_Spell_End | 0x5 | sp-Hold Person (Cond Ref) | 0x100e9680 
D20Query | DK_QUE_SneakAttack | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Helpless | 0x0 | 0x0 | 0x100e8610 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100e8610 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100e8650 
D20Query | DK_QUE_CoupDeGrace | 0x0 | 0x0 | 0x100e8610 
Tooltip | &mdash; | 0x28 | 0x0 | 0x100e8680 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
EffectTooltip | &mdash; | 0x7c | 0x0 | 0x100edf10 


## HoldingCharge

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ed110 
D20Signal | DK_SIG_Sequence | 0x0 | 0x0 | 0x100e9b20 (UNQ) 
D20Query | DK_QUE_HoldingCharge | 0x0 | 0x0 | 0x100c7180 
D20Signal | DK_SIG_TouchAttack | 0x0 | 0x0 | 0x100e9ac0 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
EffectTooltip | &mdash; | 0x2 | 0x0 | 0x100edf10 


## Holy Water

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ProjectileCreated | &mdash; | 0x102902a4 | 0x0 | 0x10101310 
ProjectileDestroyed | &mdash; | 0x1 | 0x0 | 0x101013d0 
DealingDamage | &mdash; | 0x1 | 0x0 | 0x101045b0 (UNQ) 


## Human

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Human (Cond Ref) | 0x0 | 0x100ecf30 
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | 0x100fdcd0 
D20Query | DK_QUE_FavoredClass | 0x0 | 0x0 | 0x100fdd40 


## Improved Uncanny Dodge

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Improved Uncanny Dodge (Cond Ref) | 0x0 | 0x100ecf30 
D20Query | DK_QUE_CanBeFlanked | 0x0 | 0x0 | 0x100f9180 (UNQ) 


## Improved_Critical

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Improved_Critical (Cond Ref) | 0x0 | 0x100ecf30 
GetCriticalHitRange | &mdash; | 0x0 | 0x0 | 0x100f8320 (UNQ) 


## Improved_Evasion

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Improved_Evasion (Cond Ref) | 0x0 | 0x100ecf30 
ReflexThrow | &mdash; | 0x0 | 0x0 | 0x100fa470 (UNQ) 
D20Query | DK_QUE_AI_Fireball_OK | 0x0 | 0x0 | 0x100c7180 


## Improved_Initiative

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Improved_Initiative (Cond Ref) | 0x0 | 0x100ecf30 
InitiativeMod | &mdash; | 0x0 | 0x0 | 0x100f83d0 (UNQ) 


## Improved_Trip

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Improved_Trip (Cond Ref) | 0x0 | 0x100ecf30 
AbilityCheckModifier | &mdash; | 0x0 | 0x0 | 0x100fa430 (UNQ) 


## Improved_Two_Weapon

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Improved_Two_Weapon (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Improved_Two_Weapon_Ranger (Cond Ref) | 0x0 | 0x100ecf30 
GetNumAttacksBase | &mdash; | 0x0 | 0x0 | 0x100fd1c0 (UNQ) 


## Improved_Two_Weapon_Ranger

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Improved_Two_Weapon (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Improved_Two_Weapon_Ranger (Cond Ref) | 0x0 | 0x100ecfa0 
GetNumAttacksBase | &mdash; | 0x100fd1c0 | 0x0 | 0x100fd250 


## Incubating_Disease

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100eb220 (UNQ) 
ConditionAddPre | &mdash; | Incubating_Disease (Cond Ref) | 0x0 | 0x100eb1b0 
NewDay | DK_NEWDAY_CALENDARICAL | 0x1 | 0x0 | 0x100eb2a0 (UNQ) 
D20Signal | DK_SIG_Remove_Disease | 0x0 | 0x0 | 0x100ed030 
D20Query | DK_QUE_Critter_Is_Diseased | 0x0 | 0x0 | 0x100c7180 


## Inspired_Courage

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x2 | 0x1028c7f8 | 0x100ed360 
ConditionAddFromD20StatusInit | &mdash; | 0x2 | 0x1028c7f8 | 0x100ed360 
ConditionAddPre | &mdash; | Inspired_Courage (Cond Ref) | 0x0 | 0x100ea510 
BeginRound | &mdash; | 0x0 | 0x1 | 0x100ea560 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ea5c0 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100ea5f0 (UNQ) 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100ea630 (UNQ) 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | 0x100ea670 (UNQ) 
Tooltip | &mdash; | 0x50 | 0x0 | 0x100ea6e0 
EffectTooltip | &mdash; | 0x4 | 0x0 | 0x100edf10 
ConditionRemove | &mdash; | 0x2 | 0x0 | 0x100ed3a0 


## Investigator

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Investigator (Cond Ref) | 0x0 | 0x100ecf30 
SkillLevel | DK_SKILL_Gather_Information | 0x2 | 0x0 | 0x100faec0 
SkillLevel | DK_SKILL_Search | 0x2 | 0x0 | 0x100faec0 


## Invisible

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
BeginRound | &mdash; | 0x6 | 0x1 | 0x100ec9b0 
D20Signal | DK_SIG_Spell_End | 0x6 | sp-Invisibility (Cond Ref) | 0x100e9680 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100e8710 (UNQ) 
D20Query | DK_QUE_Critter_Is_Invisible | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_AOOIncurs | 0x0 | 0x0 | 0x100e8890 (UNQ) 
D20Query | DK_QUE_AOOWillTake | 0x0 | 0x0 | 0x100e87d0 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100e88d0 (UNQ) 
GetACBonus2 | &mdash; | 0x0 | 0x0 | 0x100e8a80 (UNQ) 
Tooltip | &mdash; | 0x29 | 0x0 | 0x100ed150 
GetDefenderConcealmentMissChance | &mdash; | 0x32 | 0x0 | 0x100e8ca0 (UNQ) 
D20Signal | DK_SIG_Magical_Item_Deactivate | 0x0 | 0x0 | 0x100e8e60 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 


## Iron_Will

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Iron_Will (Cond Ref) | 0x0 | 0x100ecf30 
SaveThrowLevel | DK_SAVE_WILL | 0x2 | 0x0 | 0x100faf10 


## Item Particle System

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddFromD20StatusInit | &mdash; | 0x1 | 0x0 | 0x100ed3e0 
ConditionRemove | &mdash; | 0x1 | 0x0 | 0x100ed3a0 
D20Signal | DK_SIG_Show | 0x1 | 0x0 | 0x100ed3e0 
D20Signal | DK_SIG_Hide | 0x1 | 0x0 | 0x100ed3a0 
D20Signal | DK_SIG_Pack | 0x1 | 0x0 | 0x100efc80 (UNQ) 


## Jaer's Spheres of Fire

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ProjectileCreated | &mdash; | 0x10290208 | 0x0 | 0x10101310 
ProjectileDestroyed | &mdash; | 0x1 | 0x0 | 0x101013d0 


## Keoghtom's ointment

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x10101d80 (UNQ) 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 


## Ki Strike

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Ki Strike (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage2 | &mdash; | 0x0 | 0x0 | 0x100faac0 (UNQ) 


## Killed By Death Effect

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Critter_Has_Condition | Killed By Death Effect (Cond Ref) | 0x0 | 0x100eced0 (UNQ) 


## Law Domain

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Law Domain (Cond Ref) | 0x0 | 0x100ecf30 
BaseCasterLevelMod | &mdash; | 0x1000 | 0x1 | 0x1004b3f0 


## Lay on Hands

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Lay on Hands (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100f9e00 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100f9e00 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100f9ec0 (UNQ) 
D20ActionPerform | DK_D20A_LAY_ON_HANDS_USE | 0x0 | 0x0 | 0x100fa060 (UNQ) 
D20ActionCheck | DK_D20A_LAY_ON_HANDS_USE | 0x0 | 0x0 | 0x100ed250 
D20ActionCheck | DK_D20A_LAY_ON_HANDS_SET | 0x0 | 0x0 | 0x100ed250 
D20ActionOnActionFrame | DK_D20A_LAY_ON_HANDS_USE | 0x0 | 0x0 | 0x100fa0f0 (UNQ) 


## Lighting_Reflexes

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Lighting_Reflexes (Cond Ref) | 0x0 | 0x100ecf30 
SaveThrowLevel | DK_SAVE_REFLEX | 0x2 | 0x0 | 0x100faf10 


## Luck Domain

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Luck Domain (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
NewDay | DK_NEWDAY_REST | 0x1 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x1004b7e0 (UNQ) 
D20Query | DK_QUE_RerollAttack | 0x0 | 0x0 | 0x1004b9c0 
D20Query | DK_QUE_RerollSavingThrow | 0x0 | 0x0 | 0x1004b9c0 
D20Query | DK_QUE_RerollCritical | 0x0 | 0x0 | 0x1004b9c0 


## Luck Poison Save Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SaveThrowLevel | DK_SAVE_FORTITUDE | 0x0 | 0x0 | 0x10101540 (UNQ) 


## Magical Affinity

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Magical Affinity (Cond Ref) | 0x0 | 0x100ecf30 
SkillLevel | DK_SKILL_Spellcraft | 0x2 | 0x0 | 0x100faec0 
SkillLevel | DK_SKILL_Use_Magic_Device | 0x2 | 0x0 | 0x100faec0 


## Many Shot

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Many Shot (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Many Shot Ranger (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100fceb0 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100fcf50 (UNQ) 
D20Signal | DK_SIG_Attack_Made | 0x0 | 0x0 | 0x100fd030 (UNQ) 


## Many Shot Ranger

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Many Shot Ranger (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Many Shot (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100fceb0 
ToHitBonus2 | &mdash; | 0x100fcf50 | 0x0 | 0x100fd250 
D20Signal | DK_SIG_Attack_Made | 0x100fd030 | 0x0 | 0x100fd250 


## Monk

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monk (Cond Ref) | 0x0 | 0x100ecf30 
ToHitBonusBase | &mdash; | 0xc | 0x0 | 0x100fdfd0 
GetAC | &mdash; | 0xc | 0x0 | 0x100fedd0 (UNQ) 
SaveThrowLevel | DK_SAVE_FORTITUDE | 0xc | 0x0 | 0x100fe070 
SaveThrowLevel | DK_SAVE_REFLEX | 0xc | 0x0 | 0x100fe070 
SaveThrowLevel | DK_SAVE_WILL | 0xc | 0x0 | 0x100fe070 


## Monster Banshee Charisma Drain

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Banshee Charisma Drain (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage2 | &mdash; | 0x0 | 0x0 | 0x100f67d0 (UNQ) 


## Monster Bonus Damage

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Bonus Damage (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100f6960 (UNQ) 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x1 | 0x0 | 0x100efdf0 


## Monster Carrion Crawler

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Carrion Crawler (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage2 | &mdash; | 0x0 | 0x0 | 0x100f70a0 (UNQ) 


## Monster Confusion Immunity

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Confusion Immunity (Cond Ref) | 0x0 | 0x100ecf30 
ImmunityTrigger | DK_IMMUNITY_16 | 0x10 | 0x0 | 0x100ed5a0 
SpellImmunityCheck | &mdash; | 0x3 | 0x0 | 0x100ed650 


## Monster DR All

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TakingDamage2 | &mdash; | 0x1 | 0x0 | 0x100f7800 
DealingDamage | &mdash; | 0x1 | 0x0 | 0x100f7840 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 


## Monster DR Bludgeoning

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TakingDamage2 | &mdash; | 0x100 | 0x0 | 0x100f7800 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 


## Monster DR Cold

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TakingDamage2 | &mdash; | 0x1000 | 0x0 | 0x100f7800 
DealingDamage | &mdash; | 0x1000 | 0x0 | 0x100f7840 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 


## Monster DR Cold-Holy

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TakingDamage2 | &mdash; | 0x1008 | 0x0 | 0x100f7800 
DealingDamage | &mdash; | 0x1008 | 0x0 | 0x100f7840 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 


## Monster DR Holy

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TakingDamage2 | &mdash; | 0x8 | 0x0 | 0x100f7800 
DealingDamage | &mdash; | 0x8 | 0x0 | 0x100f7840 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 


## Monster DR Magic

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TakingDamage2 | &mdash; | 0x4 | 0x0 | 0x100f7800 
DealingDamage | &mdash; | 0x4 | 0x0 | 0x100f7840 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 


## Monster DR Silver

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TakingDamage2 | &mdash; | 0x2 | 0x0 | 0x100f7800 
DealingDamage | &mdash; | 0x2 | 0x0 | 0x100f7840 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 


## Monster DR Slashing

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TakingDamage2 | &mdash; | 0x400 | 0x0 | 0x100f7800 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 


## Monster Damage Type

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Damage Type (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100f6930 (UNQ) 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 


## Monster Energy Immunity

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Energy Immunity (Cond Ref) | 0x0 | 0x100ecf30 
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100f7220 (UNQ) 
D20Query | DK_QUE_AI_Fireball_OK | 0x0 | 0x0 | 0x100f72b0 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 


## Monster Energy Resistance

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Energy Immunity (Cond Ref) | 0x0 | 0x100ecf30 
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100f7260 (UNQ) 
D20Query | DK_QUE_AI_Fireball_OK | 0x0 | 0x0 | 0x100f72b0 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x1 | 0x0 | 0x100efdf0 


## Monster Fast Healing

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
BeginRound | &mdash; | 0x0 | 0x0 | 0x100f7aa0 (UNQ) 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 


## Monster Fire Bats

Arguments: 6

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Fire Bats (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage2 | &mdash; | 0x0 | 0x0 | 0x100f6a70 (UNQ) 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100f6c80 (UNQ) 
D20Signal | DK_SIG_Pack | 0x2 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x2 | 0x0 | 0x100efb20 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100f6fb0 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100f6f80 
Tooltip | &mdash; | 0x13b5 | 0x0 | 0x100f6e80 (UNQ) 


## Monster Hooting Fungi

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100f7910 (UNQ) 


## Monster Incorporeal

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100f7a20 (UNQ) 


## Monster Juggernaut

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Juggernaut (Cond Ref) | 0x0 | 0x100ecf30 
ImmunityTrigger | DK_IMMUNITY_16 | 0x10 | 0x0 | 0x100ed5a0 
SpellImmunityCheck | &mdash; | 0x0 | 0x0 | 0x100ed650 
ConditionAddPre | &mdash; | Poisoned (Cond Ref) | 0x0 | 0x100ecf30 
D20Query | DK_QUE_Critter_Is_Immune_Poison | 0x0 | 0x0 | 0x100c7180 
ConditionAddPre | &mdash; | Paralyzed (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Stunned (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Incubating_Disease (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | NSDiseased (Cond Ref) | 0x0 | 0x100ecf30 
D20Query | DK_QUE_Critter_Is_Immune_Death_Touch | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Is_Immune_Critical_Hits | 0x0 | 0x0 | 0x100c7180 
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100edee0 
ConditionAddPre | &mdash; | Temp_Ability_Loss (Cond Ref) | 0x0 | 0x100ecf30 
D20Query | DK_QUE_Critter_Is_Immune_Energy_Drain | 0x0 | 0x0 | 0x100c7180 
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100f7670 (UNQ) 
D20Query | DK_QUE_Critter_Has_No_Con_Score | 0x0 | 0x0 | 0x100c7180 


## Monster Lamia

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage2 | &mdash; | 0x0 | 0x0 | 0x100f77b0 (UNQ) 


## Monster Melee Disease

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Melee Disease (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage2 | &mdash; | Incubating_Disease (Cond Ref) | 0x0 | 0x100f7030 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efe50 


## Monster Melee Paralysis

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Melee Paralysis (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage2 | &mdash; | 0x0 | 0x0 | 0x100f7110 (UNQ) 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x1 | 0x0 | 0x100efdf0 


## Monster Melee Paralysis No Elf

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Melee Paralysis No Elf (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage2 | &mdash; | 0x0 | 0x0 | 0x100f71d0 (UNQ) 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x1 | 0x0 | 0x100efdf0 


## Monster Melee Poison

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Melee Poison (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage2 | &mdash; | Poisoned (Cond Ref) | 0x0 | 0x100f7030 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efe50 


## Monster Minotaur Charge

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100f7a40 (UNQ) 
D20Query | DK_QUE_Play_Critical_Hit_Anim | 0x0 | 0x0 | 0x100f7a70 (UNQ) 


## Monster Ooze

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Ooze (Cond Ref) | 0x0 | 0x100ecf30 
ImmunityTrigger | DK_IMMUNITY_RACIAL | 0xe | 0x0 | 0x100ed5a0 
SpellImmunityCheck | &mdash; | 0x1 | 0x0 | 0x100ed650 
ConditionAddPre | &mdash; | Poisoned (Cond Ref) | 0x0 | 0x100ecf30 
D20Query | DK_QUE_Critter_Is_Immune_Poison | 0x0 | 0x0 | 0x100c7180 
ConditionAddPre | &mdash; | Paralyzed (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Stunned (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Incubating_Disease (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | NSDiseased (Cond Ref) | 0x0 | 0x100ecf30 
D20Query | DK_QUE_Critter_Is_Immune_Critical_Hits | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_CanBeFlanked | 0x0 | 0x0 | 0x100ecf10 


## Monster Ooze Split

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Salamander (Cond Ref) | 0x0 | 0x100ecf30 
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100f7490 (UNQ) 
D20Query | DK_QUE_AI_Fireball_OK | 0x0 | 0x0 | 0x100c7180 


## Monster Plant

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Plant (Cond Ref) | 0x0 | 0x100ecf30 
ImmunityTrigger | DK_IMMUNITY_16 | 0x10 | 0x0 | 0x100ed5a0 
SpellImmunityCheck | &mdash; | 0x1 | 0x0 | 0x100ed650 
ConditionAddPre | &mdash; | Poisoned (Cond Ref) | 0x0 | 0x100ecf30 
D20Query | DK_QUE_Critter_Is_Immune_Poison | 0x0 | 0x0 | 0x100c7180 
ConditionAddPre | &mdash; | Paralyzed (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Stunned (Cond Ref) | 0x0 | 0x100ecf30 
D20Query | DK_QUE_Critter_Is_Immune_Critical_Hits | 0x0 | 0x0 | 0x100c7180 


## Monster Poison Immunity

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Poisoned (Cond Ref) | 0x0 | 0x100ecf30 
D20Query | DK_QUE_Critter_Is_Immune_Poison | 0x0 | 0x0 | 0x100c7180 


## Monster Regeneration 1

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Regeneration 5 (Cond Ref) | 0x0 | 0x100ecf30 
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100f72e0 
BeginRound | &mdash; | 0x1 | 0x0 | 0x100f7350 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x1 | 0x0 | 0x100efdf0 


## Monster Regeneration 2

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Regeneration 5 (Cond Ref) | 0x0 | 0x100ecf30 
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100f72e0 
BeginRound | &mdash; | 0x2 | 0x0 | 0x100f7350 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x1 | 0x0 | 0x100efdf0 


## Monster Regeneration 5

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Regeneration 5 (Cond Ref) | 0x0 | 0x100ecf30 
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100f72e0 
BeginRound | &mdash; | 0x5 | 0x0 | 0x100f7350 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x1 | 0x0 | 0x100efdf0 


## Monster Salamander

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Salamander (Cond Ref) | 0x0 | 0x100ecf30 
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100f73e0 (UNQ) 
D20Query | DK_QUE_AI_Fireball_OK | 0x0 | 0x0 | 0x100c7180 


## Monster Smiting

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Smiting (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100f76c0 (UNQ) 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100f7790 


## Monster Special Fade Out

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Special Fade Out (Cond Ref) | 0x0 | 0x100ecf30 
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100edee0 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | 0x100f7b30 (UNQ) 


## Monster Spell Resistance

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Spell Resistance (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ed460 
SpellResistanceMod | &mdash; | 0x13b8 | 0x0 | 0x100ed4c0 
D20Query | DK_QUE_Critter_Has_Spell_Resistance | 0x0 | 0x0 | 0x100ed480 
Tooltip | &mdash; | 0x13b8 | 0x0 | 0x100ed500 
D20Query | DK_QUE_AI_Fireball_OK | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 


## Monster Spider

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_16 | 0x10 | 0x0 | 0x100ed5a0 
SpellImmunityCheck | &mdash; | 0x2 | 0x0 | 0x100ed650 


## Monster Splitting

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Splitting (Cond Ref) | 0x0 | 0x100ecf30 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | 0x100f7550 (UNQ) 


## Monster Stable

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
AbilityCheckModifier | &mdash; | 0x0 | 0x0 | 0x100f78d0 


## Monster Stirge

Arguments: 6

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Stirge (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage2 | &mdash; | 0x0 | 0x0 | 0x100f69a0 (UNQ) 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100f6ab0 (UNQ) 
D20Signal | DK_SIG_Pack | 0x2 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x2 | 0x0 | 0x100efb20 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100f6fb0 
GetAC | &mdash; | 0x2 | 0x0 | 0x100f6ff0 (UNQ) 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100f6f80 


## Monster Subdual Immunity

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Subdual Immunity (Cond Ref) | 0x0 | 0x100ecf30 
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100edee0 


## Monster Subtype Fire

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TakingDamage2 | &mdash; | 0xa | 0x8 | 0x100fde00 (UNQ) 


## Monster Superior Two Weapon Fighting

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100f7870 (UNQ) 


## Monster Undead

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Undead (Cond Ref) | 0x0 | 0x100ecf30 
ImmunityTrigger | DK_IMMUNITY_RACIAL | 0xe | 0x0 | 0x100ed5a0 
SpellImmunityCheck | &mdash; | 0x0 | 0x0 | 0x100ed650 
ConditionAddPre | &mdash; | Poisoned (Cond Ref) | 0x0 | 0x100ecf30 
D20Query | DK_QUE_Critter_Is_Immune_Poison | 0x0 | 0x0 | 0x100c7180 
ConditionAddPre | &mdash; | Paralyzed (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Stunned (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Incubating_Disease (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | NSDiseased (Cond Ref) | 0x0 | 0x100ecf30 
D20Query | DK_QUE_Critter_Is_Immune_Critical_Hits | 0x0 | 0x0 | 0x100c7180 
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100edee0 
ConditionAddPre | &mdash; | Temp_Ability_Loss (Cond Ref) | 0x0 | 0x100ecf30 
D20Query | DK_QUE_Critter_Is_Immune_Energy_Drain | 0x0 | 0x0 | 0x100c7180 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | 0x100fddb0 (UNQ) 
D20Query | DK_QUE_Critter_Has_No_Con_Score | 0x0 | 0x0 | 0x100c7180 


## Monster Untripable

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Untripable | 0x0 | 0x0 | 0x100c7180 


## Monster Zombie

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed080 


## NSDiseased

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100eb500 (UNQ) 
ConditionAddPre | &mdash; | NSDiseased (Cond Ref) | 0x0 | 0x100eb1b0 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100eb3f0 (UNQ) 
NewDay | DK_NEWDAY_CALENDARICAL | 0x0 | 0x0 | 0x100eb310 (UNQ) 
Tooltip | &mdash; | 0x35 | 0x0 | 0x100ed150 
D20Signal | DK_SIG_Remove_Disease | 0x0 | 0x0 | 0x100ed030 
D20Query | DK_QUE_Critter_Is_Diseased | 0x0 | 0x0 | 0x100c7180 
EffectTooltip | &mdash; | 0x6e | 0x0 | 0x100ec770 


## Necklace of Detection

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SkillLevel | DK_SKILL_Search | 0x0 | 0x0 | 0x10104910 
SkillLevel | DK_SKILL_Survival | 0x0 | 0x0 | 0x10104910 


## Negotiator

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Negotiator (Cond Ref) | 0x0 | 0x100ecf30 
SkillLevel | DK_SKILL_Diplomacy | 0x2 | 0x0 | 0x100faec0 
SkillLevel | DK_SKILL_Sense_Motive | 0x2 | 0x0 | 0x100faec0 


## NewRound_This_Turn

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | NewRound_This_Turn (Cond Ref) | 0x0 | 0x100ecf30 
Initiative | &mdash; | 0x0 | 0x0 | 0x100ed030 
D20Query | DK_QUE_NewRound_This_Turn | 0x0 | 0x0 | 0x100c7180 


## Nimble Fingers

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Nimble Fingers (Cond Ref) | 0x0 | 0x100ecf30 
SkillLevel | DK_SKILL_Open_Lock | 0x2 | 0x0 | 0x100faec0 
SkillLevel | DK_SKILL_Disable_Device | 0x2 | 0x0 | 0x100faec0 


## Normal Projectile Particles

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddFromD20StatusInit | &mdash; | 0x0 | 0x0 | 0x10262530 
ProjectileCreated | &mdash; | 0x102902a4 | 0x0 | 0x10101310 
ProjectileDestroyed | &mdash; | 0x1 | 0x0 | 0x101013d0 


## Opportunist

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Opportunist (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
D20Signal | DK_SIG_Broadcast_Action | 0x0 | 0x0 | 0x100fadf0 (UNQ) 
NewDay | DK_NEWDAY_REST | 0x1 | 0x0 | 0x100ed110 


## Paladin

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Paladin (Cond Ref) | 0x0 | 0x100ecf30 
ToHitBonusBase | &mdash; | 0xd | 0x0 | 0x100fdf90 
SaveThrowLevel | DK_SAVE_FORTITUDE | 0xd | 0x0 | 0x100fe070 
SaveThrowLevel | DK_SAVE_REFLEX | 0xd | 0x0 | 0x100fe0c0 
SaveThrowLevel | DK_SAVE_WILL | 0xd | 0x0 | 0x100fe0c0 


## Paralyzed

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Paralyzed (Cond Ref) | 0x0 | 0x100ecf30 
BeginRound | &mdash; | 0x5 | 0x0 | 0x100e9490 (UNQ) 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100e85c0 
D20Query | DK_QUE_SneakAttack | 0x0 | 0x0 | 0x100c7180 
D20Signal | DK_SIG_Spell_End | 0x5 | sp-Hold Person (Cond Ref) | 0x100e9680 
D20Query | DK_QUE_Helpless | 0x0 | 0x0 | 0x100e8610 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100e8610 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100e8650 
D20Query | DK_QUE_CoupDeGrace | 0x0 | 0x0 | 0x100e8610 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0x95 | 0x0 | 0x100e8680 
EffectTooltip | &mdash; | 0x78 | 0x0 | 0x100edf10 


## Paralyzed - Ability Score

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Paralyzed - Ability Score (Cond Ref) | 0x0 | 0x100ecf30 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100e85c0 
D20Query | DK_QUE_SneakAttack | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Helpless | 0x0 | 0x0 | 0x100e8610 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100e8610 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100e8650 
D20Query | DK_QUE_CoupDeGrace | 0x0 | 0x0 | 0x100e8610 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0x95 | 0x0 | 0x100e8680 
EffectTooltip | &mdash; | 0xa7 | 0x0 | 0x100edf10 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | 0x100ec8c0 (UNQ) 


## Perm Negative Level

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100eb6a0 (UNQ) 
SkillLevel | &mdash; | 0x10b | 0x0 | 0x100ef640 
ToHitBonus2 | &mdash; | 0x10b | 0x0 | 0x100ef780 
SaveThrowLevel | &mdash; | 0x10b | 0x0 | 0x100ef6e0 
MaxHP | &mdash; | 0x10b | 0x0 | 0x100ef820 
GetLevel | &mdash; | 0x10b | 0x0 | 0x100ef8b0 
D20Signal | DK_SIG_Experience_Awarded | 0x0 | 0x0 | 0x100eb760 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
EffectTooltip | &mdash; | 0x94 | 0x0 | 0x100edf10 


## Persuasive

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Persuasive (Cond Ref) | 0x0 | 0x100ecf30 
SkillLevel | DK_SKILL_Bluff | 0x2 | 0x0 | 0x100faec0 
SkillLevel | DK_SKILL_Intimidate | 0x2 | 0x0 | 0x100faec0 


## Point_Blank_Shot

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Point_Blank_Shot (Cond Ref) | 0x0 | 0x100ecf30 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100fad20 (UNQ) 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100fad90 (UNQ) 


## Poisoned

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAddPre | &mdash; | sp-Neutralize Poison (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAddPre | &mdash; | 0x0 | 0x0 | 0x100ea020 
BeginRound | &mdash; | 0x10 | 0x0 | 0x100ea040 (UNQ) 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100e9e50 (UNQ) 
D20Query | DK_QUE_Critter_Is_Poisoned | 0x0 | 0x0 | 0x100c7180 
Tooltip | &mdash; | 0x37 | 0x0 | 0x100ed150 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
EffectTooltip | &mdash; | 0x82 | 0x0 | 0x100ec850 


## Power Attack

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Power Attack (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100f8410 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100f84c0 (UNQ) 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100f8540 (UNQ) 
D20Signal | DK_SIG_SetPowerAttack | 0x0 | 0x0 | 0x100f8660 (UNQ) 


## Prone

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Prone (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
GetAC | &mdash; | 0x0 | 0x0 | 0x100e9de0 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100e9db0 (UNQ) 
D20Query | DK_QUE_ActionAllowed | 0x0 | 0x0 | 0x100e9e20 (UNQ) 
D20Signal | DK_SIG_Standing_Up | 0x0 | 0x0 | 0x100ed030 
D20Query | DK_QUE_Prone | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
Tooltip | &mdash; | 0x3f | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0xb0 | 0x0 | 0x100edf10 


## Proof Against Detection Location

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---


## Proof Against Poison

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Poisoned (Cond Ref) | 0x0 | 0x100ecf30 


## Protection Domain

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Protection Domain (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
NewDay | DK_NEWDAY_REST | 0x1 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x1004ba70 (UNQ) 
D20ActionCheck | DK_D20A_PROTECTIVE_WARD | 0x0 | 0x0 | 0x100ed250 
D20ActionOnActionFrame | DK_D20A_PROTECTIVE_WARD | 0x0 | 0x0 | 0x1004bae0 (UNQ) 


## Protection Domain Ward

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Protection Domain Ward (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100ed030 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | 0x1004bb40 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
NewDay | DK_NEWDAY_REST | 0x1 | 0x0 | 0x100ed030 
ConditionAdd | &mdash; | 0x0 | 0x102733c8 | 0x100ed360 
ConditionAddFromD20StatusInit | &mdash; | 0x0 | 0x102733c8 | 0x100ed360 
ConditionRemove | &mdash; | 0x0 | 0x0 | 0x100ed3a0 
ConditionRemove2 | &mdash; | 0x0 | 0x102733b0 | 0x100ed360 
EffectTooltip | &mdash; | 0x4f | 0x0 | 0x100edf10 


## Purity Of Body

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Purity Of Body (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Incubating_Disease (Cond Ref) | 0x0 | 0x100fafb0 (UNQ) 


## Quick_Draw

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Quick_Draw (Cond Ref) | 0x0 | 0x100ecf30 


## Ranger

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Ranger (Cond Ref) | 0x0 | 0x100ecf30 
ToHitBonusBase | &mdash; | 0xe | 0x0 | 0x100fdf90 
SaveThrowLevel | DK_SAVE_FORTITUDE | 0xe | 0x0 | 0x100fe070 
SaveThrowLevel | DK_SAVE_REFLEX | 0xe | 0x0 | 0x100fe070 
SaveThrowLevel | DK_SAVE_WILL | 0xe | 0x0 | 0x100fe0c0 


## Rapid_Shot

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Rapid_Shot (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Rapid_Shot_Ranger (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100fa960 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100fa8d0 (UNQ) 
GetBonusAttacks | &mdash; | 0x0 | 0x0 | 0x100fa920 (UNQ) 


## Rapid_Shot_Ranger

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Rapid_Shot_Ranger (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Rapid_Shot (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100fa960 
ToHitBonus2 | &mdash; | 0x100fa8d0 | 0x0 | 0x100fd250 
GetBonusAttacks | &mdash; | 0x100fa920 | 0x0 | 0x100fd250 


## Reckless Offense

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1aa4438 | 0x0 | 0x0096812b 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x0095c33f (UNQ) 
GetAC | &mdash; | 0x0 | 0x0 | 0x00945cd4 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x009415da (UNQ) 
D20Signal | DK_SIG_Attack_Made | 0x0 | 0x0 | 0x00956859 (UNQ) 
BeginRound | &mdash; | 0x1 | 0x0 | 0x0093f88e 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x0093f88e 


## Remove Disease

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Remove Disease (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100fafe0 (UNQ) 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100fb010 (UNQ) 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100fb070 (UNQ) 
D20ActionPerform | DK_D20A_REMOVE_DISEASE | 0x0 | 0x0 | 0x100fb150 
D20ActionCheck | DK_D20A_REMOVE_DISEASE | 0x0 | 0x0 | 0x100fb180 (UNQ) 
D20ActionOnActionFrame | DK_D20A_REMOVE_DISEASE | 0x0 | 0x0 | 0x100fb1f0 (UNQ) 


## Rend

Arguments: 8

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1aa7348 | 0x0 | 0x0096812b 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x00940c89 (UNQ) 
BeginRound | &mdash; | 0x0 | 0x0 | 0x00944ff0 (UNQ) 


## Ring of Animal Summoning

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x10102650 
D20ActionPerform | DK_D20A_ACTIVATE_DEVICE_SPELL | 0x0 | 0x0 | 0x101027c0 
NewDay | DK_NEWDAY_REST | 0x1 | 0x0 | 0x100ed130 


## Ring of Change

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Wearing_Ring_of_Change | 0x0 | 0x0 | 0x100c7180 


## Ring of Invisibility

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddFromD20StatusInit | &mdash; | 0x0 | 0x0 | 0x10100ec0 (UNQ) 
ConditionRemove | &mdash; | 0x0 | 0x0 | 0x10100ef0 (UNQ) 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x101010b0 (UNQ) 
D20ActionPerform | DK_D20A_ACTIVATE_DEVICE_STANDARD | 0x0 | 0x0 | 0x10100f20 (UNQ) 
D20Signal | DK_SIG_Sequence | 0x0 | 0x0 | 0x10100fc0 (UNQ) 


## Ring of freedom of movement

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Critter_Has_Freedom_of_Movement | 0x0 | 0x0 | 0x100c7180 


## Rod of Smiting

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
GetCriticalHitExtraDice | &mdash; | 0x0 | 0x0 | 0x10104fa0 (UNQ) 
DealingDamage | &mdash; | 0x4 | 0x0 | 0x100edfb0 


## Rogue

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Rogue (Cond Ref) | 0x0 | 0x100ecf30 
ToHitBonusBase | &mdash; | 0xf | 0x0 | 0x100fdfd0 
SaveThrowLevel | DK_SAVE_FORTITUDE | 0xf | 0x0 | 0x100fe0c0 
SaveThrowLevel | DK_SAVE_REFLEX | 0xf | 0x0 | 0x100fe070 
SaveThrowLevel | DK_SAVE_WILL | 0xf | 0x0 | 0x100fe0c0 
D20Query | DK_QUE_Critter_Can_Find_Traps | 0x0 | 0x0 | 0x100c7180 
GetAC | &mdash; | 0xf | 0x0 | 0x100feac0 
GetAC | 0x8 | 0xf | 0x0 | 0x100feb30 


## Run

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Run (Cond Ref) | 0x0 | 0x100ecf30 


## Saving Throw Resistance Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SaveThrowLevel | &mdash; | 0x0 | 0x0 | 0x10101280 (UNQ) 


## School Specialization

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SkillLevel | DK_SKILL_Spellcraft | 0x0 | 0x0 | 0x100febf0 (UNQ) 


## Scribe Scroll

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100fb6a0 (UNQ) 


## Self Sufficient

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Self Sufficient (Cond Ref) | 0x0 | 0x100ecf30 
SkillLevel | DK_SKILL_Heal | 0x2 | 0x0 | 0x100faec0 
SkillLevel | DK_SKILL_Survival | 0x2 | 0x0 | 0x100faec0 


## Shield Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Armor_Get_AC_Bonus | 0x0 | 0x0 | 0x100fff20 
D20Query | DK_QUE_Armor_Get_Max_DEX_Bonus | 0x0 | 0x0 | 0x100fff90 
D20Query | DK_QUE_Armor_Get_Max_Speed | 0x0 | 0x0 | 0x100fffd0 
GetAC | &mdash; | 0x0 | 0x0 | 0x10100370 (UNQ) 
SkillLevel | DK_SKILL_Balance | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Climb | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Escape_Artist | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Hide | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Jump | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Move_Silently | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Sleight_of_Hand | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Tumble | 0x0 | 0x0 | 0x101005b0 
SkillLevel | DK_SKILL_Open_Lock | 0x0 | 0x0 | 0x10100650 
SkillLevel | DK_SKILL_Survival | 0x0 | 0x0 | 0x10100650 
AbilityCheckModifier | 0x1 | 0x0 | 0x0 | 0x10100650 
AbilityCheckModifier | 0x2 | 0x0 | 0x0 | 0x10100650 


## Shield Enhancement Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Armor_Get_AC_Bonus | 0x0 | 0x0 | 0x100fff20 
GetAC | &mdash; | 0x0 | 0x0 | 0x101003f0 (UNQ) 
SkillLevel | DK_SKILL_Balance | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Climb | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Escape_Artist | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Hide | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Jump | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Move_Silently | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Sleight_of_Hand | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Tumble | 0x0 | 0x0 | 0x10100470 
SkillLevel | DK_SKILL_Open_Lock | 0x0 | 0x0 | 0x10100500 
SkillLevel | DK_SKILL_Survival | 0x0 | 0x0 | 0x10100500 
AbilityCheckModifier | 0x1 | 0x0 | 0x0 | 0x10100500 
AbilityCheckModifier | 0x2 | 0x0 | 0x0 | 0x10100500 
D20Query | DK_QUE_Masterwork | 0x0 | 0x0 | 0x10102760 


## Skill Circumstance Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SkillLevel | &mdash; | 0x15 | 0x0 | 0x10101150 


## Skill Competence Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SkillLevel | &mdash; | 0x22 | 0x0 | 0x10101150 


## Skill Mastery

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
SkillLevel | &mdash; | 0x0 | 0x0 | 0x100fb5f0 (UNQ) 
D20Signal | DK_SIG_Rogue_Skill_Mastery_Init | 0x0 | 0x0 | 0x100fb660 (UNQ) 


## Skill_Focus

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x0 | 0x0 | 0x100ecf60 
ConditionAddPre | &mdash; | Skill_Focus (Cond Ref) | 0x0 | 0x100fac30 (UNQ) 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100fac80 (UNQ) 
SkillLevel | &mdash; | 0x0 | 0x0 | 0x100facc0 (UNQ) 


## Sleeping

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
BeginRound | &mdash; | 0x7 | 0x1 | 0x100ec9b0 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
D20Signal | DK_SIG_Spell_End | 0x7 | sp-Sleep (Cond Ref) | 0x100e9680 
D20Signal | DK_SIG_Aid_Another | 0x0 | 0x0 | 0x100e98b0 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
D20Query | DK_QUE_SneakAttack | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Helpless | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Query | DK_QUE_CoupDeGrace | 0x0 | 0x0 | 0x100c7180 
Tooltip | &mdash; | 0x2f | 0x0 | 0x100ed150 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
EffectTooltip | &mdash; | 0x87 | 0x0 | 0x100edf10 


## Smite Evil

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Smite Evil (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100f9c00 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100f9c00 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100f9c50 (UNQ) 
D20ActionPerform | DK_D20A_SMITE_EVIL | 0x0 | 0x0 | 0x100f9d00 (UNQ) 
D20ActionCheck | DK_D20A_SMITE_EVIL | 0x0 | 0x0 | 0x100ed250 


## Smiting_Evil

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Smiting_Evil (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100eaf10 (UNQ) 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100eafd0 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0x13b9 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x7 | 0x0 | 0x100edf10 


## Sneak_Attack

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Sneak_Attack (Cond Ref) | 0x0 | 0x100ecf60 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100f9a10 (UNQ) 


## Sorcerer

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Sorcerer (Cond Ref) | 0x0 | 0x100ecf30 
ToHitBonusBase | &mdash; | 0x10 | 0x0 | 0x100fe020 
SaveThrowLevel | DK_SAVE_FORTITUDE | 0x10 | 0x0 | 0x100fe0c0 
SaveThrowLevel | DK_SAVE_REFLEX | 0x10 | 0x0 | 0x100fe0c0 
SaveThrowLevel | DK_SAVE_WILL | 0x10 | 0x0 | 0x100fe070 


## Spell Focus

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SpellDcMod | &mdash; | 0x0 | 0x0 | 0x100fc050 


## Spell Interrupted

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Signal | DK_SIG_Anim_CastConjureEnd | 0x0 | 0x0 | 0x100e9450 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 


## Spell Resistance

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ed460 
SpellResistanceMod | &mdash; | 0x13b8 | 0x0 | 0x100ed4c0 
D20Query | DK_QUE_Critter_Has_Spell_Resistance | 0x0 | 0x0 | 0x100ed480 
Tooltip | &mdash; | 0x13b8 | 0x0 | 0x100ed500 
EffectTooltip | &mdash; | 0x3c | 0x0 | 0x100edf10 


## Spell-Poisoned

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAddPre | &mdash; | sp-Neutralize Poison (Cond Ref) | 0x0 | 0x100e9a70 
ConditionAddPre | &mdash; | 0x0 | 0x0 | 0x100ea020 
BeginRound | &mdash; | 0x10 | 0x1 | 0x100ec9b0 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100e9310 (UNQ) 
D20Query | DK_QUE_Critter_Is_Poisoned | 0x0 | 0x0 | 0x100c7180 
Tooltip | &mdash; | 0x37 | 0x0 | 0x100ed150 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
EffectTooltip | &mdash; | 0x82 | 0x0 | 0x100edf10 
EffectTooltip | &mdash; | 0x82 | 0x0 | 0x100ec850 


## Staff Of Striking

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddFromD20StatusInit | &mdash; | 0x0 | 0x0 | 0x100ed130 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x10101660 (UNQ) 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x10101760 (UNQ) 
DealingDamage | &mdash; | 0x4 | 0x0 | 0x100edfb0 


## Stealthy

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Stealthy (Cond Ref) | 0x0 | 0x100ecf30 
SkillLevel | DK_SKILL_Hide | 0x2 | 0x0 | 0x100faec0 
SkillLevel | DK_SKILL_Move_Silently | 0x2 | 0x0 | 0x100faec0 


## Still Mind

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Still Mind (Cond Ref) | 0x0 | 0x100ecf30 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | 0x100faf60 (UNQ) 


## Strength Domain

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Strength Domain (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
NewDay | DK_NEWDAY_REST | 0x1 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x1004bb80 (UNQ) 
D20ActionCheck | DK_D20A_FEAT_OF_STRENGTH | 0x0 | 0x0 | 0x100ed250 
D20ActionOnActionFrame | DK_D20A_FEAT_OF_STRENGTH | 0x0 | 0x0 | 0x1004bbf0 (UNQ) 


## Strength Domain Feat

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Strength Domain Feat (Cond Ref) | 0x0 | 0x100ecf30 
AbilityScoreLevel | DK_STAT_STRENGTH | 0x0 | 0x0 | 0x1004bc50 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
BeginRound | &mdash; | 0x1 | 0x0 | 0x100ed030 
ConditionAdd | &mdash; | 0x0 | 0x10273374 | 0x100ed360 
ConditionAddFromD20StatusInit | &mdash; | 0x0 | 0x10273374 | 0x100ed360 
ConditionRemove | &mdash; | 0x0 | 0x0 | 0x100ed3a0 
ConditionRemove2 | &mdash; | 0x0 | 0x1027335c | 0x100ed360 
EffectTooltip | &mdash; | 0x50 | 0x0 | 0x100edf10 


## Stunned

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Stunned (Cond Ref) | 0x0 | 0x100eae90 (UNQ) 
D20Query | DK_QUE_Critter_Is_Stunned | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Helpless | 0x0 | 0x0 | 0x100c7180 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
D20Signal | DK_SIG_Initiative_Update | 0x0 | 0x1 | 0x100e9500 (UNQ) 
GetAC | &mdash; | 0x0 | 0x0 | 0x100ed2f0 
ToHitBonusFromDefenderCondition | &mdash; | 0x2 | 0x0 | 0x100eaaf0 (UNQ) 
Tooltip | &mdash; | 0x59 | 0x0 | 0x100ed150 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Query | DK_QUE_SneakAttack | 0x0 | 0x0 | 0x100c7180 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
EffectTooltip | &mdash; | 0xac | 0x0 | 0x100edf10 


## StunningFist_Attacking

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | StunningFist_Attacking (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage2 | &mdash; | 0x0 | 0x0 | 0x100e8420 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0x13b7 | 0x0 | 0x100ed150 


## Suggestion

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Suggestion (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ea850 (UNQ) 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed290 
Tooltip | &mdash; | 0x54 | 0x0 | 0x100ed150 
D20Query | DK_QUE_Critter_Is_Afraid | 0x0 | 0x0 | 0x100c7180 
D20Signal | DK_SIG_Pack | 0x0 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x0 | 0x0 | 0x100efb20 
Tooltip | &mdash; | 0x34 | 0x0 | 0x100ed150 
ConditionAdd | &mdash; | 0x1 | 0x1028c778 | 0x100ed360 
ConditionAddFromD20StatusInit | &mdash; | 0x1 | 0x1028c778 | 0x100ed360 
ConditionRemove | &mdash; | 0x1 | 0x0 | 0x100ed3a0 


## SurpriseRound

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Surprised (Cond Ref) | 0x0 | 0x100ecf30 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed080 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed030 


## Surprised

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | SurpriseRound (Cond Ref) | 0x0 | 0x100ecfa0 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0x31 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0xab | 0x0 | 0x100edf10 


## Sword of Life Stealing

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100ffdf0 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100ffe90 
DealingDamage | &mdash; | 0x4 | 0x0 | 0x100edfb0 
D20Query | DK_QUE_Masterwork | 0x0 | 0x0 | 0x10102760 
DealingDamage2 | &mdash; | 0x0 | 0x0 | 0x10102800 (UNQ) 


## Temp Negative Level

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Restoration (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ef540 
NewDay | DK_NEWDAY_CALENDARICAL | 0x0 | 0x0 | 0x100eb620 (UNQ) 
SkillLevel | &mdash; | 0x10a | 0x0 | 0x100ef640 
ToHitBonus2 | &mdash; | 0x10a | 0x0 | 0x100ef780 
SaveThrowLevel | &mdash; | 0x10a | 0x0 | 0x100ef6e0 
MaxHP | &mdash; | 0x10a | 0x0 | 0x100ef820 
GetLevel | &mdash; | 0x10a | 0x0 | 0x100ef8b0 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
EffectTooltip | &mdash; | 0x93 | 0x0 | 0x100edf10 


## Temp_Ability_Loss

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Temp_Ability_Loss (Cond Ref) | 0x0 | 0x100ea1f0 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ea3b0 
AbilityScoreLevel | &mdash; | 0x0 | 0x0 | 0x100ea270 
TYPE_59 | &mdash; | 0x0 | 0x0 | 0x100ea2d0 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100ea3f0 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ea4b0 
EffectTooltip | &mdash; | 0x90 | 0x0 | 0x100ec7e0 


## Temporary_Hit_Points

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Has_Temporary_Hit_Points | 0x0 | 0x0 | 0x100c7180 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
BeginRound | &mdash; | 0xc | 0x1 | 0x100ec9b0 
TakingDamage2 | &mdash; | 0xc | 0x0 | 0x100e8fd0 
D20Signal | DK_SIG_Spell_End | 0xc | sp-Aid (Cond Ref) | 0x100e9680 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0x4a | 0x0 | 0x100e9150 


## Test

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
BeginRound | &mdash; | 0x0 | 0x1027ad44 | 0x100ed360 


## Thieves Tools

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Has_Thieves_Tools | 0x0 | 0x0 | 0x101044f0 


## Thieves Tools Masterwork

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Has_Thieves_Tools | 0x0 | 0x0 | 0x101044f0 
SkillLevel | DK_SKILL_Disable_Device | 0x0 | 0x0 | 0x10104530 
SkillLevel | DK_SKILL_Open_Lock | 0x0 | 0x0 | 0x10104530 


## Timed-Disappear

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
BeginRound | &mdash; | 0x14 | 0x1 | 0x100ec9b0 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 


## To Hit Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100ffdf0 


## Total Defense

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed030 
ConditionAddPre | &mdash; | Total Defense (Cond Ref) | 0x0 | 0x100ecf30 
GetAC | &mdash; | 0x0 | 0x0 | 0x100e9ce0 (UNQ) 
D20Query | DK_QUE_FightingDefensively | 0x0 | 0x0 | 0x100c7180 
EffectTooltip | &mdash; | 0x4d | 0x0 | 0x100edf10 


## Toughness

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
MaxHP | &mdash; | 0x0 | 0x0 | 0x100fc0b0 (UNQ) 


## Track

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100fb970 (UNQ) 
D20ActionPerform | DK_D20A_TRACK | 0x0 | 0x0 | 0x100fba00 (UNQ) 


## Travel Domain

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Travel Domain (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x1004bc90 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x1004bc90 
D20Query | DK_QUE_Critter_Has_Freedom_of_Movement | 0x0 | 0x0 | 0x1004bd30 (UNQ) 
BeginRound | &mdash; | 0x1 | 0x0 | 0x1004bcf0 (UNQ) 


## Turn Undead

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Turn Undead (Cond Ref) | 0x0 | 0x100ecf60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x1004ace0 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x1004ace0 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x1004ad40 
D20ActionCheck | DK_D20A_TURN_UNDEAD | 0x0 | 0x0 | 0x1004ade0 
D20ActionOnActionFrame | DK_D20A_TURN_UNDEAD | 0x0 | 0x0 | 0x1004aeb0 
D20ActionPerform | &mdash; | 0x1 | 0x0 | 0x009411de 


## Turned

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Turned (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Cowering (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAddPre | &mdash; | Commanded (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAdd | &mdash; | 0xa | 0x0 | 0x100ed110 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed290 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100ed030 
D20Query | DK_QUE_Critter_Is_Afraid | 0x0 | 0x0 | 0x1004ac90 (UNQ) 
D20Signal | DK_SIG_Pack | 0x0 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x0 | 0x0 | 0x100efb20 
D20Query | DK_QUE_Turned | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
Tooltip | &mdash; | 0x55 | 0x0 | 0x100ed150 
ConditionAdd | &mdash; | 0x3 | 0x102734e8 | 0x100ed360 
ConditionAddFromD20StatusInit | &mdash; | 0x3 | 0x102734e8 | 0x100ed360 
ConditionRemove | &mdash; | 0x3 | 0x0 | 0x100ed3a0 
ConditionRemove2 | &mdash; | 0x3 | 0x102734d4 | 0x100ed360 
ConditionRemove2 | &mdash; | 0x3 | 0x0 | 0x1004beb0 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 


## Two Weapon Defense

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Two Weapon Defense (Cond Ref) | 0x0 | 0x100ecf30 
GetAC | &mdash; | 0x0 | 0x0 | 0x100fd120 (UNQ) 


## Two_Weapon

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Two_Weapon (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Two_Weapon_Ranger (Cond Ref) | 0x0 | 0x100ecf30 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100f88c0 (UNQ) 


## Two_Weapon_Ranger

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Two_Weapon_Ranger (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Two_Weapon (Cond Ref) | 0x0 | 0x100ecfa0 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100f8940 (UNQ) 


## Uncanny Dodge

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Uncanny Dodge (Cond Ref) | 0x0 | 0x100ecf30 
GetAC | &mdash; | 0x0 | 0x0 | 0x100f9220 (UNQ) 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | 0x100f92a0 (UNQ) 


## Unconscious

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Unconscious (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Dying (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAddPre | &mdash; | Disabled (Cond Ref) | 0x0 | 0x100ecfa0 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
AbilityScoreLevel | DK_STAT_DEXTERITY | 0x0 | 0x0 | 0x100e7f80 
D20Query | DK_QUE_Helpless | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_SneakAttack | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_CoupDeGrace | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Unconscious | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | 0x100e7fa0 (UNQ) 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0x26 | 0x0 | 0x100ed150 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100e8010 
ConditionRemove2 | &mdash; | 0x0 | 0x0 | 0x100e8090 (UNQ) 
EffectTooltip | &mdash; | 0xa8 | 0x0 | 0x100edf10 


## Unholy Water

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ProjectileCreated | &mdash; | 0x102902a4 | 0x0 | 0x10101310 
ProjectileDestroyed | &mdash; | 0x1 | 0x0 | 0x101013d0 
DealingDamage | &mdash; | 0x1 | 0x0 | 0x10104660 (UNQ) 


## Useable Item X Times Per Day

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x10104cc0 (UNQ) 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x10104ce0 (UNQ) 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
D20ActionPerform | DK_D20A_USE_ITEM | 0x0 | 0x0 | 0x10104d30 (UNQ) 


## UseableItem

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x10100840 (UNQ) 
D20ActionCheck | DK_D20A_USE_ITEM | 0x0 | 0x0 | 0x10100b60 (UNQ) 


## UseableMagicStaff

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x10100cf0 (UNQ) 


## Venom_Immunity_Druid

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Venom_Immunity_Druid (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Poisoned (Cond Ref) | 0x0 | 0x100f9150 (UNQ) 


## Weapon Bane

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0x0 | 0x0 | 0x101024a0 (UNQ) 
DealingDamage | &mdash; | 0x4 | 0x0 | 0x100edfb0 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x101023f0 (UNQ) 
ProjectileCreated | &mdash; | 0x10290714 | 0x0 | 0x10101310 
ProjectileDestroyed | &mdash; | 0x1 | 0x0 | 0x101013d0 
DealingDamage2 | &mdash; | 0x10290704 | 0x0 | 0x10101450 
WeaponGlowType | &mdash; | 0x3 | 0x0 | 0x100edf40 


## Weapon Chaotic

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100ffc30 (UNQ) 
DealingDamage | &mdash; | 0x24 | 0x0 | 0x100edfb0 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
DealingDamage2 | &mdash; | 0x1029060c | 0x0 | 0x10101450 
ConditionAddFromD20StatusInit | &mdash; | 0x111 | 0x1 | 0x100ef540 
SkillLevel | &mdash; | 0x111 | 0x1 | 0x100ef640 
ToHitBonus2 | &mdash; | 0x111 | 0x1 | 0x100ef780 
SaveThrowLevel | &mdash; | 0x111 | 0x1 | 0x100ef6e0 
MaxHP | &mdash; | 0x111 | 0x1 | 0x100ef820 
GetLevel | &mdash; | 0x111 | 0x1 | 0x100ef8b0 
WeaponGlowType | &mdash; | 0x4 | 0x0 | 0x100edf40 


## Weapon Defending Bonus

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddFromD20StatusInit | &mdash; | 0x0 | 0x0 | 0x10262530 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x10101a40 (UNQ) 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x10101ad0 (UNQ) 
DealingDamage | &mdash; | 0x4 | 0x0 | 0x100edfb0 
GetAC | &mdash; | 0x0 | 0x0 | 0x10101b60 (UNQ) 
D20Query | DK_QUE_Masterwork | 0x0 | 0x0 | 0x10102760 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x10101be0 (UNQ) 
WeaponGlowType | &mdash; | 0x1 | 0x0 | 0x100edf40 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 


## Weapon Disruption

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage2 | &mdash; | 0x0 | 0x0 | 0x10102550 (UNQ) 


## Weapon Enhancement Bonus

Arguments: 5

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100ffdf0 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100ffe90 
DealingDamage | &mdash; | 0x4 | 0x0 | 0x100edfb0 
D20Query | DK_QUE_Item_Has_Enhancement_Bonus | 0x0 | 0x0 | 0x100ff6f0 
D20Query | DK_QUE_Masterwork | 0x0 | 0x0 | 0x10102760 
WeaponGlowType | &mdash; | 0x1 | 0x0 | 0x100edf40 
D20Signal | DK_SIG_Item_Remove_Enhancement | 0x0 | 0x0 | 0x100ff690 


## Weapon Flame Tongue

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0xa | 0x0 | 0x100ff7f0 
DealingDamage | &mdash; | 0x4 | 0x0 | 0x100edfb0 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x10102650 
D20ActionPerform | DK_D20A_ACTIVATE_DEVICE_SPELL | 0x0 | 0x0 | 0x101027c0 
NewDay | DK_NEWDAY_REST | 0x1 | 0x0 | 0x100ed130 


## Weapon Flaming

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0xa | 0x0 | 0x100ff730 
DealingDamage | &mdash; | 0x4 | 0x0 | 0x100edfb0 
ProjectileCreated | &mdash; | 0x10290784 | 0x0 | 0x10101310 
ProjectileDestroyed | &mdash; | 0x1 | 0x0 | 0x101013d0 
WeaponGlowType | &mdash; | 0x6 | 0x0 | 0x100edf40 


## Weapon Flaming Burst

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0xa | 0x0 | 0x100ff7f0 
DealingDamage | &mdash; | 0x4 | 0x0 | 0x100edfb0 
ProjectileCreated | &mdash; | 0x10290784 | 0x0 | 0x10101310 
ProjectileDestroyed | &mdash; | 0x1 | 0x0 | 0x101013d0 
DealingDamage2 | &mdash; | 0x102906dc | 0x0 | 0x101014c0 
WeaponGlowType | &mdash; | 0x6 | 0x0 | 0x100edf40 


## Weapon Frost

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0x8 | 0x0 | 0x100ff730 
DealingDamage | &mdash; | 0x1004 | 0x0 | 0x100edfb0 
ProjectileCreated | &mdash; | 0x10290764 | 0x0 | 0x10101310 
ProjectileDestroyed | &mdash; | 0x1 | 0x0 | 0x101013d0 
WeaponGlowType | &mdash; | 0x5 | 0x0 | 0x100edf40 


## Weapon Holy

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100ffa50 (UNQ) 
DealingDamage | &mdash; | 0xc | 0x0 | 0x100edfb0 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
DealingDamage2 | &mdash; | 0x10290674 | 0x0 | 0x10101450 
ConditionAddFromD20StatusInit | &mdash; | 0x111 | 0x8 | 0x100ef540 
SkillLevel | &mdash; | 0x111 | 0x8 | 0x100ef640 
ToHitBonus2 | &mdash; | 0x111 | 0x8 | 0x100ef780 
SaveThrowLevel | &mdash; | 0x111 | 0x8 | 0x100ef6e0 
MaxHP | &mdash; | 0x111 | 0x8 | 0x100ef820 
GetLevel | &mdash; | 0x111 | 0x8 | 0x100ef8b0 
WeaponGlowType | &mdash; | 0x7 | 0x0 | 0x100edf40 


## Weapon Icy Burst

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0xc | 0x0 | 0x100ff7f0 
DealingDamage | &mdash; | 0x1000 | 0x0 | 0x100edfb0 
ProjectileCreated | &mdash; | 0x10290764 | 0x0 | 0x10101310 
ProjectileDestroyed | &mdash; | 0x1 | 0x0 | 0x101013d0 
DealingDamage2 | &mdash; | 0x102906b8 | 0x0 | 0x101014c0 
WeaponGlowType | &mdash; | 0x5 | 0x0 | 0x100edf40 


## Weapon Keen

Arguments: 5

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
GetCriticalHitRange | &mdash; | 0x0 | 0x0 | 0x100ffd20 (UNQ) 
D20Query | DK_QUE_Item_Has_Enhancement_Bonus | 0x0 | 0x0 | 0x100ff6f0 
D20Query | DK_QUE_Weapon_Get_Keen_Bonus | 0x0 | 0x0 | 0x100ff670 (UNQ) 
D20Signal | DK_SIG_Item_Remove_Enhancement | 0x0 | 0x0 | 0x100ff690 


## Weapon Lawful

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100ffb40 (UNQ) 
DealingDamage | &mdash; | 0x44 | 0x0 | 0x100edfb0 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
DealingDamage2 | &mdash; | 0x10290630 | 0x0 | 0x10101450 
ConditionAddFromD20StatusInit | &mdash; | 0x111 | 0x2 | 0x100ef540 
SkillLevel | &mdash; | 0x111 | 0x2 | 0x100ef640 
ToHitBonus2 | &mdash; | 0x111 | 0x2 | 0x100ef780 
SaveThrowLevel | &mdash; | 0x111 | 0x2 | 0x100ef6e0 
MaxHP | &mdash; | 0x111 | 0x2 | 0x100ef820 
GetLevel | &mdash; | 0x111 | 0x2 | 0x100ef8b0 
WeaponGlowType | &mdash; | 0x8 | 0x0 | 0x100edf40 


## Weapon Masterwork

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100ff5f0 (UNQ) 
D20Query | DK_QUE_Masterwork | 0x0 | 0x0 | 0x10102760 


## Weapon Mighty Cleaving

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Weapon_Is_Mighty_Cleaving | 0x0 | 0x0 | 0x10102760 


## Weapon Shock

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0x9 | 0x0 | 0x100ff730 
ProjectileCreated | &mdash; | 0x10290744 | 0x0 | 0x10101310 
ProjectileDestroyed | &mdash; | 0x1 | 0x0 | 0x101013d0 
WeaponGlowType | &mdash; | 0x9 | 0x0 | 0x100edf40 


## Weapon Shocking Burst

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0x8 | 0x0 | 0x100ff7f0 
DealingDamage | &mdash; | 0x4 | 0x0 | 0x100edfb0 
ProjectileCreated | &mdash; | 0x10290744 | 0x0 | 0x10101310 
ProjectileDestroyed | &mdash; | 0x1 | 0x0 | 0x101013d0 
DealingDamage2 | &mdash; | 0x10290690 | 0x0 | 0x101014c0 
WeaponGlowType | &mdash; | 0x9 | 0x0 | 0x100edf40 


## Weapon Silver

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0x6 | 0x0 | 0x100edfb0 


## Weapon Unholy

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100ff960 (UNQ) 
DealingDamage | &mdash; | 0x14 | 0x0 | 0x100edfb0 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
DealingDamage2 | &mdash; | 0x10290650 | 0x0 | 0x10101450 
ConditionAddFromD20StatusInit | &mdash; | 0x111 | 0x4 | 0x100ef540 
SkillLevel | &mdash; | 0x111 | 0x4 | 0x100ef640 
ToHitBonus2 | &mdash; | 0x111 | 0x4 | 0x100ef780 
SaveThrowLevel | &mdash; | 0x111 | 0x4 | 0x100ef6e0 
MaxHP | &mdash; | 0x111 | 0x4 | 0x100ef820 
GetLevel | &mdash; | 0x111 | 0x4 | 0x100ef8b0 
WeaponGlowType | &mdash; | 0xa | 0x0 | 0x100edf40 


## Weapon_Finesse

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Weapon_Finesse (Cond Ref) | 0x0 | 0x100ecf60 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100f80c0 (UNQ) 


## Weapon_Focus

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Weapon_Focus (Cond Ref) | 0x0 | 0x100ecf60 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | 0x100f8220 


## Weapon_Specialization

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Weapon_Specialization (Cond Ref) | 0x0 | 0x100ecf60 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100f82a0 (UNQ) 


## Whirlwind_Attack

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Whirlwind_Attack (Cond Ref) | 0x0 | 0x100ecf30 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100f8b70 (UNQ) 


## Wholeness of Body

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Wholeness of Body (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100fb290 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100fb290 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100fb2d0 (UNQ) 
D20ActionPerform | DK_D20A_WHOLENESS_OF_BODY_USE | 0x0 | 0x0 | 0x100fb150 
D20ActionCheck | DK_D20A_WHOLENESS_OF_BODY_USE | 0x0 | 0x0 | 0x100ed250 
D20ActionCheck | DK_D20A_WHOLENESS_OF_BODY_SET | 0x0 | 0x0 | 0x100ed250 
D20ActionOnActionFrame | DK_D20A_WHOLENESS_OF_BODY_USE | 0x0 | 0x0 | 0x100fb450 (UNQ) 


## Wizard

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Wizard (Cond Ref) | 0x0 | 0x100ecf30 
ToHitBonusBase | &mdash; | 0x11 | 0x0 | 0x100fe020 
SaveThrowLevel | DK_SAVE_FORTITUDE | 0x11 | 0x0 | 0x100fe0c0 
SaveThrowLevel | DK_SAVE_REFLEX | 0x11 | 0x0 | 0x100fe0c0 
SaveThrowLevel | DK_SAVE_WILL | 0x11 | 0x0 | 0x100fe070 


## feat_stunning_fist

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | feat_stunning_fist (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100f9820 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100f9820 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | 0x100f9870 (UNQ) 
D20ActionPerform | DK_D20A_STUNNING_FIST | 0x0 | 0x0 | 0x100f9910 (UNQ) 
D20ActionCheck | DK_D20A_STUNNING_FIST | 0x0 | 0x0 | 0x100ed250 
D20ActionCheck | DK_D20A_STUNNING_FIST | 0x0 | 0x0 | 0x100f99b0 (UNQ) 


## sp-Aid

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0x3 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbe00 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbf10 (UNQ) 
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
GetAC | &mdash; | 0x2 | 0x112 | 0x100c6080 (UNQ) 
AbilityScoreLevel | &mdash; | 0x0 | 0x8 | 0x100c60e0 (UNQ) 
AbilityScoreLevel | &mdash; | 0x2 | 0x4 | 0x100c60e0 (UNQ) 
AbilityScoreLevel | &mdash; | 0x1 | 0x2 | 0x100c60e0 (UNQ) 
SaveThrowLevel | &mdash; | 0x4 | 0x112 | 0x100c5490 
TakingDamage | &mdash; | 0xa | 0x4 | 0x100c6020 (UNQ) 
GetAttackDice | &mdash; | 0x0 | 0x112 | 0x100c5ee0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbfa0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc040 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc220 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc240 (UNQ) 
D20Query | DK_QUE_Critter_Has_Condition | sp-Bestow Curse Ability (Cond Ref) | 0x0 | 0x100c43d0 
AbilityScoreLevel | &mdash; | 0x0 | 0xf3 | 0x100c6230 (UNQ) 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
Tooltip | &mdash; | 0x33 | 0x0 | 0x100ed150 
EffectTooltip | &mdash; | 0x6a | 0x0 | 0x100c3f20 (UNQ) 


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
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100c6160 (UNQ) 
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
SaveThrowLevel | &mdash; | 0x4 | 0xf3 | 0x100c61d0 (UNQ) 
AbilityCheckModifier | &mdash; | 0x4 | 0xf3 | 0x100eba70 
SkillLevel | &mdash; | 0x4 | 0xf3 | 0x100c61a0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc2c0 (UNQ) 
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
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | 0x100c6350 (UNQ) 
D20Query | DK_QUE_Critter_Has_Condition | sp-Blink (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
BeginRound | &mdash; | 0xf | 0x0 | 0x100dc100 
GetMoveSpeed | &mdash; | 0x0 | 0x0 | 0x100c6280 (UNQ) 
GetDefenderConcealmentMissChance | &mdash; | 0x0 | 0xfe | 0x100c62d0 (UNQ) 
GetAttackerConcealmentMissChance | &mdash; | 0x14 | 0x0 | 0x100c62a0 (UNQ) 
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
ConditionAdd | &mdash; | 0x11 | 0x0 | 0x100cc300 (UNQ) 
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
RadialMenuEntry | &mdash; | 0x13 | 0x0 | 0x100c6530 (UNQ) 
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
RadialMenuEntry | &mdash; | 0x13 | 0x0 | 0x100c65b0 (UNQ) 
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
D20Query | DK_QUE_IsActionInvalid_CheckAction | sp-Calm Emotions (Cond Ref) | 0x0 | 0x100c6630 (UNQ) 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc420 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc500 (UNQ) 
BeginRound | &mdash; | 0x18 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100c6690 (UNQ) 
ToHitBonus2 | &mdash; | 0x2 | 0x11a | 0x100c40a0 (UNQ) 
DealingDamage | &mdash; | 0x2 | 0x11a | 0x100c40f0 (UNQ) 
SaveThrowLevel | &mdash; | 0x2 | 0x11a | 0x100c4140 
GetAC | &mdash; | 0x2 | 0x11a | 0x100c4190 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc520 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc5b0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc640 (UNQ) 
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
BeginRound | &mdash; | 0x1c | 0x0 | 0x100c6790 (UNQ) 
TakingDamage | &mdash; | 0x0 | 0x0 | 0x100c66d0 (UNQ) 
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
D20Signal | DK_SIG_TouchAttack | 0x1d | 0x0 | 0x100dcb80 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc6d0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc6e0 (UNQ) 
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
ConditionAddPre | &mdash; | sp-Cloudkill-Damage (Cond Ref) | 0x0 | 0x100c68b0 (UNQ) 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Query | DK_QUE_Critter_Has_Condition | sp-Cloudkill-Damage (Cond Ref) | 0x0 | 0x100c43d0 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100c6900 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc820 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc930 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cca00 (UNQ) 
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
D20Query | DK_QUE_Critter_Is_Afraid | 0x0 | 0x0 | 0x100c6b80 (UNQ) 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100c6c00 (UNQ) 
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
TakingDamage2 | &mdash; | 0x2 | 0x0 | 0x100d31f0 (UNQ) 
D20Signal | DK_SIG_Sequence | 0x2 | 0x0 | 0x100d3100 (UNQ) 
D20Signal | DK_SIG_Action_Recipient | 0x2 | 0x0 | 0x100d32b0 (UNQ) 
D20Signal | DK_SIG_Remove_Concentration | 0x2 | 0x0 | 0x100cbab0 
D20Signal | DK_SIG_Killed | 0x2 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x62 | 0x0 | 0x100c3530 (UNQ) 
RadialMenuEntry | &mdash; | 0x2 | 0x0 | 0x100c34c0 (UNQ) 


## sp-Confusion

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100dc0a0 
ConditionAddPre | &mdash; | sp-Calm Emotions (Cond Ref) | 0x0 | 0x100ecf30 
DispelCheck | &mdash; | 0x25 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_AI_Has_Spell_Override | 0x0 | 0x0 | 0x100c6d10 (UNQ) 
D20Query | DK_QUE_Critter_Is_Confused | 0x0 | 0x0 | 0x100c6d60 (UNQ) 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x10262530 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cc800 
BeginRound | &mdash; | 0x25 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100c6dc0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ccb10 (UNQ) 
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
ToHitBonus2 | &mdash; | 0x1 | 0xec | 0x100c6f10 (UNQ) 
DealingDamage | &mdash; | 0x1 | 0xec | 0x100c6f40 (UNQ) 
SaveThrowLevel | &mdash; | 0x1 | 0xec | 0x100c6ee0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ccc30 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ccd80 (UNQ) 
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
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | 0x100c70c0 (UNQ) 
D20Query | DK_QUE_Critter_Has_Condition | sp-Control Plants Entangle (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cce10 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100c4420 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Query | DK_QUE_Is_BreakFree_Possible | 0x0 | 0x0 | 0x100c7180 
ToHitBonus2 | &mdash; | 0x2 | 0xe4 | 0x100c6200 
AbilityScoreLevel | &mdash; | 0x1 | 0xe4 | 0x100c7890 
GetMoveSpeed | &mdash; | 0x0 | 0xe4 | 0x100c7080 (UNQ) 
ObjectEvent | &mdash; | 0x2e | 0x0 | 0x100d3de0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_BreakFree | 0x2e | 0x0 | 0x100d3bc0 (UNQ) 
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
BeginRound | &mdash; | 0x2d | 0x0 | 0x100d3a20 (UNQ) 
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
SkillLevel | &mdash; | 0xa | 0xe2 | 0x100c7140 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cce70 (UNQ) 
BeginRound | &mdash; | 0x31 | 0x0 | 0x100dc100 
BaseCasterLevelMod | &mdash; | 0x31 | 0x1 | 0x100c71a0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ccf80 (UNQ) 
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
ConditionAdd | &mdash; | 0x1 | 0x2 | 0x100c71f0 (UNQ) 
ToHitBonus2 | &mdash; | 0x1 | 0xeb | 0x100c7330 (UNQ) 
DealingDamage | &mdash; | 0x1 | 0xeb | 0x100c7360 (UNQ) 
SaveThrowLevel | &mdash; | 0x1 | 0xeb | 0x100c7300 (UNQ) 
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
ConditionAdd | &mdash; | 0x49 | 0x0 | 0x100dba80 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd0e0 (UNQ) 
BeginRound | &mdash; | 0x4b | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x0 | 0xaa | 0x100c4a90 (UNQ) 
DealingDamage | &mdash; | 0x0 | 0xaa | 0x100c4af0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd100 (UNQ) 
BeginRound | &mdash; | 0x4c | 0x0 | 0x100dc100 
ToHitBonusBase | &mdash; | 0x0 | 0xfa | 0x100c7390 (UNQ) 
AbilityScoreLevel | &mdash; | 0x0 | 0xfa | 0x100c7450 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd230 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd2d0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd370 (UNQ) 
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
AbilityScoreLevel | &mdash; | 0x0 | 0x105 | 0x100c74d0 (UNQ) 
AbilityScoreLevel | &mdash; | 0x2 | 0x105 | 0x100c74d0 (UNQ) 
GetAC | &mdash; | 0x0 | 0x105 | 0x100c4440 
SaveThrowLevel | &mdash; | 0x1 | 0x105 | 0x100c7490 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd4b0 (UNQ) 
BeginRound | &mdash; | 0x58 | 0x0 | 0x100dc100 
BeginRound | &mdash; | 0x58 | 0x0 | 0x100c7510 (UNQ) 
TakingDamage | &mdash; | 0x0 | 0x0 | 0x100c7530 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd5b0 (UNQ) 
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
BeginRound | &mdash; | 0x5c | 0x0 | 0x100d4440 (UNQ) 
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
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | 0x100c79e0 (UNQ) 
D20Query | DK_QUE_Critter_Has_Condition | sp-Entangle On (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cce10 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100c4420 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Query | DK_QUE_Is_BreakFree_Possible | 0x0 | 0x0 | 0x00965e0d 
ToHitBonus2 | &mdash; | 0x2 | 0xe4 | 0x100c6200 
AbilityScoreLevel | &mdash; | 0x1 | 0xe4 | 0x100c7890 
GetMoveSpeedBase | &mdash; | 0x0 | 0xe4 | 0x100c78d0 (UNQ) 
ObjectEvent | &mdash; | 0x5b | 0x0 | 0x100d45e0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_BreakFree | 0x5b | 0x0 | 0x100d4220 (UNQ) 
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
GetDefenderConcealmentMissChance | &mdash; | 0x14 | 0x0 | 0x100c7a00 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd6d0 (UNQ) 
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
SaveThrowLevel | &mdash; | 0x0 | 0x0 | 0x100c7a90 (UNQ) 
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
SkillLevel | &mdash; | 0x0 | 0x11c | 0x100c7ad0 (UNQ) 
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
ReflexThrow | &mdash; | 0x0 | 0x0 | 0x100c7b70 (UNQ) 
TakingDamage | &mdash; | 0x0 | 0x0 | 0x100c7bd0 (UNQ) 
TakingDamage2 | &mdash; | 0x64 | 0x0 | 0x100c7c40 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd7d0 (UNQ) 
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
GetDefenderConcealmentMissChance | &mdash; | 0x0 | 0x0 | 0x100c7da0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d0730 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d08a0 (UNQ) 
D20Query | DK_QUE_Critter_Has_Condition | sp-Frog Tongue Swallowed (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Query | DK_QUE_Is_BreakFree_Possible | 0x0 | 0x0 | 0x100ecf10 
BeginRound | &mdash; | 0xf2 | 0x0 | 0x100de2a0 (UNQ) 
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
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | 0x100c7f00 (UNQ) 
D20Query | DK_QUE_Critter_Is_Immune_Critical_Hits | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Condition | sp-Gaseous Form (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cd8f0 (UNQ) 
BeginRound | &mdash; | 0x6a | 0x0 | 0x100dc100 
TakingDamage | &mdash; | 0xa | 0x4 | 0x100c7fb0 (UNQ) 
GetAC | &mdash; | 0x0 | 0x0 | 0x100c7ec0 (UNQ) 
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
D20Signal | DK_SIG_TouchAttack | 0x6b | 0x0 | 0x100d4a00 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cda00 (UNQ) 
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
SkillLevel | DK_SKILL_Bluff | 0x1e | 0x128 | 0x100c8200 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cdb10 (UNQ) 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 


## sp-Goodberry Tally

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Goodberry (Cond Ref) | 0x0 | 0x100c8240 (UNQ) 
ConditionAddPre | &mdash; | sp-Goodberry Tally (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cdc00 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cdc30 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cdd50 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100dbb30 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cde50 (UNQ) 
BeginRound | &mdash; | 0x79 | 0x0 | 0x100dc100 
ToHitBonus2 | &mdash; | 0x1 | 0xdb | 0x100dd240 (UNQ) 
SaveThrowLevel | &mdash; | 0x1 | 0xdb | 0x100dd2d0 (UNQ) 
SkillLevel | &mdash; | 0x1 | 0xdb | 0x100dd360 (UNQ) 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Killed | 0x79 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0x79 | 0x0 | 0x100cbab0 
RadialMenuEntry | &mdash; | 0x79 | 0x0 | 0x100c8340 (UNQ) 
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
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100c85b0 (UNQ) 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
SkillLevel | &mdash; | 0x4 | 0x115 | 0x100c8530 
ToHitBonus2 | &mdash; | 0x4 | 0x115 | 0x100c8570 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cdeb0 (UNQ) 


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
SaveThrowLevel | &mdash; | 0x1 | 0xae | 0x100c8780 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ce010 (UNQ) 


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
TurnBasedStatusInit | &mdash; | 0x7f | 0x0 | 0x100c88a0 (UNQ) 
TakingDamage | &mdash; | 0x0 | 0x0 | 0x100c87e0 (UNQ) 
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
D20Signal | DK_SIG_TouchAttack | 0x0 | 0x0 | 0x100dc680 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ce170 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100c89c0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ce320 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ce470 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100c8a70 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100dbbd0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ce590 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ce6d0 (UNQ) 
BeginRound | &mdash; | 0x94 | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100c8b30 (UNQ) 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100c8cc0 (UNQ) 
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
TakingDamage2 | &mdash; | 0x95 | 0x0 | 0x100c8d60 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ce800 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100dbc60 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100dbd00 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ce8d0 (UNQ) 
BeginRound | &mdash; | 0x9b | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
TakingDamage | &mdash; | 0x0 | 0x0 | 0x100c8f40 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ce940 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ceb20 (UNQ) 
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
AbilityCheckModifier | &mdash; | 0xa | 0x109 | 0x100c9060 (UNQ) 
SaveThrowLevel | &mdash; | 0xa | 0x109 | 0x100c9020 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cea00 (UNQ) 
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
TYPE_63 | &mdash; | sp-Minor Globe of Invulnerability Hit (Cond Ref) | 0x0 | 0x100c8f90 (UNQ) 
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
D20Query | DK_QUE_Critter_Has_Mirror_Image | 0x0 | 0x0 | 0x100c9160 (UNQ) 
D20Query | DK_QUE_Critter_Has_Condition | sp-Mirror Image (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cbd60 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cec40 (UNQ) 
BeginRound | &mdash; | 0xa1 | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_Mirror_Image_Struck | 0xa1 | 0x0 | 0x100dd3f0 (UNQ) 
D20Signal | DK_SIG_Killed | 0xa1 | 0x0 | 0x100d7620 
D20Signal | DK_SIG_Killed | 0xa1 | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x6d | 0x0 | 0x100c90a0 (UNQ) 
EffectTooltip | &mdash; | 0x35 | 0x0 | 0x100c3dd0 


## sp-Mordenkainens Faithful Hound

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Can_See_Invisible | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ced20 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cedd0 (UNQ) 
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
GetDefenderConcealmentMissChance | &mdash; | 0x0 | 0x0 | 0x100c91a0 (UNQ) 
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
TakingDamage | &mdash; | 0x0 | 0x0 | 0x100c9220 (UNQ) 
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
AbilityScoreLevel | DK_STAT_CHARISMA | 0x0 | 0x0 | 0x100d2ac0 (UNQ) 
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
SkillLevel | DK_SKILL_Bluff | 0x0 | 0x0 | 0x100d2b00 (UNQ) 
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
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100d2bd0 (UNQ) 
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
ToHitBonus2 | &mdash; | 0x1 | 0x0 | 0x100c9280 (UNQ) 
DealingDamage | &mdash; | 0x1 | 0x0 | 0x100c92d0 (UNQ) 
SaveThrowLevel | &mdash; | 0x1 | 0x0 | 0x100c9320 (UNQ) 
SkillLevel | &mdash; | 0x1 | 0x0 | 0x100c9370 (UNQ) 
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
D20Signal | DK_SIG_TouchAttack | 0xab | 0x0 | 0x100c9410 (UNQ) 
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
TakingDamage2 | &mdash; | 0xad | 0x0 | 0x100c9580 (UNQ) 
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
TakingDamage | &mdash; | 0xa | 0x4 | 0x100dd4d0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ceef0 (UNQ) 
BeginRound | &mdash; | 0xae | 0x0 | 0x100dc100 
TakingDamage | &mdash; | 0x0 | 0x0 | 0x100dd6b0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d2e30 (UNQ) 
SpellResistanceMod | &mdash; | 0x13b8 | 0x0 | 0x100d2e50 (UNQ) 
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
TakingDamage2 | &mdash; | 0xad | 0x0 | 0x100d2ca0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cf070 (UNQ) 
AbilityScoreLevel | DK_STAT_STRENGTH | 0x2 | 0x110 | 0x100c9760 
AbilityScoreLevel | DK_STAT_CONSTITUTION | 0x2 | 0x110 | 0x100c9760 
SaveThrowLevel | DK_SAVE_WILL | 0x1 | 0x110 | 0x100c9790 (UNQ) 
GetAC | &mdash; | 0x2 | 0x110 | 0x100c97c0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cf110 (UNQ) 


## sp-Ray of Enfeeblement

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xb1 | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cf260 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100dbd90 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cf340 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100c99e0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cf460 (UNQ) 
BeginRound | &mdash; | 0xbd | 0x0 | 0x100dc100 
TakingDamage | &mdash; | 0x0 | 0x0 | 0x100c9aa0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cf560 (UNQ) 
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
AbilityScoreLevel | &mdash; | 0x0 | 0xff | 0x100ca440 (UNQ) 
AbilityScoreLevel | &mdash; | 0x2 | 0xff | 0x100ca440 (UNQ) 
TakingDamage | &mdash; | 0x5 | 0x0 | 0x100ca3f0 (UNQ) 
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
D20Signal | DK_SIG_Magical_Item_Deactivate | 0x0 | 0x0 | 0x100c35f0 (UNQ) 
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
D20Query | DK_QUE_CanBeAffected_PerformAction | sp-Sanctuary (Cond Ref) | 0x0 | 0x100c9c60 (UNQ) 
D20Query | DK_QUE_CanBeAffected_ActionFrame | sp-Sanctuary (Cond Ref) | 0x0 | 0x100c9e90 (UNQ) 
D20Query | DK_QUE_Critter_Has_Condition | sp-Sanctuary (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Signal | DK_SIG_Spell_Sanctuary_Attempt_Save | 0x0 | 0x0 | 0x100ca140 (UNQ) 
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
TakingDamage | &mdash; | 0x0 | 0x0 | 0x100ca4a0 (UNQ) 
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
D20Signal | DK_SIG_TouchAttack | 0xc7 | 0x0 | 0x100dd8f0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cf760 (UNQ) 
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
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | 0x100ca4f0 (UNQ) 
D20Query | DK_QUE_Critter_Has_Condition | sp-Silence Hit (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ca4d0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cf880 (UNQ) 
BeginRound | &mdash; | 0xcb | 0x0 | 0x100dc100 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_QUE_SneakAttack | 0x0 | 0x0 | 0x0096443b (UNQ) 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | 0x100dda90 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cf920 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cfa40 (UNQ) 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ca620 (UNQ) 
GetMoveSpeedBase | &mdash; | 0x0 | 0x101 | 0x100ca5e0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d0960 (UNQ) 
BeginRound | &mdash; | 0xfb | 0x0 | 0x100d7450 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cfaf0 (UNQ) 
BeginRound | &mdash; | 0xce | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ca740 (UNQ) 
GetMoveSpeedBase | &mdash; | 0x0 | 0xad | 0x100cabc0 
GetAC | &mdash; | 0x0 | 0xad | 0x100c4440 
ToHitBonus2 | &mdash; | 0x1 | 0xad | 0x100c58a0 
SaveThrowLevel | &mdash; | 0x1 | 0xad | 0x100c5a80 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cfb10 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ca7a0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cfc30 (UNQ) 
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
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | 0x100ca8c0 (UNQ) 
GetDefenderConcealmentMissChance | &mdash; | 0x0 | 0x0 | 0x100ca920 (UNQ) 
ToHitBonus2 | &mdash; | 0x2 | 0x102 | 0x100c58a0 
DealingDamage | &mdash; | 0x2 | 0x102 | 0x100c5990 
TakingDamage | &mdash; | 0x0 | 0x102 | 0x100ca9a0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cfd50 (UNQ) 
BeginRound | &mdash; | 0xd5 | 0x0 | 0x100dc100 
D20Query | DK_QUE_Critter_Has_Spell_Resistance | 0x0 | 0x0 | 0x100ca9f0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
SpellResistanceMod | &mdash; | 0x13b8 | 0x0 | 0x100caa30 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cfe70 (UNQ) 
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
D20Signal | DK_SIG_Combat_Critter_Moved | 0x0 | 0x0 | 0x100caa70 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cff90 (UNQ) 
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
D20Signal | DK_SIG_Combat_Critter_Moved | 0x0 | 0x0 | 0x100cac00 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cfdb0 (UNQ) 
BeginRound | &mdash; | 0xdc | 0x0 | 0x100dc100 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
SpellImmunityCheck | &mdash; | 0x0 | 0x0 | 0x100ed650 
ToHitBonus2 | &mdash; | 0x0 | 0x65 | 0x100cadd0 (UNQ) 
DealingDamage | &mdash; | 0x0 | 0x65 | 0x100cad50 (UNQ) 
GetCriticalHitRange | &mdash; | 0x0 | 0x0 | 0x100cae70 (UNQ) 
GetCriticalHitExtraDice | &mdash; | 0x0 | 0x0 | 0x100caea0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d00b0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100caed0 (UNQ) 
BeginRound | &mdash; | 0xde | 0x0 | 0x100dc100 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed0b0 (UNQ) 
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
BeginRound | &mdash; | 0xdf | 0x0 | 0x100d6850 (UNQ) 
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
TakingDamage | &mdash; | 0xa | 0x80 | 0x100ddb90 (UNQ) 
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
D20Query | DK_QUE_Critter_Is_AIControlled | 0x0 | 0x0 | 0x100cb150 (UNQ) 
D20Query | DK_QUE_Critter_Is_Charmed | 0x0 | 0x0 | 0x100cb1a0 (UNQ) 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d01d0 (UNQ) 
BeginRound | &mdash; | 0xe1 | 0x0 | 0x100cb1f0 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d0280 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100cba10 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d0310 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d0340 (UNQ) 
BeginRound | &mdash; | 0xe4 | 0x0 | 0x100dc100 
GetAC | &mdash; | 0x9 | 0xde | 0x100c4440 
AbilityScoreLevel | &mdash; | 0x1 | 0xde | 0x100cb2e0 (UNQ) 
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
ToHitBonus2 | &mdash; | 0x14 | 0xfb | 0x100ddd20 (UNQ) 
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
DealingDamage2 | &mdash; | 0xe8 | 0x0 | 0x100cb480 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d03d0 (UNQ) 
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
TurnBasedStatusInit | &mdash; | 0xf5 | 0x0 | 0x100cb910 (UNQ) 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d04c0 (UNQ) 
BeginRound | &mdash; | 0xea | 0x0 | 0x100dc100 
ObjectEvent | &mdash; | 0x0 | 0x0 | 0x100d6d70 
D20Signal | DK_SIG_Web_Burning | 0xea | 0x0 | 0x100ddf40 (UNQ) 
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
GetMoveSpeedBase | &mdash; | 0x0 | 0xe6 | 0x100cb5a0 (UNQ) 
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
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | 0x100cb760 (UNQ) 
D20Query | DK_QUE_Critter_Has_Condition | sp-Web On (Cond Ref) | 0x0 | 0x100c43d0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
D20Query | DK_QUE_Is_BreakFree_Possible | 0x0 | 0x0 | 0x00965e0d 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d05f0 (UNQ) 
ToHitBonus2 | &mdash; | 0x2 | 0xe6 | 0x100cb6b0 (UNQ) 
AbilityScoreLevel | &mdash; | 0x1 | 0xe6 | 0x100cb650 (UNQ) 
GetMoveSpeedBase | &mdash; | 0x0 | 0xe6 | 0x100cb700 (UNQ) 
ObjectEvent | &mdash; | 0xeb | 0x0 | 0x100d6d70 
TakingDamage2 | &mdash; | 0xeb | 0x0 | 0x100cb7d0 
D20Signal | DK_SIG_Dismiss_Spells | 0x1 | 0x0 | 0x100de3f0 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_BreakFree | 0xeb | sp-Web Off (Cond Ref) | 0x100d69f0 
D20Signal | DK_SIG_Spell_End | 0xeb | sp-Web (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xeb | 0x0 | 0x100cbab0 
Tooltip | &mdash; | 0x65 | 0x0 | 0x100ed150 
RadialMenuEntry | &mdash; | 0xeb | 0x0 | 0x100cb4f0 (UNQ) 
EffectTooltip | &mdash; | 0x91 | 0x0 | 0x100c3dd0 


## sp-Wind Wall

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DispelCheck | &mdash; | 0xed | 0x0 | 0x100db690 
ImmunityTrigger | DK_IMMUNITY_SPELL | 0xa | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Spell_Active | 0x0 | 0x0 | 0x100d3620 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100d0610 (UNQ) 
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
GetDefenderConcealmentMissChance | &mdash; | 0x1e | 0x0 | 0x100cb850 (UNQ) 
D20Signal | DK_SIG_Teleport_Prepare | 0x0 | 0x0 | 0x100dbec0 
D20Signal | DK_SIG_Teleport_Reconnect | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Spell_End | 0xee | sp-Wind Wall (Cond Ref) | 0x100d75d0 
D20Signal | DK_SIG_Killed | 0xee | 0x0 | 0x100cbab0 
EffectTooltip | &mdash; | 0x59 | 0x0 | 0x100c3dd0 


