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

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
8 | 8 
8 | 8 
8 | 8 
0 | 0 


## Agile

Enum: 1

Property Bitmap: 2

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Alertness

Enum: 2

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Animal Affinity

Enum: 3

Property Bitmap: 2

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Armor Proficiency (light)

Enum: 4

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Armor Proficiency (medium)

Enum: 5

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
1004 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Armor Proficiency (heavy)

Enum: 6

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
1004 | 1 
1005 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Athletic

Enum: 7

Property Bitmap: 2

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Augment Summoning

Enum: 8

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
1326 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Blind-fight

Enum: 9

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Brew Potion

Enum: 10

Property Bitmap: 131072

**Prereqs:**

Prereq Code | Arg 
--- | ---
MinCasterLevel | 3 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Cleave

Enum: 11

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 13 
1268 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Combat Casting

Enum: 12

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Combat Expertise

Enum: 13

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
3 | 13 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Craft Magic Arms and Armor

Enum: 14

Property Bitmap: 131072

**Prereqs:**

Prereq Code | Arg 
--- | ---
MinCasterLevel | 5 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Craft Rod

Enum: 15

Property Bitmap: 131072

**Prereqs:**

Prereq Code | Arg 
--- | ---
MinCasterLevel | 9 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Craft Staff

Enum: 16

Property Bitmap: 131072

**Prereqs:**

Prereq Code | Arg 
--- | ---
MinCasterLevel | 12 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Craft Wand

Enum: 17

Property Bitmap: 131072

**Prereqs:**

Prereq Code | Arg 
--- | ---
MinCasterLevel | 5 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Craft Wondrous Item

Enum: 18

Property Bitmap: 131072

**Prereqs:**

Prereq Code | Arg 
--- | ---
MinCasterLevel | 3 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Deceitful

Enum: 19

Property Bitmap: 2

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Deft Hands

Enum: 20

Property Bitmap: 2

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Diehard

Enum: 21

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
1054 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Diligent

Enum: 22

Property Bitmap: 2

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Deflect Arrows

Enum: 23

Property Bitmap: 80

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 13 
1220 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Dodge

Enum: 24

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 13 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Empower Spell

Enum: 25

Property Bitmap: 131072

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Endurance

Enum: 26

Property Bitmap: 2

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Enlarge Spell

Enum: 27

Property Bitmap: 131072

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Eschew Materials

Enum: 28

Property Bitmap: 2

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Butterfly Sword)

Enum: 29

Property Bitmap: 784

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Kukri)

Enum: 30

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (War Fan)

Enum: 31

Property Bitmap: 784

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Monk Spade)

Enum: 32

Property Bitmap: 784

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Kama)

Enum: 33

Property Bitmap: 784

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Tonfa)

Enum: 34

Property Bitmap: 784

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Siangham)

Enum: 35

Property Bitmap: 784

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Bastard Sword)

Enum: 36

Property Bitmap: 784

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
0 | 13 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Dwarven Waraxe)

Enum: 37

Property Bitmap: 784

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
0 | 13 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Gnome Hooked Hammer)

Enum: 38

Property Bitmap: 784

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Orc Double Axe)

Enum: 39

Property Bitmap: 784

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Spike Chain)

Enum: 40

Property Bitmap: 784

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Dire Flail)

Enum: 41

Property Bitmap: 786

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Two-bladed Sword)

Enum: 42

Property Bitmap: 786

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Dwarven Urgrosh)

Enum: 43

Property Bitmap: 786

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Hand Crossbow)

Enum: 44

Property Bitmap: 786

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Shuriken)

Enum: 45

Property Bitmap: 784

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Whip)

Enum: 46

Property Bitmap: 786

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Repeating Crossbow)

Enum: 47

Property Bitmap: 784

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Exotic Weapon Proficiency (Net)

Enum: 48

Property Bitmap: 786

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Extend Spell

Enum: 49

Property Bitmap: 131072

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Extra Turning

Enum: 50

Property Bitmap: 1

**Prereqs:**

Prereq Code | Arg 
--- | ---
TurnUndead | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Far Shot

Enum: 51

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
1267 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Forge Ring

Enum: 52

Property Bitmap: 131072

**Prereqs:**

Prereq Code | Arg 
--- | ---
MinCasterLevel | 12 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Great Cleave

Enum: 53

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 13 
1268 | 1 
1011 | 1 
266 | 4 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 


## Great Fortitude

Enum: 54

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Focus (Abjuration)

Enum: 55

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
1325 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Focus (Conjuration)

Enum: 56

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
1326 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Focus (Divination)

