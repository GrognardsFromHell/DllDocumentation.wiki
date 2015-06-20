## Feat property bit meaning: (table at 0x102BFD78)

fds|fds
:---|:---
0x00000001 | can gain multiple times
0x00000002 | Not implemented (cannot select)
0x00000004 | Race Automatic Feat
	0x00000008 |Class Automatic Feat
	0x00000010 | Fighter feat
	0x00000020 | Monk 1st lvl
	0x00000040 | Monk 2nd lvl feat
	0x00000080 | Monk 6th lvl feat
	0x00000100 | part of a multiselect feat apparently (though not quite always - Spell Focus seems like an exception - or was it a multiselect?)
	0x00000300 | EWP
	0x00000500 | Imp. Crit
	0x00000900 | MWP
	0x00001100 | Skill Focus
	0x00002100 | Wpn Finesse
	0x00004100 | Wpn Focus
	0x00008100 | Wpn Spec.
	0x00010100 | G. Wpn Focus
	0x00020000 | Wizard Feat (crafting, metamagic etc.)
	0x00040000 | Rogue 10th lvl Feat

## Feat prereq table 
(0x102C07A0) (Co8 / Moebius hacked in some feat properties here in some inaccessible spots...)

Each row (16 ints) belongs to a feat.<br>
Feat prereq row holds up to 8 prereq specifications - a prereq specification is 2 ints, 1st is prereq type and 2nd is prereq arg. See _FeatPrereqsCheck in feat.cpp for meaning.

## Acrobatic

Enum: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
8 | 8 
8 | 8 
8 | 8 
0 | 0 


## Agile

Enum: 1

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Alertness

Enum: 2

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Animal Affinity

Enum: 3

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Armor Proficiency (light)

Enum: 4

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Armor Proficiency (medium)

Enum: 5

**Prereqs:**

Prereq Code | Arg 
--- | ---
1004 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Armor Proficiency (heavy)

Enum: 6

**Prereqs:**

Prereq Code | Arg 
--- | ---
1004 | 1 
1005 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Athletic

Enum: 7

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Augment Summoning

Enum: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
1326 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Blind-fight

Enum: 9

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Brew Potion

Enum: 10

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967294 | 3 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Cleave

Enum: 11

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 13 
1268 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Combat Casting

Enum: 12

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Combat Expertise

Enum: 13

**Prereqs:**

Prereq Code | Arg 
--- | ---
3 | 13 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Craft Magic Arms and Armor

Enum: 14

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967294 | 5 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Craft Rod

Enum: 15

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967294 | 9 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Craft Staff

Enum: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967294 | 12 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Craft Wand

Enum: 17

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967294 | 5 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Craft Wondrous Item

Enum: 18

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967294 | 3 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Deceitful

Enum: 19

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Deft Hands

Enum: 20

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Diehard

Enum: 21

**Prereqs:**

Prereq Code | Arg 
--- | ---
1054 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Diligent

Enum: 22

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Deflect Arrows

Enum: 23

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 13 
1220 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Dodge

Enum: 24

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 13 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Empower Spell

Enum: 25

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Endurance

Enum: 26

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Enlarge Spell

Enum: 27

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Eschew Materials

Enum: 28

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Butterfly Sword)

Enum: 29

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Kukri)

Enum: 30

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (War Fan)

Enum: 31

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Monk Spade)

Enum: 32

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Kama)

Enum: 33

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Tonfa)

Enum: 34

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Siangham)

Enum: 35

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Bastard Sword)

Enum: 36

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
0 | 13 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Dwarven Waraxe)

Enum: 37

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
0 | 13 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Gnome Hooked Hammer)

Enum: 38

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Orc Double Axe)

Enum: 39

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Spike Chain)

Enum: 40

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Dire Flail)

Enum: 41

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Two-bladed Sword)

Enum: 42

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Dwarven Urgrosh)

Enum: 43

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Hand Crossbow)

Enum: 44

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Shuriken)

Enum: 45

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Whip)

Enum: 46

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Repeating Crossbow)

Enum: 47

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Net)

Enum: 48

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Extend Spell

Enum: 49

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Extra Turning

Enum: 50

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967293 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Far Shot

Enum: 51

**Prereqs:**

Prereq Code | Arg 
--- | ---
1267 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Forge Ring

Enum: 52

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967294 | 12 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Great Cleave

Enum: 53

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 13 
1268 | 1 
1011 | 1 
266 | 4 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 


