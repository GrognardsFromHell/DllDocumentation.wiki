Bold callback names indicate the callback is used by a single condition.

## Global

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
AbilityScoreLevel | &mdash; | 0x0 | 0x0 | 0x100ee020 
StatBaseGet | &mdash; | 0x0 | 0x0 | 0x100ee020 
GetAC | &mdash; | 0x0 | 0x0 | **0x100ee050** 
ToHitBonusBase | &mdash; | 0x0 | 0x0 | **0x100ee1b0** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100ee280** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100ee590** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100ee6a0** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100ee610** 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100ee760** 
GetCriticalHitRange | &mdash; | 0x0 | 0x0 | **0x100eeb10** 
GetCriticalHitExtraDice | &mdash; | 0x0 | 0x0 | **0x100eeb60** 
InitiativeMod | &mdash; | 0x0 | 0x0 | **0x100eebb0** 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | **0x100eebf0** 
SkillLevel | &mdash; | 0x0 | 0x0 | **0x100eed20** 
SkillLevel | DK_SKILL_Sleight_of_Hand | 0x0 | 0x0 | 0x100eeee0 
SkillLevel | DK_SKILL_Diplomacy | 0x0 | 0x0 | **0x100eee70** 
SkillLevel | DK_SKILL_Intimidate | 0x0 | 0x0 | 0x100eeee0 
SkillLevel | DK_SKILL_Disable_Device | 0x0 | 0x0 | 0x100eef20 
SkillLevel | DK_SKILL_Perform | 0x0 | 0x0 | **0x100eef70** 
SkillLevel | DK_SKILL_Open_Lock | 0x0 | 0x0 | 0x100eef20 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | **0x100ef2a0** 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100eefc0** 
Tooltip | &mdash; | 0x0 | 0x0 | **0x100eefe0** 
D20Query | DK_QUE_AOOIncurs | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_ActionTriggersAOO | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | **0x100ef060** 
D20Query | DK_QUE_CanBeFlanked | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_WieldedTwoHanded | 0x0 | 0x0 | **0x100ef4b0** 
D20Query | DK_QUE_EnterCombat | 0x0 | 0x0 | 0x100c7180 
GetNumAttacksBase | &mdash; | 0x0 | 0x0 | **0x100efef0** 
GetCritterNaturalAttacksNum | &mdash; | 0x0 | 0x0 | **0x100ef330** 
CurrentHP | &mdash; | 0x0 | 0x0 | **0x100ef360** 
MaxHP | &mdash; | 0x0 | 0x0 | **0x100ef3a0** 
GetLevel | &mdash; | 0x0 | 0x0 | **0x100eed90** 
D20Signal | DK_SIG_Inventory_Update | 0x0 | 0x0 | 0x100ece10 
D20Signal | DK_SIG_Update_Encumbrance | 0x0 | 0x0 | 0x100ece10 
D20Query | DK_QUE_Critter_Is_Encumbered_Light | 0x0 | 0x0 | **0x100ece80** 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100eedd0** 
D20Query | DK_QUE_Is_BreakFree_Possible | 0x0 | 0x0 | 0x100ecf10 
D20Query | DK_QUE_ActionTriggersAOO | 0x0 | 0x0 | 0x100c7180 


## AI Controlled

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_12 | 0xc | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | AI Controlled (Cond Ref) | 0x0 | 0x100fdd00 
D20Query | DK_QUE_Critter_Is_AIControlled | 0x0 | 0x0 | **0x100ec6b0** 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
D20Signal | DK_SIG_Pack | 0x0 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x0 | 0x0 | 0x100efb20 
D20Signal | DK_SIG_Critter_Killed | 0x0 | 0x0 | **0x100ec700** 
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
D20Query | DK_QUE_AOOWillTake | 0x0 | 0x0 | **0x100f8a10** 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100f8af0 
D20Signal | DK_SIG_AOOPerformed | 0x0 | 0x0 | **0x100f8a70** 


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
ConditionAddPre | &mdash; | 0x1e98790 | 0x0 | 0x0096812b 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x00959699** 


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
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x10104990** 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x10104a20** 


## Amulet of Natural Armor

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
GetAC | &mdash; | 0x0 | 0x0 | **0x10104ab0** 


## Animal Companion