Enum: 57

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
1327 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Focus (Enchantment)

Enum: 58

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
1328 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Focus (Evocation)

Enum: 59

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
1329 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Focus (Illusion)

Enum: 60

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
1330 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Focus (Necromancy)

Enum: 61

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
1331 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Focus (Transmutation)

Enum: 62

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
1332 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Spell Penetration

Enum: 63

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
1334 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Two-Weapon Fighting

Enum: 64

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
1218 | 1 
1 | 19 
266 | 11 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Gauntlet)

Enum: 65

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1417 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Unarmed strike)

Enum: 66

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1418 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Unarmed strike - small being)

Enum: 67

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1419 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Dagger)

Enum: 68

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1420 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Punching Dagger)

Enum: 69

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1421 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Spiked Gauntlet)

Enum: 70

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1422 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Light Mace)

Enum: 71

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1423 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Sickle)

Enum: 72

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1424 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Club)

Enum: 73

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1425 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Shortspear)

Enum: 74

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1426 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Heavy mace)

Enum: 75

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1427 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Morningstar)

Enum: 76

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1428 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Quarterstaff)

Enum: 77

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1429 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Spear)

Enum: 78

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1430 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Light Crossbow)

Enum: 79

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1431 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Dart)

Enum: 80

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1432 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Sling)

Enum: 81

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1433 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Heavy Crossbow)

Enum: 82

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1434 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Javelin)

Enum: 83

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1435 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Throwing Axe)

Enum: 84

Property Bitmap: 65810

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1436 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Light Hammer)

Enum: 85

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1437 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Handaxe)

Enum: 86

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1438 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Light Lance)

Enum: 87

Property Bitmap: 65810

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1439 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Light Pick)

Enum: 88

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1440 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Sap)

Enum: 89

Property Bitmap: 65810

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1441 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Short Sword)

Enum: 90

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1442 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Battleaxe)

Enum: 91

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1443 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Light Flail)

Enum: 92

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1444 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Heavy Lance)

Enum: 93

Property Bitmap: 65810

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1445 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Longsword)

Enum: 94

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1446 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Heavy Pick)

Enum: 95

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1447 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Rapier)

Enum: 96

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1448 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Scimitar)

Enum: 97

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1449 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Trident)

Enum: 98

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1450 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Warhammer)

Enum: 99

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1451 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Falchion)

Enum: 100

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1452 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Heavy Flail)

Enum: 101

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1453 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Glaive)

Enum: 102

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1454 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Greataxe)

Enum: 103

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1455 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Greatclub)

Enum: 104

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1456 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Greatsword)

Enum: 105

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1457 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Guisarme)

Enum: 106

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1458 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Halberd)

Enum: 107

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1459 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Longspear)

Enum: 108

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1460 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Ranseur)

Enum: 109

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1461 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Scythe)

Enum: 110

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1462 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Shortbow)

Enum: 111

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1463 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Composite Shortbow)

Enum: 112

Property Bitmap: 65810

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1464 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Longbow)

Enum: 113

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1465 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Composite Longbow)

Enum: 114

Property Bitmap: 65810

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1466 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Butterfly Sword)

Enum: 115

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1467 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Kukri)

Enum: 116

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1468 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (War Fan)

Enum: 117

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1469 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Monk Spade)

Enum: 118

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1470 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Kama)

Enum: 119

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1471 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Tonfa

Enum: 120

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1472 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Siangham)

Enum: 121

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1473 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Bastard Sword)

Enum: 122

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1474 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Dwarven Waraxe)

Enum: 123

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1475 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Gnome Hooked Hammer)

Enum: 124

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1476 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Orc Double Axe)

Enum: 125

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1477 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Spike Chain)

Enum: 126

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1478 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Dire Flail)

Enum: 127

Property Bitmap: 65810

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1479 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Two-bladed Sword)

Enum: 128

Property Bitmap: 65810

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1480 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Dwarven Urgrosh)

Enum: 129

Property Bitmap: 65810

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1481 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Hand Crossbow)

Enum: 130

Property Bitmap: 65810

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1482 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Shuriken)

Enum: 131

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1483 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Whip)

Enum: 132

Property Bitmap: 65810

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1484 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Repeating Crossbow)

Enum: 133

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1485 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Net)

Enum: 134

Property Bitmap: 65810

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1486 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Grapple)

Enum: 135

Property Bitmap: 65810

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1487 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Focus (Ray)

Enum: 136

Property Bitmap: 65808

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 8 
1488 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Greater Weapon Specialization

Enum: 137

Property Bitmap: 18

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 12 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Heighten Spell