## Great Fortitude

Enum: 54

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Focus (Abjuration)

Enum: 55

**Prereqs:**

Prereq Code | Arg 
--- | ---
1325 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Focus (Conjuration)

Enum: 56

**Prereqs:**

Prereq Code | Arg 
--- | ---
1326 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Focus (Divination)

Enum: 57

**Prereqs:**

Prereq Code | Arg 
--- | ---
1327 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Focus (Enchantment)

Enum: 58

**Prereqs:**

Prereq Code | Arg 
--- | ---
1328 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Focus (Evocation)

Enum: 59

**Prereqs:**

Prereq Code | Arg 
--- | ---
1329 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Focus (Illusion)

Enum: 60

**Prereqs:**

Prereq Code | Arg 
--- | ---
1330 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Focus (Necromancy)

Enum: 61

**Prereqs:**

Prereq Code | Arg 
--- | ---
1331 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Focus (Transmutation)

Enum: 62

**Prereqs:**

Prereq Code | Arg 
--- | ---
1332 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Penetration

Enum: 63

**Prereqs:**

Prereq Code | Arg 
--- | ---
1334 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Two-Weapon Fighting

Enum: 64

**Prereqs:**

Prereq Code | Arg 
--- | ---
1218 | 1 
1 | 19 
266 | 11 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Gauntlet)

Enum: 65

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1417 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Unarmed strike)

Enum: 66

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1418 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Unarmed strike - small being)

Enum: 67

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1419 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Dagger)

Enum: 68

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1420 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Punching Dagger)

Enum: 69

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1421 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Spiked Gauntlet)

Enum: 70

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1422 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Light Mace)

Enum: 71

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1423 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Sickle)

Enum: 72

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1424 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Club)

Enum: 73

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1425 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Shortspear)

Enum: 74

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1426 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Heavy mace)

Enum: 75

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1427 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Morningstar)

Enum: 76

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1428 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Quarterstaff)

Enum: 77

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1429 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Spear)

Enum: 78

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1430 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Light Crossbow)

Enum: 79

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1431 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Dart)

Enum: 80

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1432 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Sling)

Enum: 81

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1433 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Heavy Crossbow)

Enum: 82

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1434 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Javelin)

Enum: 83

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1435 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Throwing Axe)

Enum: 84

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1436 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Light Hammer)

Enum: 85

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1437 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Handaxe)

Enum: 86

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1438 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Light Lance)

Enum: 87

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1439 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Light Pick)

Enum: 88

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1440 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Sap)

Enum: 89

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1441 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Short Sword)

Enum: 90

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1442 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Battleaxe)

Enum: 91

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1443 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Light Flail)

Enum: 92

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1444 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Heavy Lance)

Enum: 93

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1445 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Longsword)

Enum: 94

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1446 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Heavy Pick)

Enum: 95

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1447 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Rapier)

Enum: 96

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1448 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Scimitar)

Enum: 97

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1449 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Trident)

Enum: 98

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1450 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Warhammer)

Enum: 99

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1451 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Falchion)

Enum: 100

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1452 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Heavy Flail)

Enum: 101

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1453 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Glaive)

Enum: 102

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1454 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Greataxe)

Enum: 103

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1455 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Greatclub)

Enum: 104

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1456 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Greatsword)

Enum: 105

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1457 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Guisarme)

Enum: 106

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1458 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Halberd)

Enum: 107

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1459 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Longspear)

Enum: 108

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1460 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Ranseur)

Enum: 109

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1461 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Scythe)

Enum: 110

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1462 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Shortbow)

Enum: 111

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1463 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Composite Shortbow)

Enum: 112

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1464 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Longbow)

Enum: 113

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1465 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Composite Longbow)

Enum: 114

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1466 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Butterfly Sword)

Enum: 115

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1467 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Kukri)

Enum: 116

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1468 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (War Fan)

Enum: 117

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1469 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Monk Spade)

Enum: 118

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1470 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Kama)

Enum: 119

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1471 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Tonfa

Enum: 120

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1472 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Siangham)

Enum: 121

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1473 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Bastard Sword)

Enum: 122

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1474 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Dwarven Waraxe)

Enum: 123

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1475 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Gnome Hooked Hammer)

Enum: 124

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1476 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Orc Double Axe)

Enum: 125

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1477 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Spike Chain)

Enum: 126

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1478 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Dire Flail)