Arguments: 5

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100fca90 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100fc170** 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | **0x100fc150** 
D20ActionCheck | DK_D20A_CLASS_ABILITY_SA | 0x0 | 0x0 | **0x100fc2b0** 
D20ActionPerform | DK_D20A_CLASS_ABILITY_SA | 0x0 | 0x0 | **0x100fd4f0** 
D20Signal | DK_SIG_Pack | 0x0 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x0 | 0x0 | 0x100efb20 


## Animal Companion Animal

Arguments: 6

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100fc7c0** 
BeginRound | &mdash; | 0x0 | 0x0 | **0x100fc7f0** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100fc860** 
GetBonusAttacks | &mdash; | 0x0 | 0x0 | **0x100fc8b0** 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | **0x100fc8f0** 
AbilityScoreLevel | DK_STAT_STRENGTH | 0x0 | 0x0 | 0x100fc980 
AbilityScoreLevel | DK_STAT_DEXTERITY | 0x0 | 0x0 | 0x100fc980 
ReflexThrow | &mdash; | 0x0 | 0x0 | **0x100fc9d0** 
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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x1004bde0** 
D20ActionPerform | DK_D20A_ACTIVATE_DEVICE_SPELL | 0x0 | 0x0 | **0x1004be80** 


## Armor Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Armor_Get_AC_Bonus | 0x0 | 0x0 | 0x100fff20 
D20Query | DK_QUE_Armor_Get_Max_DEX_Bonus | 0x0 | 0x0 | 0x100fff90 
D20Query | DK_QUE_Armor_Get_Max_Speed | 0x0 | 0x0 | 0x100fffd0 
GetAC | &mdash; | 0x0 | 0x0 | **0x101001d0** 
GetAC | &mdash; | 0x0 | 0x0 | **0x10100720** 
GetMoveSpeed | &mdash; | 0x0 | 0x0 | **0x10100130** 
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
GetAC | &mdash; | 0x0 | 0x0 | **0x10100250** 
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
AbilityScoreLevel | &mdash; | 0x0 | 0x0 | **0x101011f0** 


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
BeginRound | &mdash; | 0x0 | 0x0 | **0x100f9dc0** 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100ed030 