Enum: 138

Property Bitmap: 131072

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Bull Rush

Enum: 139

Property Bitmap: 18

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 13 
1268 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Counterspell

Enum: 140

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Gauntlet)

Enum: 141

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 0 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Unarmed strike)

Enum: 142

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Unarmed strike - small being)

Enum: 143

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Dagger)

Enum: 144

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 3 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Punching Dagger)

Enum: 145

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 4 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Spiked Gauntlet)

Enum: 146

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 5 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Light Mace)

Enum: 147

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 6 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Sickle)

Enum: 148

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 7 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Club)

Enum: 149

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 8 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Shortpear)

Enum: 150

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 9 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Heavy mace)

Enum: 151

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 10 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Morningstar)

Enum: 152

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 11 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Quarterstaff)

Enum: 153

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 12 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Spear)

Enum: 154

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 13 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Light Crossbow)

Enum: 155

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 14 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Dart)

Enum: 156

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 15 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Sling)

Enum: 157

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 16 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Heavy Crossbow)

Enum: 158

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 17 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Javelin)

Enum: 159

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 18 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Throwing Axe)

Enum: 160

Property Bitmap: 1298

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 19 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Light Hammer)

Enum: 161

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 20 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Handaxe)

Enum: 162

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 21 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Light Lance)

Enum: 163

Property Bitmap: 1298

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 22 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Light Pick)

Enum: 164

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 23 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Sap)

Enum: 165

Property Bitmap: 1298

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 24 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Short Sword)

Enum: 166

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 25 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Battleaxe)

Enum: 167

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 26 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Light Flail)

Enum: 168

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 27 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Heavy Lance)

Enum: 169

Property Bitmap: 1298

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 28 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Longsword)

Enum: 170

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 29 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Heavy Pick)

Enum: 171

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 30 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Rapier)

Enum: 172

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 31 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Scimitar)

Enum: 173

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 32 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Trident)

Enum: 174

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 33 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Warhammer)

Enum: 175

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 34 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Falchion)

Enum: 176

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 35 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Heavy Flail)

Enum: 177

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 36 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Glaive)

Enum: 178

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 37 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Greataxe)

Enum: 179

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 38 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Greatclub)

Enum: 180

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 39 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Greatsword)

Enum: 181

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 40 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Guisarme)

Enum: 182

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 41 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Halberd)

Enum: 183

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 42 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Longspear)

Enum: 184

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 29 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Ranseur)

Enum: 185

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 44 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Scythe)

Enum: 186

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 45 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Shortbow)

Enum: 187

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 46 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Composite Shortbow)

Enum: 188

Property Bitmap: 1298

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 47 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Longbow)

Enum: 189

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 48 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Composite Longbow)

Enum: 190

Property Bitmap: 1298

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 49 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Butterfly Sword)

Enum: 191

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 50 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Kukri)

Enum: 192

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 51 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (War Fan)

Enum: 193

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 52 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Monk Spade)

Enum: 194

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 53 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Kama)

Enum: 195

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 54 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Tonfa)

Enum: 196

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 55 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Siangham)

Enum: 197

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 56 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Bastard Sword)

Enum: 198

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 57 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Dwarven Waraxe)

Enum: 199

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 58 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Gnome Hooked Hammer)

Enum: 200

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 59 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Orc Double Axe)

Enum: 201

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 60 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Spike Chain)

Enum: 202

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 61 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Dire Flail)

Enum: 203

Property Bitmap: 1298

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 62 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Two-bladed Sword)

Enum: 204

Property Bitmap: 1298

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 63 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Dwarven Urgrosh)

Enum: 205

Property Bitmap: 1298

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 64 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Hand Crossbow)

Enum: 206

Property Bitmap: 1298

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 65 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Shuriken)

Enum: 207

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 66 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Whip)

Enum: 208

Property Bitmap: 1298

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 67 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Repeating Crossbow)

Enum: 209

Property Bitmap: 1296

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 68 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Critical (Net)

Enum: 210

Property Bitmap: 1298

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 8 
WeaponProficiency | 69 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Disarm

Enum: 211

Property Bitmap: 146

**Prereqs:**

Prereq Code | Arg 
--- | ---
3 | 13 
1013 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Feint

Enum: 212

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
3 | 13 
1013 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Grapple

Enum: 213

Property Bitmap: 18

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 13 
1220 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Initiative

Enum: 214

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Overrun

Enum: 215

Property Bitmap: 18

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 13 
1268 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Shield Bash

Enum: 216

Property Bitmap: 18

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Trip

Enum: 217

Property Bitmap: 144