Enum: 127

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1479 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Two-bladed Sword)

Enum: 128

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1480 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Dwarven Urgrosh)

Enum: 129

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1481 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Hand Crossbow)

Enum: 130

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1482 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Shuriken)

Enum: 131

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1483 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Whip)

Enum: 132

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1484 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Repeating Crossbow)

Enum: 133

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1485 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Net)

Enum: 134

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1486 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Grapple)

Enum: 135

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1487 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Ray)

Enum: 136

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1488 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Specialization

Enum: 137

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 12 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Heighten Spell

Enum: 138

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Bull Rush

Enum: 139

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 13 
1268 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Counterspell

Enum: 140

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Gauntlet)

Enum: 141

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 0 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Unarmed strike)

Enum: 142

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Unarmed strike - small being)

Enum: 143

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Dagger)

Enum: 144

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 3 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Punching Dagger)

Enum: 145

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 4 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Spiked Gauntlet)

Enum: 146

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 5 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Light Mace)

Enum: 147

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 6 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Sickle)

Enum: 148

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 7 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Club)

Enum: 149

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 8 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Shortpear)

Enum: 150

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 9 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Heavy mace)

Enum: 151

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 10 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Morningstar)

Enum: 152

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 11 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Quarterstaff)

Enum: 153

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 12 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Spear)

Enum: 154

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 13 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Light Crossbow)

Enum: 155

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 14 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Dart)

Enum: 156

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 15 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Sling)

Enum: 157

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 16 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Heavy Crossbow)

Enum: 158

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 17 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Javelin)

Enum: 159

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 18 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Throwing Axe)

Enum: 160

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 19 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Light Hammer)

Enum: 161

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 20 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Handaxe)

Enum: 162

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 21 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Light Lance)

Enum: 163

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 22 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Light Pick)

Enum: 164

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 23 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Sap)

Enum: 165

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 24 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Short Sword)

Enum: 166

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 25 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Battleaxe)

Enum: 167

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 26 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Light Flail)

Enum: 168

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 27 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Heavy Lance)

Enum: 169

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 28 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Longsword)

Enum: 170

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 29 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Heavy Pick)

Enum: 171

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 30 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Rapier)

Enum: 172

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 31 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Scimitar)

Enum: 173

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 32 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Trident)

Enum: 174

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 33 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Warhammer)

Enum: 175

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 34 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Falchion)

Enum: 176

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 35 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Heavy Flail)

Enum: 177

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 36 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Glaive)

Enum: 178

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 37 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Greataxe)

Enum: 179

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 38 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Greatclub)

Enum: 180

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 39 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Greatsword)

Enum: 181

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 40 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Guisarme)

Enum: 182

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 41 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Halberd)

Enum: 183

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 42 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Longspear)

Enum: 184

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 29 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Ranseur)

Enum: 185

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 44 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Scythe)

Enum: 186

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 45 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Shortbow)

Enum: 187

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 46 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Composite Shortbow)

Enum: 188

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 47 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Longbow)

Enum: 189

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 48 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Composite Longbow)

Enum: 190

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 49 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Butterfly Sword)

Enum: 191

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 50 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Kukri)

Enum: 192

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 51 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (War Fan)

Enum: 193

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 52 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Monk Spade)

Enum: 194

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 53 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Kama)

Enum: 195

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 54 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Tonfa)

Enum: 196

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 55 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Siangham)

Enum: 197

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 56 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Bastard Sword)

Enum: 198

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 57 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Dwarven Waraxe)

Enum: 199

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 58 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Gnome Hooked Hammer)

Enum: 200

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 59 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Orc Double Axe)

Enum: 201

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 60 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Spike Chain)

Enum: 202

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 61 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Dire Flail)

Enum: 203

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 62 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Two-bladed Sword)

Enum: 204

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 63 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Dwarven Urgrosh)

Enum: 205

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 64 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Hand Crossbow)

Enum: 206

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 65 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Shuriken)

Enum: 207

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 66 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Whip)

Enum: 208

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 67 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Repeating Crossbow)

Enum: 209

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 68 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Net)

Enum: 210

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
4294967292 | 69 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Disarm

Enum: 211

**Prereqs:**

Prereq Code | Arg 
--- | ---
3 | 13 
1013 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Feint

Enum: 212

**Prereqs:**

Prereq Code | Arg 
--- | ---
3 | 13 
1013 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Grapple

