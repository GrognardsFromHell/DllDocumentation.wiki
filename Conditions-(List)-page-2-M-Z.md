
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
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100fcf50** 
D20Signal | DK_SIG_Attack_Made | 0x0 | 0x0 | **0x100fd030** 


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
GetAC | &mdash; | 0xc | 0x0 | **0x100fedd0** 
SaveThrowLevel | DK_SAVE_FORTITUDE | 0xc | 0x0 | 0x100fe070 
SaveThrowLevel | DK_SAVE_REFLEX | 0xc | 0x0 | 0x100fe070 
SaveThrowLevel | DK_SAVE_WILL | 0xc | 0x0 | 0x100fe070 


## Monster Banshee Charisma Drain

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Banshee Charisma Drain (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage2 | &mdash; | 0x0 | 0x0 | **0x100f67d0** 


## Monster Bonus Damage

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Bonus Damage (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100f6960** 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x1 | 0x0 | 0x100efdf0 


## Monster Carrion Crawler

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Carrion Crawler (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage2 | &mdash; | 0x0 | 0x0 | **0x100f70a0** 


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
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100f6930** 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 


## Monster Energy Immunity

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Energy Immunity (Cond Ref) | 0x0 | 0x100ecf30 
TakingDamage2 | &mdash; | 0x0 | 0x0 | **0x100f7220** 
D20Query | DK_QUE_AI_Fireball_OK | 0x0 | 0x0 | 0x100f72b0 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 


## Monster Energy Resistance

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Energy Immunity (Cond Ref) | 0x0 | 0x100ecf30 
TakingDamage2 | &mdash; | 0x0 | 0x0 | **0x100f7260** 
D20Query | DK_QUE_AI_Fireball_OK | 0x0 | 0x0 | 0x100f72b0 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x1 | 0x0 | 0x100efdf0 


## Monster Fast Healing

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
BeginRound | &mdash; | 0x0 | 0x0 | **0x100f7aa0** 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 


## Monster Fire Bats

Arguments: 6

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Fire Bats (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage2 | &mdash; | 0x0 | 0x0 | **0x100f6a70** 
BeginRound | &mdash; | 0x0 | 0x0 | **0x100f6c80** 
D20Signal | DK_SIG_Pack | 0x2 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x2 | 0x0 | 0x100efb20 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100f6fb0 
D20Query | DK_QUE_AOOPossible | 0x0 | 0x0 | 0x100f6f80 
Tooltip | &mdash; | 0x13b5 | 0x0 | **0x100f6e80** 


## Monster Hooting Fungi

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TakingDamage2 | &mdash; | 0x0 | 0x0 | **0x100f7910** 


## Monster Incorporeal

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
TakingDamage2 | &mdash; | 0x0 | 0x0 | **0x100f7a20** 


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
TakingDamage2 | &mdash; | 0x0 | 0x0 | **0x100f7670** 
D20Query | DK_QUE_Critter_Has_No_Con_Score | 0x0 | 0x0 | 0x100c7180 


## Monster Lamia

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage2 | &mdash; | 0x0 | 0x0 | **0x100f77b0** 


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
DealingDamage2 | &mdash; | 0x0 | 0x0 | **0x100f7110** 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x0 | 0x0 | 0x100efdf0 
D20Query | DK_SIG_Verify_Obj_Conditions | 0x1 | 0x0 | 0x100efdf0 


## Monster Melee Paralysis No Elf

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Melee Paralysis No Elf (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage2 | &mdash; | 0x0 | 0x0 | **0x100f71d0** 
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
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100f7a40** 
D20Query | DK_QUE_Play_Critical_Hit_Anim | 0x0 | 0x0 | **0x100f7a70** 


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
TakingDamage2 | &mdash; | 0x0 | 0x0 | **0x100f7490** 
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
TakingDamage2 | &mdash; | 0x0 | 0x0 | **0x100f73e0** 
D20Query | DK_QUE_AI_Fireball_OK | 0x0 | 0x0 | 0x100c7180 


## Monster Smiting

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Smiting (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100f76c0** 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100f7790 


## Monster Special Fade Out

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Monster Special Fade Out (Cond Ref) | 0x0 | 0x100ecf30 
TakingDamage2 | &mdash; | 0x0 | 0x0 | 0x100edee0 
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | **0x100f7b30** 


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
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | **0x100f7550** 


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
DealingDamage2 | &mdash; | 0x0 | 0x0 | **0x100f69a0** 
BeginRound | &mdash; | 0x0 | 0x0 | **0x100f6ab0** 
D20Signal | DK_SIG_Pack | 0x2 | 0x0 | 0x100ef9d0 
D20Signal | DK_SIG_Unpack | 0x2 | 0x0 | 0x100efb20 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100f6fb0 
GetAC | &mdash; | 0x2 | 0x0 | **0x100f6ff0** 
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
TakingDamage2 | &mdash; | 0xa | 0x8 | **0x100fde00** 


## Monster Superior Two Weapon Fighting

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100f7870** 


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
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | **0x100fddb0** 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100eb500** 
ConditionAddPre | &mdash; | NSDiseased (Cond Ref) | 0x0 | 0x100eb1b0 
BeginRound | &mdash; | 0x0 | 0x0 | **0x100eb3f0** 
NewDay | DK_NEWDAY_CALENDARICAL | 0x0 | 0x0 | **0x100eb310** 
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
D20Signal | DK_SIG_Broadcast_Action | 0x0 | 0x0 | **0x100fadf0** 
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
BeginRound | &mdash; | 0x5 | 0x0 | **0x100e9490** 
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
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | **0x100ec8c0** 


## Perm Negative Level

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100eb6a0** 
SkillLevel | &mdash; | 0x10b | 0x0 | 0x100ef640 
ToHitBonus2 | &mdash; | 0x10b | 0x0 | 0x100ef780 
SaveThrowLevel | &mdash; | 0x10b | 0x0 | 0x100ef6e0 
MaxHP | &mdash; | 0x10b | 0x0 | 0x100ef820 
GetLevel | &mdash; | 0x10b | 0x0 | 0x100ef8b0 
D20Signal | DK_SIG_Experience_Awarded | 0x0 | 0x0 | **0x100eb760** 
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
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100fad20** 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100fad90** 


## Poisoned

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Heal (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAddPre | &mdash; | sp-Neutralize Poison (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAddPre | &mdash; | 0x0 | 0x0 | 0x100ea020 
BeginRound | &mdash; | 0x10 | 0x0 | **0x100ea040** 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100e9e50** 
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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100f8410** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100f84c0** 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100f8540** 
D20Signal | DK_SIG_SetPowerAttack | 0x0 | 0x0 | **0x100f8660** 


## Prone

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Prone (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x10262530 
GetAC | &mdash; | 0x0 | 0x0 | **0x100e9de0** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100e9db0** 
D20Query | DK_QUE_ActionAllowed | 0x0 | 0x0 | **0x100e9e20** 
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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x1004ba70** 
D20ActionCheck | DK_D20A_PROTECTIVE_WARD | 0x0 | 0x0 | 0x100ed250 
D20ActionOnActionFrame | DK_D20A_PROTECTIVE_WARD | 0x0 | 0x0 | **0x1004bae0** 


## Protection Domain Ward

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Protection Domain Ward (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage | &mdash; | 0x0 | 0x0 | 0x100ed030 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | **0x1004bb40** 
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
ConditionAddPre | &mdash; | Incubating_Disease (Cond Ref) | 0x0 | **0x100fafb0** 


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
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100fa8d0** 
GetBonusAttacks | &mdash; | 0x0 | 0x0 | **0x100fa920** 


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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x0095c33f** 
GetAC | &mdash; | 0x0 | 0x0 | **0x00945cd4** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x009415da** 
D20Signal | DK_SIG_Attack_Made | 0x0 | 0x0 | **0x00956859** 
BeginRound | &mdash; | 0x1 | 0x0 | 0x0093f88e 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x0093f88e 


## Remove Disease

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Remove Disease (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100fafe0** 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | **0x100fb010** 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100fb070** 
D20ActionPerform | DK_D20A_REMOVE_DISEASE | 0x0 | 0x0 | 0x100fb150 
D20ActionCheck | DK_D20A_REMOVE_DISEASE | 0x0 | 0x0 | **0x100fb180** 
D20ActionOnActionFrame | DK_D20A_REMOVE_DISEASE | 0x0 | 0x0 | **0x100fb1f0** 


## Rend

Arguments: 8

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x1aa7348 | 0x0 | 0x0096812b 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x00940c89** 
BeginRound | &mdash; | 0x0 | 0x0 | **0x00944ff0** 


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
ConditionAddFromD20StatusInit | &mdash; | 0x0 | 0x0 | **0x10100ec0** 
ConditionRemove | &mdash; | 0x0 | 0x0 | **0x10100ef0** 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x101010b0** 
D20ActionPerform | DK_D20A_ACTIVATE_DEVICE_STANDARD | 0x0 | 0x0 | **0x10100f20** 
D20Signal | DK_SIG_Sequence | 0x0 | 0x0 | **0x10100fc0** 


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
GetCriticalHitExtraDice | &mdash; | 0x0 | 0x0 | **0x10104fa0** 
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
SaveThrowLevel | &mdash; | 0x0 | 0x0 | **0x10101280** 


## School Specialization

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
SkillLevel | DK_SKILL_Spellcraft | 0x0 | 0x0 | **0x100febf0** 


## Scribe Scroll

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100fb6a0** 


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
GetAC | &mdash; | 0x0 | 0x0 | **0x10100370** 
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
GetAC | &mdash; | 0x0 | 0x0 | **0x101003f0** 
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
SkillLevel | &mdash; | 0x0 | 0x0 | **0x100fb5f0** 
D20Signal | DK_SIG_Rogue_Skill_Mastery_Init | 0x0 | 0x0 | **0x100fb660** 


## Skill_Focus

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | 0x0 | 0x0 | 0x100ecf60 
ConditionAddPre | &mdash; | Skill_Focus (Cond Ref) | 0x0 | **0x100fac30** 
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100fac80** 
SkillLevel | &mdash; | 0x0 | 0x0 | **0x100facc0** 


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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100f9c50** 
D20ActionPerform | DK_D20A_SMITE_EVIL | 0x0 | 0x0 | **0x100f9d00** 
D20ActionCheck | DK_D20A_SMITE_EVIL | 0x0 | 0x0 | 0x100ed250 


## Smiting_Evil

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Smiting_Evil (Cond Ref) | 0x0 | 0x100ecf30 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100eaf10** 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100eafd0** 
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
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100f9a10** 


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
D20Signal | DK_SIG_Anim_CastConjureEnd | 0x0 | 0x0 | **0x100e9450** 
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
ConditionAdd | &mdash; | 0x0 | 0x0 | **0x100e9310** 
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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x10101660** 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x10101760** 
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
SaveThrowLevel | &mdash; | 0x0 | 0x0 | **0x100faf60** 


## Strength Domain

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Strength Domain (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | 0x100ed110 
NewDay | DK_NEWDAY_REST | 0x1 | 0x0 | 0x100ed110 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x1004bb80** 
D20ActionCheck | DK_D20A_FEAT_OF_STRENGTH | 0x0 | 0x0 | 0x100ed250 
D20ActionOnActionFrame | DK_D20A_FEAT_OF_STRENGTH | 0x0 | 0x0 | **0x1004bbf0** 


## Strength Domain Feat

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Strength Domain Feat (Cond Ref) | 0x0 | 0x100ecf30 
AbilityScoreLevel | DK_STAT_STRENGTH | 0x0 | 0x0 | **0x1004bc50** 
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
ConditionAddPre | &mdash; | Stunned (Cond Ref) | 0x0 | **0x100eae90** 
D20Query | DK_QUE_Critter_Is_Stunned | 0x0 | 0x0 | 0x100c7180 
D20Query | DK_QUE_Helpless | 0x0 | 0x0 | 0x100c7180 
TurnBasedStatusInit | &mdash; | 0x0 | 0x0 | 0x100ed050 
D20Signal | DK_SIG_Initiative_Update | 0x0 | 0x1 | **0x100e9500** 
GetAC | &mdash; | 0x0 | 0x0 | 0x100ed2f0 
ToHitBonusFromDefenderCondition | &mdash; | 0x2 | 0x0 | **0x100eaaf0** 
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
DealingDamage2 | &mdash; | 0x0 | 0x0 | **0x100e8420** 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
BeginRound | &mdash; | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0x13b7 | 0x0 | 0x100ed150 


## Suggestion

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Suggestion (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x1 | 0x0 | **0x100ea850** 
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
DealingDamage2 | &mdash; | 0x0 | 0x0 | **0x10102800** 


## Temp Negative Level

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | sp-Restoration (Cond Ref) | 0x0 | 0x100ecfa0 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100ef540 
NewDay | DK_NEWDAY_CALENDARICAL | 0x0 | 0x0 | **0x100eb620** 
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
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | **0x100ea3f0** 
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
GetAC | &mdash; | 0x0 | 0x0 | **0x100e9ce0** 
D20Query | DK_QUE_FightingDefensively | 0x0 | 0x0 | 0x100c7180 
EffectTooltip | &mdash; | 0x4d | 0x0 | 0x100edf10 


## Toughness

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
MaxHP | &mdash; | 0x0 | 0x0 | **0x100fc0b0** 


## Track

Arguments: 0

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100fb970** 
D20ActionPerform | DK_D20A_TRACK | 0x0 | 0x0 | **0x100fba00** 


## Travel Domain

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Travel Domain (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x1004bc90 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x1004bc90 
D20Query | DK_QUE_Critter_Has_Freedom_of_Movement | 0x0 | 0x0 | **0x1004bd30** 
BeginRound | &mdash; | 0x1 | 0x0 | **0x1004bcf0** 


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
D20Query | DK_QUE_Critter_Is_Afraid | 0x0 | 0x0 | **0x1004ac90** 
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
GetAC | &mdash; | 0x0 | 0x0 | **0x100fd120** 


## Two_Weapon

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Two_Weapon (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Two_Weapon_Ranger (Cond Ref) | 0x0 | 0x100ecf30 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100f88c0** 


## Two_Weapon_Ranger

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Two_Weapon_Ranger (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Two_Weapon (Cond Ref) | 0x0 | 0x100ecfa0 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100f8940** 


## Uncanny Dodge

Arguments: 2

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Uncanny Dodge (Cond Ref) | 0x0 | 0x100ecf30 
GetAC | &mdash; | 0x0 | 0x0 | **0x100f9220** 
SaveThrowLevel | &mdash; | 0x0 | 0x0 | **0x100f92a0** 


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
D20Signal | DK_SIG_HP_Changed | 0x0 | 0x0 | **0x100e7fa0** 
D20Signal | DK_SIG_Killed | 0x0 | 0x0 | 0x100ed030 
Tooltip | &mdash; | 0x26 | 0x0 | 0x100ed150 
D20Signal | DK_SIG_Combat_End | 0x0 | 0x0 | 0x100e8010 
ConditionRemove2 | &mdash; | 0x0 | 0x0 | **0x100e8090** 
EffectTooltip | &mdash; | 0xa8 | 0x0 | 0x100edf10 


## Unholy Water

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ProjectileCreated | &mdash; | 0x102902a4 | 0x0 | 0x10101310 
ProjectileDestroyed | &mdash; | 0x1 | 0x0 | 0x101013d0 
DealingDamage | &mdash; | 0x1 | 0x0 | **0x10104660** 


## Useable Item X Times Per Day

Arguments: 4

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | **0x10104cc0** 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x10104ce0** 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 
D20ActionPerform | DK_D20A_USE_ITEM | 0x0 | 0x0 | **0x10104d30** 


## UseableItem

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x10100840** 
D20ActionCheck | DK_D20A_USE_ITEM | 0x0 | 0x0 | **0x10100b60** 


## UseableMagicStaff

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x10100cf0** 


## Venom_Immunity_Druid

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Venom_Immunity_Druid (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAddPre | &mdash; | Poisoned (Cond Ref) | 0x0 | **0x100f9150** 


## Weapon Bane

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0x0 | 0x0 | **0x101024a0** 
DealingDamage | &mdash; | 0x4 | 0x0 | 0x100edfb0 
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x101023f0** 
ProjectileCreated | &mdash; | 0x10290714 | 0x0 | 0x10101310 
ProjectileDestroyed | &mdash; | 0x1 | 0x0 | 0x101013d0 
DealingDamage2 | &mdash; | 0x10290704 | 0x0 | 0x10101450 
WeaponGlowType | &mdash; | 0x3 | 0x0 | 0x100edf40 


## Weapon Chaotic

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100ffc30** 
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
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x10101a40** 
DealingDamage | &mdash; | 0x0 | 0x0 | **0x10101ad0** 
DealingDamage | &mdash; | 0x4 | 0x0 | 0x100edfb0 
GetAC | &mdash; | 0x0 | 0x0 | **0x10101b60** 
D20Query | DK_QUE_Masterwork | 0x0 | 0x0 | 0x10102760 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x10101be0** 
WeaponGlowType | &mdash; | 0x1 | 0x0 | 0x100edf40 
ItemForceRemove | &mdash; | 0x0 | 0x0 | 0x10104410 


## Weapon Disruption

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage2 | &mdash; | 0x0 | 0x0 | **0x10102550** 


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
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100ffa50** 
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
GetCriticalHitRange | &mdash; | 0x0 | 0x0 | **0x100ffd20** 
D20Query | DK_QUE_Item_Has_Enhancement_Bonus | 0x0 | 0x0 | 0x100ff6f0 
D20Query | DK_QUE_Weapon_Get_Keen_Bonus | 0x0 | 0x0 | **0x100ff670** 
D20Signal | DK_SIG_Item_Remove_Enhancement | 0x0 | 0x0 | 0x100ff690 


## Weapon Lawful

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100ffb40** 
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
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100ff5f0** 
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
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100ff960** 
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
ToHitBonus2 | &mdash; | 0x0 | 0x0 | **0x100f80c0** 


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
DealingDamage | &mdash; | 0x0 | 0x0 | **0x100f82a0** 


## Whirlwind_Attack

Arguments: 1

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Whirlwind_Attack (Cond Ref) | 0x0 | 0x100ecf30 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100f8b70** 


## Wholeness of Body

Arguments: 3

**Dispatcher Hooks:**

Dispatcher Type | Key | Data1 | Data2 | Callback
--- | --- | --- | --- | ---
ConditionAddPre | &mdash; | Wholeness of Body (Cond Ref) | 0x0 | 0x100ecf30 
ConditionAdd | &mdash; | 0x0 | 0x0 | 0x100fb290 
NewDay | DK_NEWDAY_REST | 0x0 | 0x0 | 0x100fb290 
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100fb2d0** 
D20ActionPerform | DK_D20A_WHOLENESS_OF_BODY_USE | 0x0 | 0x0 | 0x100fb150 
D20ActionCheck | DK_D20A_WHOLENESS_OF_BODY_USE | 0x0 | 0x0 | 0x100ed250 
D20ActionCheck | DK_D20A_WHOLENESS_OF_BODY_SET | 0x0 | 0x0 | 0x100ed250 
D20ActionOnActionFrame | DK_D20A_WHOLENESS_OF_BODY_USE | 0x0 | 0x0 | **0x100fb450** 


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
RadialMenuEntry | &mdash; | 0x0 | 0x0 | **0x100f9870** 
D20ActionPerform | DK_D20A_STUNNING_FIST | 0x0 | 0x0 | **0x100f9910** 
D20ActionCheck | DK_D20A_STUNNING_FIST | 0x0 | 0x0 | 0x100ed250 
D20ActionCheck | DK_D20A_STUNNING_FIST | 0x0 | 0x0 | **0x100f99b0** 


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