**Prereqs:**

Prereq Code | Arg 
--- | ---
3 | 13 
1013 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Two-Weapon Fighting

Enum: 218

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
1345 | 1 
266 | 6 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Turning

Enum: 219

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
TurnUndead | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Unarmed Strike

Enum: 220

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Uncanny Dodge

Enum: 221

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Investigator

Enum: 222

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967289 | 5 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Iron Will

Enum: 223

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Leadership

Enum: 224

Property Bitmap: 2

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Lightning Reflexes

Enum: 225

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Magical Affinity

Enum: 226

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Manyshot

Enum: 227

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 17 
1267 | 1 
1272 | 1 
266 | 6 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Throwing Axe)

Enum: 228

Property Bitmap: 2306

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Light Hammer)

Enum: 229

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Handaxe)

Enum: 230

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Light Lance)

Enum: 231

Property Bitmap: 2306

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Light Pick)

Enum: 232

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Sap)

Enum: 233

Property Bitmap: 2306

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Short Sword)

Enum: 234

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Battleaxe)

Enum: 235

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Light Flail)

Enum: 236

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Heavy Lance)

Enum: 237

Property Bitmap: 2306

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Longsword)

Enum: 238

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Heavy Pick)

Enum: 239

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Rapier)

Enum: 240

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Scimitar)

Enum: 241

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Trident)

Enum: 242

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Warhammer)

Enum: 243

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Falchion)

Enum: 244

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Heavy Flail)

Enum: 245

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Glaive)

Enum: 246

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Greataxe)

Enum: 247

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Greatclub)

Enum: 248

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Greatsword)

Enum: 249

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Guisarme)

Enum: 250

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Halberd)

Enum: 251

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Longspear)

Enum: 252

Property Bitmap: 2306

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Ranseur)

Enum: 253

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Scythe)

Enum: 254

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Shortbow)

Enum: 255

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Composite Shortbow)

Enum: 256

Property Bitmap: 2306

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Longbow)

Enum: 257

Property Bitmap: 2304

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency (Composite Longbow)

Enum: 258

Property Bitmap: 2306

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Maximize Spell

Enum: 259

Property Bitmap: 131072

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Mobility

Enum: 260

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 13 
1024 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Mounted Archery

Enum: 261

Property Bitmap: 18

**Prereqs:**

Prereq Code | Arg 
--- | ---
1262 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Mounted Combat

Enum: 262

Property Bitmap: 18

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Natural Spell

Enum: 263

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
4 | 13 
10 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Negotiator

Enum: 264

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Nimble Fingers

Enum: 265

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Persuasive

Enum: 266

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Point Blank Shot

Enum: 267

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Power Attack

Enum: 268

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 13 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Precise Shot

Enum: 269

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
1267 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Quick Draw

Enum: 270

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Quicken Spell

Enum: 271

Property Bitmap: 131072

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Rapid Shot

Enum: 272

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 13 
1267 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Rapid Reload

Enum: 273

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967286 | 0 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Ride-by Attack

Enum: 274

Property Bitmap: 18

**Prereqs:**

Prereq Code | Arg 
--- | ---
1262 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Run

Enum: 275

Property Bitmap: 2

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Scribe Scroll

Enum: 276

Property Bitmap: 131072

**Prereqs:**

Prereq Code | Arg 
--- | ---
MinCasterLevel | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Self Sufficient

Enum: 277

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Shield Proficiency

Enum: 278

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Shot on the Run

Enum: 279

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 13 
1267 | 1 
1024 | 1 
1260 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 


## Silent Spell

Enum: 280

Property Bitmap: 131072

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Simple Weapon Proficiency

Enum: 281

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Alchemy)

Enum: 282

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Animal Empathy)

Enum: 283

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Appraise)

Enum: 284

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Balance)

Enum: 285

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Bluff)

Enum: 286

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Climb)

Enum: 287

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Concentration)

Enum: 288

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Craft)

Enum: 289

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Decipher Script)

Enum: 290

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Diplomacy)

Enum: 291

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Disable Device)

Enum: 292

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Disguise)

Enum: 293

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Escape Artist)

Enum: 294

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Forgery)

Enum: 295

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Gather Information)

Enum: 296

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Handle Animal)

Enum: 297

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Heal)

Enum: 298

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Hide)

Enum: 299

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Innuendo)

Enum: 300

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Intimidate)

Enum: 301

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Intuit Direction)

Enum: 302

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Jump)

Enum: 303

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Knowledge)

Enum: 304

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Listen)

Enum: 305

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Move Silently)

Enum: 306

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Open Lock)