Enum: 213

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 13 
1220 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Initiative

Enum: 214

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Overrun

Enum: 215

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 13 
1268 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Shield Bash

Enum: 216

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Trip

Enum: 217

**Prereqs:**

Prereq Code | Arg 
--- | ---
3 | 13 
1013 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Two-Weapon Fighting

Enum: 218

**Prereqs:**

Prereq Code | Arg 
--- | ---
1345 | 1 
266 | 6 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Turning

Enum: 219

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967293 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Unarmed Strike

Enum: 220

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Uncanny Dodge

Enum: 221

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Investigator

Enum: 222

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967289 | 5 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Iron Will

Enum: 223

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Leadership

Enum: 224

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Lightning Reflexes

Enum: 225

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Magical Affinity

Enum: 226

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Manyshot

Enum: 227

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 17 
1267 | 1 
1272 | 1 
266 | 6 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Throwing Axe)

Enum: 228

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Light Hammer)

Enum: 229

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Handaxe)

Enum: 230

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Light Lance)

Enum: 231

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Light Pick)

Enum: 232

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Sap)

Enum: 233

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Short Sword)

Enum: 234

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Battleaxe)

Enum: 235

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Light Flail)

Enum: 236

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Heavy Lance)

Enum: 237

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Longsword)

Enum: 238

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Heavy Pick)

Enum: 239

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Rapier)

Enum: 240

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Scimitar)

Enum: 241

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Trident)

Enum: 242

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Warhammer)

Enum: 243

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Falchion)

Enum: 244

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Heavy Flail)

Enum: 245

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Glaive)

Enum: 246

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Greataxe)

Enum: 247

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Greatclub)

Enum: 248

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Greatsword)

Enum: 249

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Guisarme)

Enum: 250

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Halberd)

Enum: 251

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Longspear)

Enum: 252

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Ranseur)

Enum: 253

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Scythe)

Enum: 254

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Shortbow)

Enum: 255

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Composite Shortbow)

Enum: 256

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Longbow)

Enum: 257

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Composite Longbow)

Enum: 258

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Maximize Spell

Enum: 259

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Mobility

Enum: 260

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 13 
1024 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Mounted Archery

Enum: 261

**Prereqs:**

Prereq Code | Arg 
--- | ---
1262 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Mounted Combat

Enum: 262

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Natural Spell

Enum: 263

**Prereqs:**

Prereq Code | Arg 
--- | ---
4 | 13 
10 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Negotiator

Enum: 264

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Nimble Fingers

Enum: 265

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Persuasive

Enum: 266

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Point Blank Shot

Enum: 267

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Power Attack

Enum: 268

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 13 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Precise Shot

Enum: 269

**Prereqs:**

Prereq Code | Arg 
--- | ---
1267 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Quick Draw

Enum: 270

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Quicken Spell

Enum: 271

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Rapid Shot

Enum: 272

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 13 
1267 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Rapid Reload

Enum: 273

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967286 | 0 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Ride-by Attack

Enum: 274

**Prereqs:**

Prereq Code | Arg 
--- | ---
1262 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Run

Enum: 275

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Scribe Scroll

Enum: 276

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967294 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Self Sufficient

Enum: 277

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Shield Proficiency

Enum: 278

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Shot on the Run

Enum: 279

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 13 
1267 | 1 
1024 | 1 
1260 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 


## Silent Spell

Enum: 280

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Simple Weapon Proficiency

Enum: 281

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Alchemy)

Enum: 282

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Animal Empathy)

Enum: 283

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Appraise)

Enum: 284

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Balance)

Enum: 285

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Bluff)

Enum: 286

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Climb)

Enum: 287

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Concentration)

Enum: 288

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Craft)

Enum: 289

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Decipher Script)

Enum: 290

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Diplomacy)

Enum: 291

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Disable Device)

Enum: 292

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Disguise)

Enum: 293

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Escape Artist)

Enum: 294

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Forgery)

Enum: 295

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Gather Information)

Enum: 296

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Handle Animal)

Enum: 297

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Heal)

Enum: 298

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Hide)

Enum: 299

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Innuendo)

Enum: 300

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Intimidate)

Enum: 301

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Intuit Direction)

Enum: 302

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Jump)

Enum: 303

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Knowledge)

Enum: 304

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Listen)

Enum: 305

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Move Silently)

Enum: 306

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Open Lock)

Enum: 307

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Performance)