## Autoend_Turn

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Autoend_Turn (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
D20Query | DK_QUE_Autoend_Turn | 0x0 | 0x0 | 0x100ed0e0 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100fcdf0** 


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
TakingDamage2 | &mdash; | 0x0 | 0x0 | **0x100feba0** 


## Barbarian_Fatigued

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAddPre | &mdash; | Barbarian_Fatigued (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x1028c6fc | 0x100ed360 
ConditionAddFromD20StatusInit | &mdash; | 0x1 | 0x1028c6fc | 0x100ed360 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100eac40** 
AbilityScoreLevel | DK_STAT_STRENGTH | 0x0 | 0x0 | 0x100eac80 
AbilityScoreLevel | DK_STAT_DEXTERITY | 0x0 | 0x0 | 0x100eac80 
Tooltip | &mdash; | 0x13b6 | 0x0 | 0x100ed150 
BeginRound | &mdash; | 0x0 | 0x0 | **0x100eadf0** 
D20Query | DK_QUE_Barbarian_Fatigued | 0x0 | 0x0 | 0x100c7180 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
ConditionRemove | &mdash; | 0x1 | 0x0 | 0x100ed3a0 
ConditionRemove2 | &mdash; | 0x0 | 0x0 | **0x100eae60** 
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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100f95b0** 
D20ActionPerform | DK_D20A_BARBARIAN_RAGE | 0x0 | 0x0 | **0x100f9760** 
D20ActionCheck | DK_D20A_BARBARIAN_RAGE | 0x0 | 0x0 | **0x100f96b0** 


## Barbarian_Raged

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Barbarian_Raged (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Unconscious (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAddPre | &mdash; | Dead (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100eab60** 
ConditionAdd | &mdash; | 0x1 | 0x1028c724 | 0x100ed360 
ConditionAddFromD20StatusInit | &mdash; | 0x1 | 0x1028c724 | 0x100ed360 
AbilityScoreLevel | DK_STAT_STRENGTH | 0x0 | 0x0 | 0x100eabb0 
AbilityScoreLevel | DK_STAT_CONSTITUTION | 0x0 | 0x0 | 0x100eabb0 
SaveThrowLevel | DK_SAVE_WILL | 0x0 | 0x0 | **0x100eabe0** 
GetAC | &mdash; | 0x0 | 0x0 | **0x100eac10** 
Tooltip | &mdash; | 0x13b5 | 0x0 | 0x100ed150 
BeginRound | &mdash; | 0x0 | 0x0 | **0x100ead40** 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Barbarian_Raged | 0x0 | 0x0 | 0x100c7180 
ConditionRemove2 | &mdash; | 0x1 | 0x0 | **0x100eacb0** 
ConditionRemove | &mdash; | 0x1 | 0x0 | 0x100ed3a0 
EffectTooltip | &mdash; | 0x0 | 0x0 | 0x100edf10 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | **0x100eace0** 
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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100fe220** 
D20ActionCheck | DK_D20A_BARDIC_MUSIC | 0x0 | 0x0 | 0x100ed250 
D20ActionCheck | DK_D20A_BARDIC_MUSIC | 0x0 | 0x0 | **0x100fe470** 
D20ActionOnActionFrame | DK_D20A_BARDIC_MUSIC | 0x0 | 0x0 | **0x100fe570** 
BeginRound | &mdash; | 0x0 | 0x0 | **0x100fe820** 
D20Signal | DK_SIG_Sequence | 0x0 | 0x0 | **0x100fe9b0** 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 


## Blindness

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAddPre | &mdash; | Blindness (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | sp-Remove Blindness (Cond Ref) | 0x0 | **0x100ec220** 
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
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | **0x10101eb0** 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x10101ee0** 
D20ActionCheck | DK_D20A_ACTIVATE_DEVICE_FREE | 0x0 | 0x0 | **0x10101f90** 
D20ActionPerform | DK_D20A_ACTIVATE_DEVICE_FREE | 0x0 | 0x0 | **0x10102000** 
BeginRound | &mdash; | 0x0 | 0x0 | **0x101020a0** 
SaveThrowLevel | &mdash; | 0x1 | 0x0 | **0x10102140** 
GetBonusAttacks | &mdash; | 0x0 | 0x0 | **0x10102190** 
GetAC | &mdash; | 0x0 | 0x0 | **0x101021c0** 
ToHitBonus2 | &mdash; | 0x1 | 0x0 | **0x10102200** 
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | **0x10102240** 
GetMoveSpeed | &mdash; | 0x0 | 0x0 | **0x10102280** 
Tooltip | &mdash; | 0x43 | 0x0 | **0x101022f0** 


## Bracers of Archery

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x10104bf0** 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x10104b30** 


## Brawl Opponent

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TakingDamage2 | &mdash; | 0x0 | 0x0 | **0x100ec1e0** 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | 0x100ec170 
D20Signal | DK_SIG_EndTurn | 0x0 | 0x0 | 0x100ec1c0 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100ed030 


## Brawl Player

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Signal | DK_SIG_Broadcast_Action | 0x0 | 0x0 | **0x100ec140** 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | 0x100ec170 
D20Signal | DK_SIG_EndTurn | 0x0 | 0x0 | 0x100ec1c0 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | **0x100ec1b0** 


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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100fb570** 


## Buckler

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x10104da0** 
GetAC | &mdash; | 0x0 | 0x0 | **0x10104ee0** 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed130 
BucklerAcPenalty | &mdash; | 0x0 | 0x0 | **0x10104e40** 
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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100fcad0** 
D20ActionCheck | DK_D20A_CLASS_ABILITY_SA | 0x0 | 0x0 | **0x100fcbf0** 
D20ActionPerform | DK_D20A_CLASS_ABILITY_SA | 0x0 | 0x0 | **0x100fd620** 
D20Signal | DK_SIG_Pack | 0x0 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x0 | 0x0 | 0x100efb20 


## Cast_Defensively

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Cast_Defensively (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ed110 
D20Query | DK_QUE_ActionTriggersAOO | 0x0 | 0x0 | **0x100f8be0** 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100f8c20** 
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | **0x100f8cc0** 
D20Signal | DK_SIG_SetCastDefensively | 0x0 | 0x0 | **0x100f8d60** 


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
GetAC | &mdash; | 0x0 | 0x0 | **0x100e9d80** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100e9d30** 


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
D20Query | DK_QUE_Critter_Is_Charmed | 0x0 | 0x0 | **0x100e8560** 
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
D20Signal | DK_SIG_Dropped_Enemy | 0x0 | 0x0 | **0x100f86b0** 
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
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x10104700** 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x101047c0** 


## Countersong

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Countersong (Cond Ref) | 0x0 | 0x100ea7d0 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed290 
D20Signal | DK_SIG_Bardic_Music_Completed | 0x0 | 0x0 | 0x100ed030 
CountersongSaveThrow | &mdash; | 0x0 | 0x0 | **0x100ea760** 
Tooltip | &mdash; | 0x13b3 | 0x0 | 0x100ea6e0 
EffectTooltip | &mdash; | 0x4e | 0x0 | 0x100edf10 


## Couraged_Aura

Arguments: 5

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Couraged_Aura (Cond Ref) | 0x0 | **0x100eb020** 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100eb0a0** 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
BeginRound | &mdash; | 0x4 | 0x0 | 0x100ed290 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | **0x100eb100** 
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
GetAC | &mdash; | 4294967294 | 0xbb | **0x100ed330** 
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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100fb8e0** 


## Craft Rod

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100fb7c0** 


## Craft Wand

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100fb730** 


## Craft Wand Level Set

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1e8dd00 | 0x0 | 0x0096812b 
D20Query | &mdash; | 0x1e8dd00 | 0x0 | 0x00965e0d 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x0096525a** 


## Craft Wonderous Item

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100fb850** 


## Crossbow

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x10100790** 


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
ConditionAddFromD20StatusInit | &mdash; | 0x0 | 0x0 | **0x10101820** 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
ConditionRemove | &mdash; | 0x0 | 0x0 | 0x100f7790 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x10101960** 
D20ActionPerform | DK_D20A_ACTIVATE_DEVICE_STANDARD | 0x0 | 0x0 | **0x101018f0** 
DealingDamage2 | &mdash; | 0x0 | 0x0 | **0x10101840** 
DealingDamage | &mdash; | 0x4 | 0x0 | 0x100edfb0 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | **0x10101a20** 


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
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | **0x100ea450** 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ea4b0 
EffectTooltip | &mdash; | 0x90 | 0x0 | 0x100ec7e0 


## Damaged

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed030 
ConditionAddPre | &mdash; | Damaged (Cond Ref) | 0x0 | 0x100ecfe0 
D20Query | DK_QUE_SpellInterrupted | 0x0 | 0x0 | **0x100e9c70** 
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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100f8f70** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100f9040** 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100f90c0** 
D20Signal | DK_SIG_DealNormalDamage | 0x0 | 0x0 | **0x100f9120** 


## Deal_Subdual_Damage

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Deal_Subdual_Damage (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100f8da0** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100f8e70** 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100f8ed0** 
D20Signal | DK_SIG_DealNormalDamage | 0x0 | 0x0 | **0x100f8f40** 


## Death Domain

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Death Domain (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
NewDay | DK_NEWDAY_REST | 0x1 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x1004b620** 
D20ActionCheck | DK_D20A_DEATH_TOUCH | 0x0 | 0x0 | 0x100ed250 
D20ActionOnActionFrame | DK_D20A_DEATH_TOUCH | 0x0 | 0x0 | **0x1004b4b0** 


## Defensive Roll

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Defensive Roll (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
TakingDamage2 | &mdash; | 0x0 | 0x0 | **0x100fab50** 
NewDay | DK_NEWDAY_REST | 0x1 | 0x0 | 0x100ed110 


## Deflect_Arrows

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Deflect_Arrows (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
BeginRound | &mdash; | 0x1 | 0x0 | 0x100ed110 
DeflectArrows | &mdash; | 0x0 | 0x0 | **0x100fa2f0** 


## Deflection Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
GetAC | &mdash; | 0x0 | 0x0 | **0x101002e0** 


## Destruction Domain

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Destruction Domain (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
NewDay | &mdash; | 0x1 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x1004b690** 
DestructionDomain | 0x142 | 0x0 | 0x0 | **0x1004b700** 


## Destruction Domain Smite

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Destruction Domain Smite (Cond Ref) | 0x0 | 0x100ecf30 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x1004b750** 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x1004b780** 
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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100faa00** 
D20ActionOnActionFrame | DK_D20A_DETECT_EVIL | 0x0 | 0x0 | **0x100faa90** 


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
BeginRound | &mdash; | 0x0 | 0x0 | **0x100eb530** 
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
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | **0x00967776** 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x0095ca8d** 
ConditionAddPre | &mdash; | 0x1aa82f8 | 0x0 | 0x0096812b 


## Disabled

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Disabled (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Dying (Cond Ref) | 0x0 | 0x100ecfa0 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed080 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | **0x100e8230** 
D20Signal | DK_SIG_Sequence | 0x0 | 0x0 | **0x100e8340** 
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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x0095dacd** 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | **0x0094b0ad** 
D20Query | DK_QUE_ActionTriggersAOO | 0x1 | 0x1 | **0x00968cb6** 
D20Query | &mdash; | 0x0 | 0x0 | **0x0096a13d** 


## Disarmed

Arguments: 8

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1aa6b70 | 0x0 | 0x0096812b 
D20Query | &mdash; | 0x0 | 0x0 | **0x0094c205** 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | **0x00942011** 
D20Signal | &mdash; | 0x0 | 0x0 | **0x0096e9c7** 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x0095810e** 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x00966934** 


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
AbilityScoreLevel | DK_STAT_STRENGTH | 0x35 | 0x0 | **0x100e92e0** 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
EffectTooltip | &mdash; | 0x6e | 0x0 | 0x100ec770 


## Dismiss

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Signal | DK_SIG_Dismiss_Spells | 0x0 | 0x0 | **0x100e95c0** 
D20Signal | DK_SIG_Spell_End | 0x1c | 0x0 | 0x100e9680 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
D20Query | DK_QUE_Critter_Can_Dismiss_Spells | 0x0 | 0x0 | 0x100c93d0 


## Divine Grace

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Divine Grace (Cond Ref) | 0x0 | 0x100ecf30 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | **0x100f9ba0** 


## Divine Might

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1aa3488 | 0x0 | 0x0096812b 
ConditionAdd | &mdash; | 0x1 | 0x0 | **0x00961f2e** 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x00968ee1** 


## Divine Might Bonus

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1aa3c60 | 0x0 | 0x0096812b 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x00952b64** 
BeginRound | &mdash; | 0x0 | 0x0 | 0x009653ef 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x009653ef 
EffectTooltip | &mdash; | 0x51 | 0x0 | **0x0095d1bd** 


## Divine_Health

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Divine_Health (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | 0x0 | 0x0 | **0x100fa880** 


## Dodge

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Dodge (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100f7c90 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100f7c90 
GetAC | &mdash; | 0x0 | 0x0 | **0x100f7cd0** 


## Dominate

Arguments: 5

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ImmunityTrigger | DK_IMMUNITY_12 | 0xc | 0x0 | 0x100ed5a0 
D20Query | DK_QUE_Critter_Has_Condition | Dominate (Cond Ref) | 0x0 | 0x100fdd00 
D20Query | DK_QUE_Critter_Is_Charmed | 0x0 | 0x0 | **0x100ec590** 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ec5e0** 
D20Signal | DK_SIG_Pack | 0x1 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x1 | 0x0 | 0x100efb20 
D20Signal | DK_SIG_Critter_Killed | 0x0 | 0x0 | **0x100ec630** 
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
SaveThrowLevel | DK_SAVE_FORTITUDE | 0x0 | 0x0 | **0x100fd900** 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | **0x100fda70** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100fd930** 
GetAC | &mdash; | 0x0 | 0x0 | 0x100fd9a0 
SkillLevel | DK_SKILL_Appraise | 0x2 | 0x0 | **0x100fda20** 
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | 0x100fdca0 
GetMoveSpeed | &mdash; | 0x14 | 0x8b | **0x100efec0** 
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
Initiative | &mdash; | 0x0 | 0x0 | **0x100ec920** 
AbilityScoreLevel | DK_STAT_DEXTERITY | 0x0 | 0x0 | 0x100e7f80 
D20Query | DK_QUE_Helpless | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_SneakAttack | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_CoupDeGrace | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Unconscious | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_CannotCast | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100ecf10 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | **0x100e80e0** 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
D20Signal | DK_SIG_HealSkill | 0x0 | 0x0 | **0x100e81a0** 
Tooltip | &mdash; | 0x1b | 0x0 | 0x100ed150 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100e8010 
EffectTooltip | &mdash; | 0xa9 | 0x0 | 0x100edf10 


## Elemental Gem

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x10103b90** 
D20ActionPerform | DK_D20A_ACTIVATE_DEVICE_SPELL | 0x0 | 0x0 | **0x10103f40** 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | **0x10103fd0** 
D20Query | DK_QUE_Elemental_Gem_State | 0x0 | 0x0 | **0x10104020** 
D20ActionCheck | DK_D20A_ACTIVATE_DEVICE_FREE | 0x0 | 0x0 | **0x10104080** 
D20ActionPerform | DK_D20A_ACTIVATE_DEVICE_FREE | 0x0 | 0x0 | **0x101040d0** 


## Elemental Resistance

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TakingDamage2 | &mdash; | 0x0 | 0x0 | **0x101015d0** 


## Elemental Resistance per round

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddFromD20StatusInit | &mdash; | 0x0 | 0x0 | 0x10101c90 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
BeginRound | &mdash; | 0x0 | 0x0 | 0x10101c90 
TakingDamage2 | &mdash; | 0x0 | 0x0 | **0x10101cc0** 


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
ConditionAddPre | &mdash; | 0x0 | 0x0 | **0x100ec270** 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ec3a0** 
BeginRound | &mdash; | 0x0 | 0x0 | **0x100ec330** 
SkillLevel | &mdash; | 0x143 | 0x0 | **0x100ec2d0** 
Tooltip | &mdash; | 0x0 | 0x0 | **0x100ec430** 
EffectTooltip | &mdash; | 0x0 | 0x0 | **0x100ec530** 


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
ReflexThrow | &mdash; | 0x0 | 0x0 | **0x100fa3c0** 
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
D20Query | DK_QUE_FailedDecipherToday | 0x0 | 0x0 | **0x100eb9e0** 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100ed030 
D20Signal | DK_SIG_Pack | 0x0 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x0 | 0x0 | 0x100efb20 


## Failed_Copy_Scroll

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Failed_Copy_Scroll | 0x0 | 0x0 | **0x10102ae0** 


## Fallen_Paladin

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100eb7c0** 
ConditionAddPre | &mdash; | Fallen_Paladin (Cond Ref) | 0x0 | 0x100ecf30 
D20Query | DK_QUE_IsFallenPaladin | 0x0 | 0x0 | 0x100c7180 
D20Signal | DK_SIG_Atone_Fallen_Paladin | 0x0 | 0x0 | 0x100ed030 
EffectTooltip | &mdash; | 0xaf | 0x0 | 0x100edf10 


## Familiar Hp Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
MaxHP | &mdash; | 0x0 | 0x0 | **0x10102a00** 
SkillLevel | DK_SKILL_Listen | 0x2 | 0x0 | 0x10102a70 
SkillLevel | DK_SKILL_Spot | 0x2 | 0x0 | 0x10102a70 


## Familiar Save Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SaveThrowLevel | &mdash; | 0x0 | 0x0 | **0x10102970** 
SkillLevel | DK_SKILL_Listen | 0x2 | 0x0 | 0x10102a70 
SkillLevel | DK_SKILL_Spot | 0x2 | 0x0 | 0x10102a70 


## Familiar Skill Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SkillLevel | &mdash; | 0x0 | 0x0 | **0x101028e0** 
SkillLevel | DK_SKILL_Listen | 0x2 | 0x0 | 0x10102a70 
SkillLevel | DK_SKILL_Spot | 0x2 | 0x0 | 0x10102a70 


## Fascinate

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Fascinate (Cond Ref) | 0x0 | 0x100ea7d0 
ConditionAdd | &mdash; | 0x1 | 0x0 | **0x100ea810** 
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
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | **0x100fa510** 


## Favored_Enemy

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100fa660** 
ConditionAddPre | &mdash; | Favored_Enemy (Cond Ref) | 0x0 | 0x100ecf30 
SkillLevel | &mdash; | 0x0 | 0x0 | **0x100fa690** 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100fa780** 


## Feat Expertise

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Feat Expertise (Cond Ref) | 0x0 | 0x100ecf30 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed130 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100f7d60** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100f7e20** 
GetAC | &mdash; | 0x0 | 0x0 | **0x100f7e70** 
D20Signal | DK_SIG_Attack_Made | 0x0 | 0x0 | 0x100f7ed0 
D20Signal | DK_SIG_SetExpertise | 0x0 | 0x0 | **0x100f7f00** 


## Feat_Mobility

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Feat_Mobility (Cond Ref) | 0x0 | 0x100ecf30 
GetAC | &mdash; | 0x0 | 0x0 | **0x100fcdb0** 


## Feinting

Arguments: 5

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Feinting (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100eb860** 
GetACBonus2 | &mdash; | 0x0 | 0x0 | **0x100eb880** 
D20Signal | DK_SIG_EndTurn | 0x0 | 0x0 | **0x100eb900** 
D20Query | DK_QUE_OpponentSneakAttack | 0x0 | 0x0 | **0x100eb950** 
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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100f7f60** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100f8000** 
GetAC | &mdash; | 0x0 | 0x0 | **0x100f8040** 
D20Signal | DK_SIG_Attack_Made | 0x0 | 0x0 | 0x100f7ed0 


## Flatfooted

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Flatfooted (Cond Ref) | 0x0 | 0x100ecf30 
D20Signal | DK_SIG_BeginTurn | 0x0 | 0x0 | 0x100ed030 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100ed030 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | **0x100e9bc0** 
GetAC | &mdash; | 0x0 | 0x0 | **0x100e9c00** 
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
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100f9470** 
GetBonusAttacks | &mdash; | 0x0 | 0x0 | **0x100f9430** 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100f9390** 
D20Query | DK_QUE_WieldedTwoHanded | 0x0 | 0x0 | **0x100f94f0** 


## Fragarach

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x10104190** 
DealingDamage | &mdash; | 0x28 | 0x0 | 0x100edfb0 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x10104290** 
TakingDamage2 | &mdash; | 0x0 | 0x0 | **0x10104330** 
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
SaveThrowLevel | &mdash; | 0x0 | 0x0 | **0x100fdb30** 
SpellDcMod | &mdash; | 0x0 | 0x0 | **0x100fdb70** 
GetAC | &mdash; | 0x0 | 0x0 | 0x100fd9a0 
SkillLevel | DK_SKILL_Hide | 0x0 | 0x0 | 0x100fd8d0 
SkillLevel | DK_SKILL_Listen | 0x2 | 0x0 | 0x100fd9f0 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100fdba0** 
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | 0x100fdca0 
D20Query | DK_QUE_FavoredClass | 0x8 | 0x0 | 0x100fdd00 


## Golden Skull

Arguments: 9

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Signal | DK_SIG_Golden_Skull_Combine | 0x0 | 0x0 | **0x10102b70** 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x10102ed0** 
D20ActionPerform | DK_D20A_ACTIVATE_DEVICE_SPELL | 0x0 | 0x0 | **0x10103a00** 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | **0x10103ae0** 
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
BeginRound | &mdash; | 0x1a | 0x0 | **0x100eab20** 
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
D20Signal | DK_SIG_Dropped_Enemy | 0x0 | 0x0 | **0x100f87d0** 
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
GetNumAttacksBase | &mdash; | 0x0 | 0x0 | **0x0094b887** 


## Greater Two Weapon Fighting Ranger

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1aa8ad0 | 0x0 | 0x0096812b 
ConditionAddPre | &mdash; | 0x1aa2cb0 | 0x0 | 0x0096812b 
GetNumAttacksBase | &mdash; | 0x0 | 0x0 | **0x0095a15c** 


## Greater Weapon Specialization

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1aa7b20 | 0x0 | **0x00964855** 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x0096779e** 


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
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ea880** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100ea8e0** 
SaveThrowLevel | DK_SAVE_FORTITUDE | 0x0 | 0x0 | **0x100ea920** 
Tooltip | &mdash; | 0x52 | 0x0 | 0x100ea6e0 
TakingDamage2 | &mdash; | 0xc | 0x0 | **0x100ea960** 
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
SaveThrowLevel | &mdash; | 0x0 | 0x0 | **0x100fdc00** 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | **0x100fdc30** 
SkillLevel | DK_SKILL_Move_Silently | 0x2 | 0x0 | 0x100fd9f0 
SkillLevel | DK_SKILL_Listen | 0x2 | 0x0 | 0x100fd9f0 
GetMoveSpeedBase | &mdash; | 0x0 | 0x0 | 0x100fdca0 
D20Query | DK_QUE_FavoredClass | 0xf | 0x0 | 0x100fdd00 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100fdc70** 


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
BaseCasterLevelMod | &mdash; | 0x3 | 0x1 | **0x1004b430** 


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
D20Signal | DK_SIG_Sequence | 0x0 | 0x0 | **0x100e9b20** 
D20Query | DK_QUE_HoldingCharge | 0x0 | 0x0 | 0x100c7180 
D20Signal | DK_SIG_TouchAttack | 0x0 | 0x0 | **0x100e9ac0** 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
EffectTooltip | &mdash; | 0x2 | 0x0 | 0x100edf10 


## Holy Water

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ProjectileCreated | &mdash; | 0x102902a4 | 0x0 | 0x10101310 
ProjectileDestroyed | &mdash; | 0x1 | 0x0 | 0x101013d0 
DealingDamage | &mdash; | 0x1 | 0x0 | **0x101045b0** 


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
D20Query | DK_QUE_CanBeFlanked | 0x0 | 0x0 | **0x100f9180** 


## Improved_Critical

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Improved_Critical (Cond Ref) | 0x0 | 0x100ecf30 
GetCriticalHitRange | &mdash; | 0x0 | 0x0 | **0x100f8320** 


## Improved_Evasion

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Improved_Evasion (Cond Ref) | 0x0 | 0x100ecf30 
ReflexThrow | &mdash; | 0x0 | 0x0 | **0x100fa470** 
D20Query | DK_QUE_AI_Fireball_OK | 0x0 | 0x0 | 0x100c7180 


## Improved_Initiative

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Improved_Initiative (Cond Ref) | 0x0 | 0x100ecf30 
InitiativeMod | &mdash; | 0x0 | 0x0 | **0x100f83d0** 


## Improved_Trip

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Improved_Trip (Cond Ref) | 0x0 | 0x100ecf30 
AbilityCheckModifier | &mdash; | 0x0 | 0x0 | **0x100fa430** 


## Improved_Two_Weapon

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Improved_Two_Weapon (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Improved_Two_Weapon_Ranger (Cond Ref) | 0x0 | 0x100ecf30 
GetNumAttacksBase | &mdash; | 0x0 | 0x0 | **0x100fd1c0** 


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
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100eb220** 
ConditionAddPre | &mdash; | Incubating_Disease (Cond Ref) | 0x0 | 0x100eb1b0 
NewDay | DK_NEWDAY_CALENDARICAL | 0x1 | 0x0 | **0x100eb2a0** 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100ea5c0** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100ea5f0** 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100ea630** 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | **0x100ea670** 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100e8710** 
D20Query | DK_QUE_Critter_Is_Invisible | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_AOOIncurs | 0x0 | 0x0 | **0x100e8890** 
D20Query | DK_QUE_AOOWillTake | 0x0 | 0x0 | **0x100e87d0** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100e88d0** 
GetACBonus2 | &mdash; | 0x0 | 0x0 | **0x100e8a80** 
Tooltip | &mdash; | 0x29 | 0x0 | 0x100ed150 
GetDefenderConcealmentMissChance | &mdash; | 0x32 | 0x0 | **0x100e8ca0** 
D20Signal | DK_SIG_Magical_Item_Deactivate | 0x0 | 0x0 | **0x100e8e60** 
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
D20Signal | DK_SIG_Pack | 0x1 | 0x0 | **0x100efc80** 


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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x10101d80** 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 


## Ki Strike

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Ki Strike (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage2 | &mdash; | 0x0 | 0x0 | **0x100faac0** 


## Killed By Death Effect

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
D20Query | DK_QUE_Critter_Has_Condition | Killed By Death Effect (Cond Ref) | 0x0 | **0x100eced0** 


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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100f9ec0** 
D20ActionPerform | DK_D20A_LAY_ON_HANDS_USE | 0x0 | 0x0 | **0x100fa060** 
D20ActionCheck | DK_D20A_LAY_ON_HANDS_USE | 0x0 | 0x0 | 0x100ed250 
D20ActionCheck | DK_D20A_LAY_ON_HANDS_SET | 0x0 | 0x0 | 0x100ed250 
D20ActionOnActionFrame | DK_D20A_LAY_ON_HANDS_USE | 0x0 | 0x0 | **0x100fa0f0** 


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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x1004b7e0** 
D20Query | DK_QUE_RerollAttack | 0x0 | 0x0 | 0x1004b9c0 
D20Query | DK_QUE_RerollSavingThrow | 0x0 | 0x0 | 0x1004b9c0 
D20Query | DK_QUE_RerollCritical | 0x0 | 0x0 | 0x1004b9c0 


## Luck Poison Save Bonus

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SaveThrowLevel | DK_SAVE_FORTITUDE | 0x0 | 0x0 | **0x10101540** 