Enum: 307

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Performance)

Enum: 308

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Pick Pocket)

Enum: 309

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Profession)

Enum: 310

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Read Lips)

Enum: 311

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Ride)

Enum: 312

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Scry)

Enum: 313

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Search)

Enum: 314

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Sense Motive)

Enum: 315

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Speak Language)

Enum: 316

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Spellcraft)

Enum: 317

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Spot)

Enum: 318

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Swim)

Enum: 319

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Tumble)

Enum: 320

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Use Device)

Enum: 321

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Use Rope)

Enum: 322

Property Bitmap: 4354

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Focus (Survival)

Enum: 323

Property Bitmap: 4352

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Snatch Arrows

Enum: 324

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 15 
1023 | 1 
1220 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Focus (Abjuration)

Enum: 325

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Focus (Conjuration)

Enum: 326

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Focus (Divination)

Enum: 327

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Focus (Enchantment)

Enum: 328

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Focus (Evocation)

Enum: 329

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Focus (Illusion)

Enum: 330

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Focus (Necromancy)

Enum: 331

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Focus (Transmutation)

Enum: 332

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Mastery

Enum: 333

Property Bitmap: 131074

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spell Penetration

Enum: 334

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spirited Charge

Enum: 335

Property Bitmap: 18

**Prereqs:**

Prereq Code | Arg 
--- | ---
1262 | 1 
1274 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spring Attack

Enum: 336

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 13 
1024 | 1 
1260 | 1 
266 | 4 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 


## Stealthy

Enum: 337

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Still Spell

Enum: 338

Property Bitmap: 131072

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Stunning Fist

Enum: 339

Property Bitmap: 48

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 13 
1220 | 1 
4 | 13 
266 | 8 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 


## Sunder

Enum: 340

Property Bitmap: 2

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 13 
1268 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Toughness

Enum: 341

Property Bitmap: 1

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Tower Shield Proficiency

Enum: 342

Property Bitmap: 2

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Track

Enum: 343

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Trample

Enum: 344

Property Bitmap: 18

**Prereqs:**

Prereq Code | Arg 
--- | ---
1262 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Two-Weapon Fighting

Enum: 345

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 15 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Two-Weapon Defense

Enum: 346

Property Bitmap: 16

**Prereqs:**

Prereq Code | Arg 
--- | ---
1 | 15 
1345 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 347

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 0 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 348

Property Bitmap: 8464

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 349

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 350

Property Bitmap: 8464

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 3 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 351

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 4 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 352

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 5 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 353

Property Bitmap: 8464

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 6 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 354

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 7 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 355

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 8 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 356

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 9 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 357

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 10 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 358

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 11 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 359

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 12 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 360

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 13 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 361

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 14 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 362

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 15 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 363

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 16 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 364

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 17 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 365

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 18 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 366

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 19 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 367

Property Bitmap: 8464

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 20 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 368

Property Bitmap: 8464

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 21 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 369

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 22 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 370

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 23 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 371

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 24 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 372

Property Bitmap: 8464

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 25 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 373

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 26 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 374

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 27 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 375

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 28 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 376

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 29 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 377

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 30 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 378

Property Bitmap: 8464

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 31 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 379

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 32 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 380

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 33 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 381

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 34 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 382

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 35 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 383

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 36 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 384

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 37 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 385

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 38 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 386

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 39 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 387

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 40 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 388

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 41 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 389

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 42 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 390

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 43 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 391

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 44 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 392

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 45 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 393

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 46 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 394

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 47 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 395

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 48 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 396

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 49 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 397

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 50 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 398

Property Bitmap: 8464

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 51 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 399

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 52 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 400

Property Bitmap: 8464

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 53 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 401

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 54 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 402

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 55 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 403

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 56 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 404

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 57 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 405

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 58 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 406

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 59 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 407

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 60 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 408

Property Bitmap: 8464

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 61 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 409

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 62 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 410

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 63 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 411

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 64 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 412

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 65 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 413

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 66 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 414

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 67 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 415

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 68 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Finesse

Enum: 416

Property Bitmap: 8466

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 69 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Gauntlet)

Enum: 417

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 0 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Unarmed strike)

Enum: 418

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Unarmed strike - small being)

Enum: 419

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Dagger)

Enum: 420

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 3 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Punching Dagger)

Enum: 421

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 4 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Spiked Gauntlet)

Enum: 422

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 5 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Light Mace)

Enum: 423

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 6 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Sickle)

Enum: 424

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 7 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Club)

Enum: 425

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 8 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Shortspear)

Enum: 426

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 9 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Heavy mace)