Enum: 308

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Pick Pocket)

Enum: 309

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Profession)

Enum: 310

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Read Lips)

Enum: 311

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Ride)

Enum: 312

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Scry)

Enum: 313

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Search)

Enum: 314

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Sense Motive)

Enum: 315

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Speak Language)

Enum: 316

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Spellcraft)

Enum: 317

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Spot)

Enum: 318

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Swim)

Enum: 319

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Tumble)

Enum: 320

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Use Device)

Enum: 321

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Use Rope)

Enum: 322

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Survival)

Enum: 323

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Snatch Arrows

Enum: 324

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 15 
1023 | 1 
1220 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Focus (Abjuration)

Enum: 325

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Focus (Conjuration)

Enum: 326

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Focus (Divination)

Enum: 327

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Focus (Enchantment)

Enum: 328

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Focus (Evocation)

Enum: 329

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Focus (Illusion)

Enum: 330

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Focus (Necromancy)

Enum: 331

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Focus (Transmutation)

Enum: 332

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Mastery

Enum: 333

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Penetration

Enum: 334

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spirited Charge

Enum: 335

**Prereqs:**

Prereq Code | Arg 
--- | ---
1262 | 1 
1274 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spring Attack

Enum: 336

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 13 
1024 | 1 
1260 | 1 
266 | 4 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 


## Stealthy

Enum: 337

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Still Spell

Enum: 338

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Stunning Fist

Enum: 339

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 13 
1220 | 1 
4 | 13 
266 | 8 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 


## Sunder

Enum: 340

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 13 
1268 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Toughness

Enum: 341

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Tower Shield Proficiency

Enum: 342

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Track

Enum: 343

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Trample

Enum: 344

**Prereqs:**

Prereq Code | Arg 
--- | ---
1262 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Two-Weapon Fighting

Enum: 345

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 15 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Two-Weapon Defense

Enum: 346

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 15 
1345 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 347

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 0 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 348

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 349

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 350

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 3 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 351

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 4 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 352

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 5 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 353

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 6 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 354

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 7 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 355

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 8 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 356

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 9 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 357

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 10 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 358

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 11 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 359

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 12 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 360

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 13 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 361

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 14 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 362

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 15 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 363

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 16 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 364

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 17 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 365

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 18 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 366

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 19 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 367

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 20 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 368

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 21 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 369

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 22 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 370

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 23 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 371

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 24 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 372

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 25 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 373

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 26 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 374

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 27 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 375

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 28 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 376

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 29 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 377

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 30 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 378

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 31 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 379

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 32 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 380

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 33 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 381

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 34 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 382

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 35 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 383

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 36 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 384

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 37 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 385

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 38 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 386

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 39 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 387

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 40 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 388

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 41 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 389

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 42 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 390

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 43 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 391

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 44 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 392

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 45 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 393

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 46 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 394

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 47 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 395

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 48 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 396

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 49 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 397

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 50 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 398

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 51 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 399

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 52 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 400

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 53 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 401

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 54 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 402

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 55 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 403

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 56 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 404

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 57 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 405

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 58 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 406

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 59 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 407

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 60 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 408

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 61 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 409

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 62 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 410

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 63 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 411

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 64 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 412

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 65 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 413

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 66 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 414

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 67 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 415

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 68 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 416

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 69 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Gauntlet)

Enum: 417

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 0 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Unarmed strike)

Enum: 418

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Unarmed strike - small being)

Enum: 419

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Dagger)

Enum: 420

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 3 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Punching Dagger)

Enum: 421

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 4 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Spiked Gauntlet)

Enum: 422

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 5 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Light Mace)

Enum: 423

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 6 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Sickle)

Enum: 424

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 7 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Club)

Enum: 425

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 8 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Shortspear)

Enum: 426

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 9 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Heavy mace)

Enum: 427

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 10 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Morningstar)

Enum: 428

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 11 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Quarterstaff)

Enum: 429

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 12 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Spear)

Enum: 430

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 13 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Light Crossbow)

Enum: 431

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 14 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Dart)

Enum: 432

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 15 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Sling)

Enum: 433

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 16 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Heavy Crossbow)

Enum: 434

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 17 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Javelin)

Enum: 435

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 18 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Throwing Axe)

Enum: 436

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 19 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Light Hammer)

Enum: 437

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 20 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Handaxe)

Enum: 438

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 21 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Light Lance)

Enum: 439

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 22 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Light Pick)