Enum: 427

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 10 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Morningstar)

Enum: 428

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 11 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Quarterstaff)

Enum: 429

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 12 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Spear)

Enum: 430

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 13 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Light Crossbow)

Enum: 431

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 14 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Dart)

Enum: 432

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 15 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Sling)

Enum: 433

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 16 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Heavy Crossbow)

Enum: 434

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 17 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Javelin)

Enum: 435

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 18 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Throwing Axe)

Enum: 436

Property Bitmap: 16658

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 19 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Light Hammer)

Enum: 437

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 20 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Handaxe)

Enum: 438

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 21 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Light Lance)

Enum: 439

Property Bitmap: 16658

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 22 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Light Pick)

Enum: 440

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 23 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Sap)

Enum: 441

Property Bitmap: 16658

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 24 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Short Sword)

Enum: 442

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 25 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Battleaxe)

Enum: 443

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 26 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Light Flail)

Enum: 444

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 27 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Heavy Lance)

Enum: 445

Property Bitmap: 16658

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 28 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Longsword)

Enum: 446

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 29 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Heavy Pick)

Enum: 447

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 30 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Rapier)

Enum: 448

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 31 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Scimitar)

Enum: 449

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 32 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Trident)

Enum: 450

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 33 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Warhammer)

Enum: 451

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 34 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Falchion)

Enum: 452

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 35 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Heavy Flail)

Enum: 453

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 36 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Glaive)

Enum: 454

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 37 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Greataxe)

Enum: 455

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 38 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Greatclub)

Enum: 456

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 39 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Greatsword)

Enum: 457

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 40 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Guisarme)

Enum: 458

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 41 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Halberd)

Enum: 459

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 42 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Longspear)

Enum: 460

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 43 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Ranseur)

Enum: 461

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 44 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Scythe)

Enum: 462

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 45 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Shortbow)

Enum: 463

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 46 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Composite Shortbow)

Enum: 464

Property Bitmap: 16658

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 47 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Longbow)

Enum: 465

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 48 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Composite Longbow)

Enum: 466

Property Bitmap: 16658

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 49 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Butterfly Sword)

Enum: 467

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 50 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Kukri)

Enum: 468

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 51 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (War Fan)

Enum: 469

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 52 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Monk Spade)

Enum: 470

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 53 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Kama)

Enum: 471

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 54 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Tonfa)

Enum: 472

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 55 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Siangham)

Enum: 473

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 56 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Bastard Sword)

Enum: 474

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 57 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Dwarven Waraxe)

Enum: 475

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 58 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Gnome Hooked Hammer)

Enum: 476

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 59 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Orc Double Axe)

Enum: 477

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 60 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Spike Chain)

Enum: 478

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 61 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Dire Flail)

Enum: 479

Property Bitmap: 16658

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 62 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Two-bladed Sword)

Enum: 480

Property Bitmap: 16658

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 63 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Dwarven Urgrosh)

Enum: 481

Property Bitmap: 16658

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 64 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Hand Crossbow)

Enum: 482

Property Bitmap: 16658

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 65 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Shuriken)

Enum: 483

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 66 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Whip)

Enum: 484

Property Bitmap: 16658

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 67 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Repeating Crossbow)

Enum: 485

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 68 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Net)

Enum: 486

Property Bitmap: 16658

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
WeaponProficiency | 69 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Grapple)

Enum: 487

Property Bitmap: 16658

**Prereqs:**

Prereq Code | Arg 
--- | ---
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Focus (Ray)

Enum: 488

Property Bitmap: 16656

**Prereqs:**

Prereq Code | Arg 
--- | ---
MinCasterLevel | 1 
266 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Gauntlet)

Enum: 489

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1417 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Unarmed strike)

Enum: 490

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1418 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Unarmed strike - small being)

Enum: 491

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1419 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Dagger)

Enum: 492

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1420 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Punching Dagger)

Enum: 493

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1421 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Spiked Gauntlet)

Enum: 494

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1422 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Light Mace)

Enum: 495

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1423 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Sickle)

Enum: 496

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1424 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Club)

Enum: 497

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1425 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Shortspear)

Enum: 498

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1426 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Heavy mace)

Enum: 499

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1427 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Morningstar)

Enum: 500

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1428 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Quarterstaff)

Enum: 501

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1429 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Spear)

Enum: 502

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1430 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Light Crossbow)

Enum: 503

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1431 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Dart)

Enum: 504

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1432 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Sling)

Enum: 505

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1433 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Heavy Crossbow)

Enum: 506

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1434 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Javelin)

Enum: 507

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1435 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Throwing Axe)