Enum: 440

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 23 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Sap)

Enum: 441

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 24 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Short Sword)

Enum: 442

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 25 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Battleaxe)

Enum: 443

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 26 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Light Flail)

Enum: 444

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 27 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Heavy Lance)

Enum: 445

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 28 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Longsword)

Enum: 446

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 29 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Heavy Pick)

Enum: 447

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 30 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Rapier)

Enum: 448

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 31 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Scimitar)

Enum: 449

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 32 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Trident)

Enum: 450

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 33 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Warhammer)

Enum: 451

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 34 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Falchion)

Enum: 452

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 35 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Heavy Flail)

Enum: 453

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 36 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Glaive)

Enum: 454

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 37 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Greataxe)

Enum: 455

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 38 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Greatclub)

Enum: 456

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 39 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Greatsword)

Enum: 457

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 40 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Guisarme)

Enum: 458

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 41 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Halberd)

Enum: 459

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 42 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Longspear)

Enum: 460

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 43 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Ranseur)

Enum: 461

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 44 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Scythe)

Enum: 462

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 45 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Shortbow)

Enum: 463

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 46 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Composite Shortbow)

Enum: 464

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 47 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Longbow)

Enum: 465

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 48 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Composite Longbow)

Enum: 466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 49 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Butterfly Sword)

Enum: 467

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 50 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Kukri)

Enum: 468

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 51 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (War Fan)

Enum: 469

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 52 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Monk Spade)

Enum: 470

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 53 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Kama)

Enum: 471

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 54 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Tonfa)

Enum: 472

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 55 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Siangham)

Enum: 473

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 56 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Bastard Sword)

Enum: 474

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 57 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Dwarven Waraxe)

Enum: 475

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 58 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Gnome Hooked Hammer)

Enum: 476

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 59 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Orc Double Axe)

Enum: 477

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 60 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Spike Chain)

Enum: 478

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 61 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Dire Flail)

Enum: 479

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 62 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Two-bladed Sword)

Enum: 480

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 63 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Dwarven Urgrosh)

Enum: 481

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 64 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Hand Crossbow)

Enum: 482

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 65 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Shuriken)

Enum: 483

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 66 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Whip)

Enum: 484

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 67 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Repeating Crossbow)

Enum: 485

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 68 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Net)

Enum: 486

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967292 | 69 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Grapple)

Enum: 487

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Ray)

Enum: 488

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967294 | 1 
266 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Gauntlet)

Enum: 489

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1417 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Unarmed strike)

Enum: 490

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1418 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Unarmed strike - small being)

Enum: 491

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1419 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Dagger)

Enum: 492

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1420 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Punching Dagger)

Enum: 493

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1421 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Spiked Gauntlet)

Enum: 494

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1422 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Light Mace)

Enum: 495

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1423 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Sickle)

Enum: 496

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1424 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Club)

Enum: 497

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1425 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Shortspear)

Enum: 498

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1426 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Heavy mace)

Enum: 499

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1427 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Morningstar)

Enum: 500

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1428 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Quarterstaff)

Enum: 501

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1429 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Spear)

Enum: 502

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1430 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Light Crossbow)

Enum: 503

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1431 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Dart)

Enum: 504

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1432 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Sling)

Enum: 505

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1433 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Heavy Crossbow)

Enum: 506

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1434 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Javelin)

Enum: 507

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1435 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Throwing Axe)

Enum: 508

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1436 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Light Hammer)

Enum: 509

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1437 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Handaxe)

Enum: 510

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1438 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Light Lance)

Enum: 511

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1439 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Light Pick)

Enum: 512

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1440 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Sap)

Enum: 513

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1441 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Short Sword)

Enum: 514

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1442 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Battleaxe)

Enum: 515

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1443 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Light Flail)

Enum: 516

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1444 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Heavy Lance)

Enum: 517

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1445 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Longsword)

Enum: 518

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1446 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Heavy Pick)

Enum: 519

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1447 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Rapier)

Enum: 520

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1448 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Scimitar)

Enum: 521

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1449 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Trident)

Enum: 522

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1450 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Warhammer)

Enum: 523

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1451 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Falchion)

Enum: 524

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1452 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Heavy Flail)

Enum: 525

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1453 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Glaive)

Enum: 526

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1454 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Greataxe)

Enum: 527

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1455 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Greatclub)

Enum: 528

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1456 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Greatsword)

Enum: 529

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1457 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Guisarme)

Enum: 530

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1458 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Halberd)

Enum: 531

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1459 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Longspear)

Enum: 532

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1460 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Ranseur)

Enum: 533

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1461 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Scythe)

Enum: 534

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1462 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Shortbow)

Enum: 535

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1463 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Composite Shortbow)

Enum: 536

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1464 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Longbow)

Enum: 537

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1465 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Composite Longbow)

Enum: 538

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1466 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Butterfly Sword)

Enum: 539

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1467 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Kukri)

Enum: 540

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1468 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (War Fan)

Enum: 541

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1469 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Monk Spade)

Enum: 542

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1470 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Kama)

Enum: 543

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1471 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Tonfa)

Enum: 544

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1472 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Siangham)

Enum: 545

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1473 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Bastard Sword)

Enum: 546

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1474 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Dwarven Waraxe)

Enum: 547

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1475 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Gnome Hooked Hammer)

Enum: 548

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1476 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Orc Double Axe)

Enum: 549

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1477 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Spike Chain)

Enum: 550

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1478 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Dire Flail)

Enum: 551

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1479 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Two-bladed Sword)

Enum: 552

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1480 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Dwarven Urgrosh)

Enum: 553

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1481 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Hand Crossbow)

Enum: 554

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1482 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Shuriken)

Enum: 555

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1483 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Whip)

Enum: 556

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1484 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Repeating Crossbow)

Enum: 557

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1485 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Net)

Enum: 558

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1486 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Grapple)

Enum: 559

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1487 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Whirlwind Attack

Enum: 560

**Prereqs:**

Prereq Code | Arg 
--- | ---
3 | 13 
1013 | 1 
1 | 13 
1024 | 1 
1260 | 1 
266 | 4 
1336 | 1 
4294967295 | 4294967295 


## Barbarian Rage

Enum: 561

**Prereqs:**

Prereq Code | Arg 
--- | ---
7 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Stunning Attacks

Enum: 562

**Prereqs:**

Prereq Code | Arg 
--- | ---
12 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Wholeness of Body

Enum: 563

**Prereqs:**

Prereq Code | Arg 
--- | ---
12 | 7 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Lay on Hands

Enum: 564

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 2 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Smite Evil

Enum: 565

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Remove Disease

Enum: 566

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 6 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Detect Evil

Enum: 567

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Aura of Courage

Enum: 568

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 3 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Divine Health

Enum: 569

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 3 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Divine Grace

Enum: 570

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 2 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Special Mount

Enum: 571

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 5 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Code of Conduct

Enum: 572

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Associates

Enum: 573

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Defensive Roll

Enum: 574

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 19 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Turn Undead

Enum: 575

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967293 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Rebuke Undead

Enum: 576

**Prereqs:**

Prereq Code | Arg 
--- | ---
9 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Domain Power

Enum: 577

**Prereqs:**

Prereq Code | Arg 
--- | ---
9 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spontaneous Casting Cure

Enum: 578

**Prereqs:**

Prereq Code | Arg 
--- | ---
9 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spontaneous Casting Inflict

Enum: 579

**Prereqs:**

Prereq Code | Arg 
--- | ---
9 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Combat Reflexes

Enum: 580

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency All

Enum: 581

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Simple Weapon Proficiency Druid

Enum: 582

**Prereqs:**

Prereq Code | Arg 
--- | ---
10 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Simple Weapon Proficiency Monk

Enum: 583

**Prereqs:**

Prereq Code | Arg 
--- | ---
12 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Simple Weapon Proficiency Rogue

Enum: 584

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Simple Weapon Proficiency Wizard

Enum: 585

**Prereqs:**

Prereq Code | Arg 
--- | ---
17 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Simple Weapon Proficiency Elf

Enum: 586

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Uncanny Dodge

Enum: 587

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967289 | 2 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Fast Movement

Enum: 588

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967290 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Bardic Music

Enum: 589

**Prereqs:**

Prereq Code | Arg 
--- | ---
8 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Bardic Knowledge

Enum: 590

**Prereqs:**

Prereq Code | Arg 
--- | ---
8 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Nature Sense

Enum: 591

**Prereqs:**

Prereq Code | Arg 
--- | ---
10 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Woodland Stride

Enum: 592

**Prereqs:**

Prereq Code | Arg 
--- | ---
10 | 2 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Trackless Step

Enum: 593