Enum: 508

Property Bitmap: 33042

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1436 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Light Hammer)

Enum: 509

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1437 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Handaxe)

Enum: 510

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1438 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Light Lance)

Enum: 511

Property Bitmap: 33042

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1439 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Light Pick)

Enum: 512

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1440 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Sap)

Enum: 513

Property Bitmap: 33042

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1441 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Short Sword)

Enum: 514

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1442 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Battleaxe)

Enum: 515

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1443 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Light Flail)

Enum: 516

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1444 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Heavy Lance)

Enum: 517

Property Bitmap: 33042

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1445 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Longsword)

Enum: 518

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1446 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Heavy Pick)

Enum: 519

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1447 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Rapier)

Enum: 520

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1448 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Scimitar)

Enum: 521

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1449 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Trident)

Enum: 522

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1450 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Warhammer)

Enum: 523

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1451 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Falchion)

Enum: 524

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1452 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Heavy Flail)

Enum: 525

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1453 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Glaive)

Enum: 526

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1454 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Greataxe)

Enum: 527

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1455 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Greatclub)

Enum: 528

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1456 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Greatsword)

Enum: 529

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1457 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Guisarme)

Enum: 530

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1458 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Halberd)

Enum: 531

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1459 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Longspear)

Enum: 532

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1460 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Ranseur)

Enum: 533

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1461 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Scythe)

Enum: 534

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1462 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Shortbow)

Enum: 535

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1463 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Composite Shortbow)

Enum: 536

Property Bitmap: 33042

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1464 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Longbow)

Enum: 537

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1465 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Composite Longbow)

Enum: 538

Property Bitmap: 33042

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1466 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Butterfly Sword)

Enum: 539

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1467 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Kukri)

Enum: 540

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1468 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (War Fan)

Enum: 541

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1469 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Monk Spade)

Enum: 542

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1470 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Kama)

Enum: 543

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1471 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Tonfa)

Enum: 544

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1472 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Siangham)

Enum: 545

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1473 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Bastard Sword)

Enum: 546

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1474 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Dwarven Waraxe)

Enum: 547

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1475 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Gnome Hooked Hammer)

Enum: 548

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1476 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Orc Double Axe)

Enum: 549

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1477 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Spike Chain)

Enum: 550

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1478 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Dire Flail)

Enum: 551

Property Bitmap: 33042

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1479 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Two-bladed Sword)

Enum: 552

Property Bitmap: 33042

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1480 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Dwarven Urgrosh)

Enum: 553

Property Bitmap: 33042

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1481 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Hand Crossbow)

Enum: 554

Property Bitmap: 33042

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1482 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Shuriken)

Enum: 555

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1483 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Whip)

Enum: 556

Property Bitmap: 33042

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1484 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Repeating Crossbow)

Enum: 557

Property Bitmap: 33040

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1485 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Net)

Enum: 558

Property Bitmap: 33042

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1486 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Weapon Specialization (Grapple)

Enum: 559

Property Bitmap: 33042

**Prereqs:**

Prereq Code | Arg 
--- | ---
11 | 4 
1487 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Whirlwind Attack

Enum: 560

Property Bitmap: 16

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
-1 | -1 


## Barbarian Rage

Enum: 561

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
7 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Stunning Attacks

Enum: 562

Property Bitmap: 10

**Prereqs:**

Prereq Code | Arg 
--- | ---
12 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Wholeness of Body

Enum: 563

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
12 | 7 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Lay on Hands

Enum: 564

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 2 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Smite Evil

Enum: 565

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Remove Disease

Enum: 566

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 6 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Detect Evil

Enum: 567

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Aura of Courage

Enum: 568

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 3 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Divine Health

Enum: 569

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 3 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Divine Grace

Enum: 570

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 2 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Special Mount

Enum: 571

Property Bitmap: 10

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 5 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Code of Conduct

Enum: 572

Property Bitmap: 10

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Associates

Enum: 573

Property Bitmap: 10

**Prereqs:**

Prereq Code | Arg 
--- | ---
13 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Defensive Roll

Enum: 574

Property Bitmap: 262144

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 19 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Turn Undead

Enum: 575

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
TurnUndead | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Rebuke Undead

Enum: 576

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
9 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Domain Power

Enum: 577

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
9 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spontaneous Casting Cure

Enum: 578

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
9 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Spontaneous Casting Inflict

Enum: 579

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
9 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Combat Reflexes

Enum: 580

Property Bitmap: 80

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Martial Weapon Proficiency All

Enum: 581

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Simple Weapon Proficiency Druid

Enum: 582

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
10 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Simple Weapon Proficiency Monk

Enum: 583

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
12 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Simple Weapon Proficiency Rogue

Enum: 584

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Simple Weapon Proficiency Wizard

Enum: 585

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
17 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Simple Weapon Proficiency Elf

Enum: 586

Property Bitmap: 4

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Uncanny Dodge

Enum: 587

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967289 | 2 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Fast Movement

Enum: 588

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967290 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Bardic Music

Enum: 589

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
8 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Bardic Knowledge

Enum: 590

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
8 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Nature Sense

Enum: 591

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
10 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Woodland Stride

Enum: 592

Property Bitmap: 2

**Prereqs:**

Prereq Code | Arg 
--- | ---
10 | 2 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Trackless Step

Enum: 593

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
10 | 3 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Resist Natures Lure

Enum: 594

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
10 | 4 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Wild Shape

Enum: 595

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
10 | 5 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Venom Immunity

Enum: 596

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
10 | 9 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Armor Proficiency Druid

Enum: 597

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
10 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Flurry of Blows

Enum: 598

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
12 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Evasion

Enum: 599

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967291 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Still Mind

Enum: 600

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
12 | 3 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Purity of Body

Enum: 601

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
12 | 5 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Evasion

Enum: 602

Property Bitmap: 262144

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 19 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Ki Strike

Enum: 603

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
12 | 10 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Sneak Attack

Enum: 604

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Trapfinding

Enum: 605

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Crippling Strike

Enum: 606

Property Bitmap: 262144

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 19 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Opportunist

Enum: 607

Property Bitmap: 262144

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 19 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Skill Mastery

Enum: 608

Property Bitmap: 262144

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 19 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Slippery Mind

Enum: 609

Property Bitmap: 262144

**Prereqs:**

Prereq Code | Arg 
--- | ---
15 | 19 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Call Familiar

Enum: 610

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967288 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Aberration

Enum: 611

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Animal

Enum: 612

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Beast

Enum: 613

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Construct

Enum: 614

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Dragon

Enum: 615

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Elemental

Enum: 616

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Fey

Enum: 617

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Giant

Enum: 618

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Magical Beast

Enum: 619

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Monsterous Humanoid

Enum: 620

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Ooze

Enum: 621

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Plant

Enum: 622

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Shapechanger

Enum: 623

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Undead

Enum: 624

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Vermin

Enum: 625

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Outsider Evil

Enum: 626

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Outsider Good

Enum: 627

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Outsider Lawful

Enum: 628

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Outsider Chaotic

Enum: 629

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Goblinoid

Enum: 630

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Reptilian

Enum: 631

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Dwarf

Enum: 632

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Elf

Enum: 633

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Gnoll

Enum: 634

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Gnome

Enum: 635

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Halfling

Enum: 636

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Orc

Enum: 637

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Favored Enemy Humanoid Human

Enum: 638

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Ambidexterity Ranger

Enum: 639

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Two Weapon Fighting Ranger

Enum: 640

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Improved Two Weapon Fighting Ranger

Enum: 641

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
14 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Animal Companion

Enum: 642

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
4294967287 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Two Weapon Fighting Style

Enum: 643

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Archery Style

Enum: 644

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Widen Spell

Enum: 645

Property Bitmap: 131072

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Rapid Shot (Ranger)

Enum: 646

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
8 | 1 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Many Shot (Ranger)

Enum: 647

Property Bitmap: 8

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

Property Bitmap: 8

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

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
-1 | -1 
0 | 0 
0 | 0 


## None

Enum: 650

Property Bitmap: 4294967295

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
-1 | -1 


## None

Enum: 651

Property Bitmap: 4294967295

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 0 
0 | 0 
0 | 0 
0 | 0 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 


## None

Enum: 652

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
0 | 0 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
-1 | -1 
0 | 0 


## None

Enum: 653

Property Bitmap: 0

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

Property Bitmap: 0

**Prereqs:**

Prereq Code | Arg 
--- | ---
581 | 1 
587 | 2 
588 | 1 
221 | 5 
-1 | -1 
0 | 0 
0 | 0 
0 | 0 


## None

Enum: 655

Property Bitmap: 0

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

Property Bitmap: 0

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

Property Bitmap: 0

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

Property Bitmap: 8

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

Property Bitmap: 8

**Prereqs:**

Prereq Code | Arg 
--- | ---
-1 | -1 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 
0 | 0 


## Diamond Soul

Enum: 660

Property Bitmap: 8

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

Property Bitmap: 8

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

Property Bitmap: 8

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

Property Bitmap: 8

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