**Prereqs:**

Prereq Code | Arg 
--- | ---
10 | 3 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Resist Natures Lure

Enum: 594

**Prereqs:**

Prereq Code | Arg 
--- | ---
10 | 4 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Wild Shape

Enum: 595

**Prereqs:**

Prereq Code | Arg 
--- | ---
10 | 5 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Venom Immunity

Enum: 596

**Prereqs:**

Prereq Code | Arg 
--- | ---
10 | 9 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Armor Proficiency Druid

Enum: 597

**Prereqs:**

Prereq Code | Arg 
--- | ---
10 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Flurry of Blows

Enum: 598

**Prereqs:**

Prereq Code | Arg 
--- | ---
12 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Evasion

Enum: 599

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967291 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Still Mind

Enum: 600

**Prereqs:**

Prereq Code | Arg 
--- | ---
12 | 3 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Purity of Body

Enum: 601

**Prereqs:**

Prereq Code | Arg 
--- | ---
12 | 5 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Evasion

Enum: 602

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 19 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Ki Strike

Enum: 603

**Prereqs:**

Prereq Code | Arg 
--- | ---
12 | 10 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Sneak Attack

Enum: 604

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Trapfinding

Enum: 605

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Crippling Strike

Enum: 606

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 19 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Opportunist

Enum: 607

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 19 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Mastery

Enum: 608

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 19 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Slippery Mind

Enum: 609

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 19 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Call Familiar

Enum: 610

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967288 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Aberration

Enum: 611

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Animal

Enum: 612

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Beast

Enum: 613

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Construct

Enum: 614

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Dragon

Enum: 615

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Elemental

Enum: 616

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Fey

Enum: 617

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Giant

Enum: 618

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Magical Beast

Enum: 619

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Monsterous Humanoid

Enum: 620

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Ooze

Enum: 621

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Plant

Enum: 622

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Shapechanger

Enum: 623

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Undead

Enum: 624

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Vermin

Enum: 625

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Outsider Evil

Enum: 626

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Outsider Good

Enum: 627

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Outsider Lawful

Enum: 628

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Outsider Chaotic

Enum: 629

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Goblinoid

Enum: 630

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Reptilian

Enum: 631

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Dwarf

Enum: 632

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Elf

Enum: 633

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Gnoll

Enum: 634

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Gnome

Enum: 635

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Halfling

Enum: 636

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Orc

Enum: 637

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Human

Enum: 638

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Ambidexterity Ranger

Enum: 639

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Two Weapon Fighting Ranger

Enum: 640

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Two Weapon Fighting Ranger

Enum: 641

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Animal Companion

Enum: 642

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967287 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Two Weapon Fighting Style

Enum: 643

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Archery Style

Enum: 644

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Widen Spell

Enum: 645

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Rapid Shot (Ranger)

Enum: 646

**Prereqs:**

Prereq Code | Arg 
--- | ---
8 | 1 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Many Shot (Ranger)

Enum: 647

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Simple Weapon Proficiency Bard

Enum: 648

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## None

Enum: 649

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
4294967295 | 0 
0 | 0 
0 | 0 


## None

Enum: 650

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 0 
0 | 0 
586 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
4294967295 | 0 


## None

Enum: 651

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 0 
0 | 0 
0 | 0 
0 | 0 
4294967295 | 0 
0 | 0 
0 | 0 
0 | 0 


## None

Enum: 652

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 0 
4294967295 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
4294967295 | 0 
0 | 0 


## None

Enum: 653

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 0 
0 | 0 
0 | 0 
4 | 1 
5 | 1 
278 | 1 
281 | 1 
561 | 1 


## None

Enum: 654

**Prereqs:**

Prereq Code | Arg 
--- | ---
581 | 1 
587 | 2 
588 | 1 
221 | 5 
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 


## None

Enum: 655

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## None

Enum: 656

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## None

Enum: 657

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Diamond Body

Enum: 658

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 0 
0 | 0 
0 | 0 
4 | 1 
278 | 1 
648 | 1 
589 | 1 
590 | 1 


## Abundant Step

Enum: 659

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967295 | 4294967295 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Diamond Soul

Enum: 660

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Quivering Palm

Enum: 661

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Empty Body

Enum: 662

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Perfect Self

Enum: 663

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 0 
0 | 0 
0 | 0 
4 | 1 
5 | 1 
6 | 1 
278 | 1 
281 | 1 


