# Introduction

This section describes the ToEE system that handles gameplay actions. This encompasses checking actions for validity, sequencing, targeting, interruptions, and of course execution.

It interacts with quite a few other ToEE systems:

1. UI - for generating the actions and target selection. 
1. Animation - actions can push animation goals for game objects. Once an animation finishes it may also execute a particular action callback. 
1. Pathfinding - actions can issue PF queries and do quite a bit of PF management, particularly for things such as Attacks of Opportunity, Ready vs. Approach etc.
1. Rendering - usually overlays for specific actions and situations, such as the AoO threat indicators, path preview, etc.

Action Sequences are usually handled in a turn based context. This is not always the case however, e.g. when performing an action outside of combat, or alternately when the AI opponents execute a simultaneous turn.

# Data Structures
## D20 Action
The fundamental data structure associated with gameplay Actions is the D20Action.

Its contents are:

    struct D20Actn{
    	D20ActionType d20ActType;
    	int data1;  // generic piece of data (e.g. the attack index in Full Attack action, Bardic Music type for Bardic Music action)
    	int d20Caf; // Based on D20_CAF flags
    	uint32_t field_C; // unknown
    	objHndl d20APerformer; // action performer
    	objHndl d20ATarget; // action target
    	LocAndOffsets destLoc; // action location (optional, usually used in move actions)
    	float distTraversed; // distanced traversed by a move action
    	uint32_t radialMenuActualArg; // the value chosen by radial menu toggle/slider
    	int rollHistId0; 
    	int rollHistId1; 
    	int rollHistId2; 
    	D20SpellData d20SpellData; // packed spell data
    	uint32_t spellId;
    	uint32_t animID;
    	PathQueryResult * path;
    }

## Action Sequence
The other fundamental structure is the Action Sequence. This contains an array of D20 Actions and associated information:

    struct ActnSeq
    {
    	D20Actn d20ActArray[32];
    	int32_t d20ActArrayNum;
    	int32_t d20aCurIdx; // inited to -1
    	ActnSeq * prevSeq;
    	ActnSeq * interruptSeq;
    	uint32_t seqOccupied; // is actually flags; 1 - performing; 2 - aoo maybe?
    	TurnBasedStatus tbStatus; // contains info on remaining actions for this round
    	objHndl performer;
    	LocAndOffsets performerLoc;
    	objHndl targetObj;
    	SpellPacketBody spellPktBody;
    	D20Actn * d20Action;
    	uint32_t ignoreLos;
    };


    struct TurnBasedStatus
    {
    	uint32_t hourglassState; // 4 - full action remaining; 3 - partial?? used in interrupts, checked by partial charge; 2 - single action remaining; 1 - move action remaining
    	int tbsFlags; // see TurnBasedStatusFlags 
    	uint32_t idxSthg;
    	float surplusMoveDistance; // is nonzero when you have started a move action already and haven't used it all up
    	uint32_t baseAttackNumCode; // is composed of the base number of attacks (dispatch 51 or 53) + a code number: 99 for dual wielding (+1 for extra offhand attack), 999 for natural attacks
    	uint32_t attackModeCode; // 0 for normal main hand, 99 for dual wielding, 999 for natural attacks
    	uint32_t numBonusAttacks; // number of bonus attacks (dispatch 52)
    	uint32_t numAttacks;
    	uint32_t errCode;
    }

## ActionCostPacket

This lightweight struct contains the "action cost".

    struct ActionCostPacket
    {
    	int hourglassCost; // this is the action cost amount
    	int chargeAfterPicker; // flag I think; is only set at stuff that requires using the picker it seems
    	float moveDistCost;
    };

Action cost is codified as:
* Free Action - 0
* Move Action - 1
* Standard Action - 2
* Partial Charge - 3 (this is a special state apparently triggered by interruption of a full action)
* Full Round - 4


# Action Definitions

There are 68 action types in vanilla ToEE (see the D20A_ enums), each of which is associated with an Action Definition struct as follows:

    struct D20ActionDef{
    	ActionErrorCode (__cdecl *addToSeqFunc)(D20Actn *d20a, ActnSeq *actSeq, TurnBasedStatus *tbStat);
    	ActionErrorCode (__cdecl* turnBasedStatusCheck)(D20Actn *d20a, TurnBasedStatus *tbStat);
    	ActionErrorCode (__cdecl *actionCheckFunc)(D20Actn *d20a, TurnBasedStatus *tbStat);
    	uint32_t (__cdecl *tgtCheckFunc)(D20Actn *d20a, TurnBasedStatus *tbStat);
    	ActionErrorCode (__cdecl *locCheckFunc)(D20Actn *d20a, TurnBasedStatus *tbStat, LocAndOffsets *locAndOff); // also seems to double as a generic check function (e.g. for move silently it checks if combat is active and nothing to do with location)
    	ActionErrorCode (__cdecl *performFunc)(D20Actn *d20a);
    	BOOL(__cdecl *actionFrameFunc)(D20Actn *d20a);
    	BOOL (__cdecl *projectileHitFunc)(D20Actn *d20a, objHndl projectile, objHndl ammoItem);
    	uint32_t pad_apparently; // only spell related actions have this as non-zero, and the callback is just return0()...
    	ActionErrorCode (__cdecl *actionCost)(D20Actn *d20a, TurnBasedStatus *tbStat, ActionCostPacket *actionCostPacket);
    	uint32_t (__cdecl *seqRenderFunc)(D20Actn *d20a, int flags);
    	D20ADF flags;
    };

As you can see it contains several validation callbacks (`actionCheckFunc, tgtCheckFunc, locCheckFunc`) and execution callbacks (`performFunc, actionFrameFunc, projectileHitFunc`). 

`actionCost` is used for obtaining the action cost. For move actions, if you have already moved it may instead fill in the moveDistCost field of the ActionCostPacket.

In addition there are the action definition flags (D20ADF - see [d20.h](https://github.com/GrognardsFromHell/TemplePlus/blob/master/TemplePlus/d20.h#L202)) which define various properties used by the engine.

Many of these callbacks return an error code - enumerated by [ActionErrorCode](https://github.com/GrognardsFromHell/TemplePlus/blob/master/TemplePlus/action_sequence.h#L23). If there is no error, the return code is AEC_OK (0). Otherwise the error code specifies the general cause of the error (e.g. AEC_TARGET_OUT_OF_RANGE).

# Staging and Processing

The first thing that has to happen is that an "Add To Sequence" call is made. For the player this is usually from the UI system, which can be triggered by clicking the cursor, choosing a radial menu option or pressing a hotkey.

## Sequence generation
- NormalLmbHandleTarget - out of combat mouse handling, e.g. talking / opening containers
- UiIntgameGenerateSequence (0x10174100)
- RadialMenuKeypressHandler
- HandleNonCombatKeyStateChange - calls radial menu handler
- AI system - the various AiTactic's

### Key functions
- 0x10097C20 ActionAddToSeq()  
- 0x100961C0 sequencePerform()  

### UiIntgameGenerateSequence:  
Prepares an automatic action sequence when hovering the mouse over an object (gets target via screen raycast).
Part of the UiIntgame widget (generic window that covers the whole screen).
#### Stages  
- ActionTypeAutomatedSelection(raycastObj)
- GlobD20ActnSetTarget(raycastObj) - checks result, if OK:  
- ActionAddToSeq()  
- Then when the user left clicks, it invokes  
  UiIntgamePathSequenceHandler (0x10174790), which does  
- sequencePerform()  


## ActionAddToSeq()  
1. Action Check: runs the **`actionCheckFunc`** callback. For some actions, this performs a Dispatch for an ActionCheck event.  If not ok, returns with error code.
1. (for spells) assignment of D20SpellData into the Current Sequence SpellPacketBody field.
1. d20Sys.TargetCheck() - Preliminary Target check  
For spells with non-personal targeting, or if a target is otherwise required and not yet specified, it brings up the UI picker at this stage and awaits user input. Otherwise it proceeds to the next stage.  
If a target is already specified, it'll run some basic checks on it with respect to the action's targeting specification (e.g. D20TC_SingleExcSelf will check exactly that).
1. Add to Sequence:  
This is where the initial Action gets appended to the Action Array inside the Action Sequence, using the **`addToSeqFunc`** callback.  
Additional actions may also be appended in the callback, e.g. Whirlwind Attack appends a Standard Attack action for every nearby opponent, and some actions may also stage a Move Action to reach an opponent before executing the action.  
If movement is added, it may also add things such as AoOs and Ready vs. Approach triggers.  
Lastly, it also marks the actions with `D20CAF_FULL_ATTACK` if `tbsFlags & TBSF_FullAttack`

## sequencePerform()
- Marks curSeq flags with SEQF_PERFORMING
- Invokes ActionPerform() in a loop
- Loop ends if:  
  - any of the actions performed are flagged with D20CAF_NEED_PROJECTILE_HIT or D20CAF_NEED_ANIM_COMPLETED
  - SEQF_PERFORMING is unset

## ActionPerform()
- Advances the curSeq field d20aCurIdx
- Does action checks (0x10096450):  
  - **`tgtCheckFunc`**
  - seqCheckAction() (this is also used inside UnspecifiedAttackAddToSeq)
    - TurnBasedStatusUpdate()  
      - ActionCostProcess() - calls **`actionCost`**
      - If failed, calls **`turnBasedStatusCheck`**, and then if ok, **`actionCost`** again
    - **`actionCheckFunc`**
  - **`locCheckFunc`** - uses performer location as input
  - If any action in the sequence is flagged D20ADF_DoLocationCheckAtDestination:  
  ActionSequenceChecksRegardLoc with d20a->path->to
- Handling for AOOs, which adds and perform interrupt sequences, and terminate the execution of the current one (to be resumed later)
- Handling for Counterspells
- **`performFunc`**
- Handling for other Interrupts
- Return
- If any of the checks failed or reached final action:  curSeqNext()

## curSeqNext()
- Generally this moves on to next sequence

## Examples

### Unspecified Attack
- This action is used when you just left click on an enemy without picking an explicit action.
- Sets global flag `performingDefaultAction`
- If holding charge: add touch attack sequence.
- Ranged weapons ...
- If out of reach

### Full Attack
### Single Attack

# List of Action Definitions

Note: the nomenclature is a bit outdated. See above for more accurate field names.

## Action 0

Flags: 120004

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095860
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 10262530
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 0


## Action 1

Flags: 20808

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 100968b0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 10262530
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 0


## Action 2

Flags: 28928

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 100955e0
AI check | 1008c4f0
Action Check | 0
Target Check | 0
Location Check | 1008c910
Perform | 1008ce30
Action Frame | 1008cf10
Projectile Perform | 0
Pad??? | 0
Action Cost | 100910f0
Unknown???| 10094860


## Action 3

Flags: a0800

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 1008c720
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c6a0
Unknown???| 0


## Action 4

Flags: 20888

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 1008c4f0
Action Check | 1008ee60
Target Check | 0
Location Check | 0
Perform | 1008f380
Action Frame | 1008eb90
Projectile Perform | 100982e0
Pad??? | 0
Action Cost | 100910f0
Unknown???| 10094860


## Action 5

Flags: 1a0080

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 10262530
Target Check | 0
Location Check | 0
Perform | 100948b0
Action Frame | 100948b0
Projectile Perform | 0
Pad??? | 0
Action Cost | 100903b0
Unknown???| 0


## Action 6

Flags: 160007

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095880
AI check | 1008d220
Action Check | 1008d150
Target Check | 0
Location Check | 0
Perform | 1008d0f0
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008d1a0
Unknown???| 1008d090


## Action 7

Flags: 160007

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095880
AI check | 1008cf60
Action Check | 1008cfc0
Target Check | 0
Location Check | 0
Perform | 1008d010
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c130
Unknown???| 1008d090


## Action 8

Flags: 60007

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095880
AI check | 1008d240
Action Check | 1008d2a0
Target Check | 0
Location Check | 0
Perform | 1008d2b0
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c220
Unknown???| 1008d090


## Action 9

Flags: 60007

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095880
AI check | 1008d330
Action Check | 1008d390
Target Check | 0
Location Check | 0
Perform | 1008d0f0
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c2e0
Unknown???| 1008d090


## Action 10

Flags: 80090

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 100958a0
AI check | 0
Action Check | 10093cb0
Target Check | 1008d420
Location Check | 0
Perform | 10094350
Action Frame | 1008dea0
Projectile Perform | 1008e510
Pad FOUND | 10262530
Action Cost | 1008bfd0
Unknown???| 10092020


## Action 11

Flags: 20008

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095450
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 1008cdf0
Perform | 100902f0
Action Frame | 10090340
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 10091fa0


## Action 12

Flags: 20008

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 1008cdf0
Perform | 1008ce30
Action Frame | 1008cf10
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 0


## Action 13

Flags: 20008

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 1008c910
Perform | 100902b0
Action Frame | 1008cf10
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 0


## Action 14

Flags: 20800

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 100904e0
AI check | 10262530
Action Check | 1008c4c0
Target Check | 0
Location Check | 0
Perform | 10262530
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 10090450
Unknown???| 0


## Action 15

Flags: 8808

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10096760
AI check | 1008c4f0
Action Check | 0
Target Check | 0
Location Check | 1008c7c0
Perform | 10090610
Action Frame | 10090730
Projectile Perform | 0
Pad??? | 0
Action Cost | 100910f0
Unknown???| 0


## Action 16

Flags: 20000

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 100907a0
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 17

Flags: ec909

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 100959b0
AI check | 0
Action Check | 0
Target Check | 1008c4c0
Location Check | 1008cdf0
Perform | 100907c0
Action Frame | 100908b0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c2e0
Unknown???| 0


## Action 18

Flags: 120000

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 10090900
Target Check | 0
Location Check | 0
Perform | 10090930
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 0


## Action 19

Flags: 100080

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 10090980
Target Check | 0
Location Check | 0
Perform | 100909b0
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c180
Unknown???| 0


## Action 20

Flags: 800

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 1008d410
Target Check | 0
Location Check | 0
Perform | 10090a10
Action Frame | 10090b60
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 21

Flags: c808

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095450
AI check | 0
Action Check | 1008d410
Target Check | 0
Location Check | 1008cdf0
Perform | 10090610
Action Frame | 10090b60
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 22

Flags: 8200

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095450
AI check | 0
Action Check | 1008d410
Target Check | 0
Location Check | 1008cdf0
Perform | 10090a10
Action Frame | 10090b60
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 23

Flags: 120000

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 1008d410
Target Check | 0
Location Check | 0
Perform | 10090a10
Action Frame | 10090b60
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 0


## Action 24

Flags: 100480

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 1008d410
Target Check | 0
Location Check | 0
Perform | 10090a10
Action Frame | 10090b60
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 25

Flags: 108000

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095450
AI check | 0
Action Check | 0
Target Check | 10090ab0
Location Check | 1008cdf0
Perform | 100999b0
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c180
Unknown???| 0


## Action 26

Flags: c888

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095450
AI check | 0
Action Check | 0
Target Check | 10090b70
Location Check | 1008cdf0
Perform | 10090bd0
Action Frame | 10090c80
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c290
Unknown???| 1008edf0


## Action 27

Flags: 10

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 100958a0
AI check | 0
Action Check | 1008d410
Target Check | 0
Location Check | 0
Perform | 100948f0
Action Frame | 1008dea0
Projectile Perform | 1008e510
Pad FOUND | 10262530
Action Cost | 1008bfd0
Unknown???| 10091fb0


## Action 28

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 1008d410
Target Check | 0
Location Check | 0
Perform | 10090b50
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 0


## Action 29

Flags: 4028

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10097ba0
AI check | 0
Action Check | 1008d410
Target Check | 0
Location Check | 0
Perform | 10090b50
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 0


## Action 30

Flags: 8200

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10097ba0
AI check | 0
Action Check | 1008d410
Target Check | 0
Location Check | 0
Perform | 10090b50
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 0


## Action 31

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095450
AI check | 0
Action Check | 1008d410
Target Check | 0
Location Check | 0
Perform | 0
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 10092020


## Action 32

Flags: 100000

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 10090a10
Action Frame | 10090b60
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 0


## Action 33

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 10090d40
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 0


## Action 34

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 10090d60
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 35

Flags: 28908

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095450
AI check | 1008c4f0
Action Check | 100911b0
Target Check | 0
Location Check | 1008c910
Perform | 10091220
Action Frame | 10095b00
Projectile Perform | 0
Pad??? | 0
Action Cost | 100910f0
Unknown???| 1008edf0


## Action 36

Flags: 8008

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095450
AI check | 0
Action Check | 1008d410
Target Check | 0
Location Check | 1008cdf0
Perform | 10090b50
Action Frame | 10090b60
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 37

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 10090e90
Perform | 10090ec0
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c290
Unknown???| 0


## Action 38

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 1008d410
Target Check | 0
Location Check | 0
Perform | 0
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 0


## Action 39

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 10090ee0
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c290
Unknown???| 0


## Action 40

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 10090b50
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c290
Unknown???| 0


## Action 41

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 10090b50
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 42

Flags: 1800

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 10094770
Perform | 1008e660
Action Frame | 10262530
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 43

Flags: 122002

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 10090b50
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 10091d60


## Action 44

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 1008d410
Target Check | 0
Location Check | 0
Perform | 10090b50
Action Frame | 10090b60
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 45

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 1008d410
Target Check | 0
Location Check | 0
Perform | 10090b50
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 0


## Action 46

Flags: 100000

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 10090f00
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 0


## Action 47

Flags: 10

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 100958a0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 100948f0
Action Frame | 1008dea0
Projectile Perform | 1008e510
Pad FOUND | 10262530
Action Cost | 1008bfd0
Unknown???| 0


## Action 48

Flags: 18000

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095450
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 1008cdf0
Perform | 10090f20
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 49

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 10090f50
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c290
Unknown???| 0


## Action 50

Flags: 100000

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 10091010
Perform | 10091040
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 0


## Action 51

Flags: 8

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095450
AI check | 0
Action Check | 10091de0
Target Check | 0
Location Check | 0
Perform | 10091df0
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c290
Unknown???| 10091e10


## Action 52

Flags: 18000

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095450
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 1008cdf0
Perform | 10091090
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 53

Flags: 8008

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095450
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 1008cdf0
Perform | 100910c0
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 54

Flags: 18000

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095450
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 10091280
Perform | 100912e0
Action Frame | 100913d0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 10092040


## Action 55

Flags: 8a8

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 100947c0
AI check | 1008c4f0
Action Check | 0
Target Check | 0
Location Check | 1008ee60
Perform | 1008f380
Action Frame | 1008eb90
Projectile Perform | 100982e0
Pad??? | 0
Action Cost | 100910f0
Unknown???| 1008f460


## Action 56

Flags: 8a8

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10094840
AI check | 1008c4f0
Action Check | 0
Target Check | 0
Location Check | 1008f690
Perform | 1008fb50
Action Frame | 10090000
Projectile Perform | 1008fbe0
Pad??? | 0
Action Cost | 100910f0
Unknown???| 1008f460


## Action 57

Flags: 8808

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095450
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 1008cdf0
Perform | 10091e20
Action Frame | 10091ed0
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091e70
Unknown???| 1008edf0


## Action 58

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 10091a40
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 59

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 10091a90
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 60

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 10091ae0
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 61

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 10091b30
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 62

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 10091b80
Target Check | 0
Location Check | 0
Perform | 10091be0
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 63

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 100920b0
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 0


## Action 64

Flags: 8200

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 10095450
AI check | 0
Action Check | 1008d410
Target Check | 0
Location Check | 1008cdf0
Perform | 10090b50
Action Frame | 10090b60
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 10092020


## Action 65

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 1008d410
Target Check | 0
Location Check | 0
Perform | 10090b50
Action Frame | 10090b60
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c1d0
Unknown???| 0


## Action 66

Flags: 0

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 0
Target Check | 0
Location Check | 0
Perform | 10090dd0
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 10091f80
Unknown???| 0


## Action 67

Flags: 80

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 1008bfa0
AI check | 0
Action Check | 10090db0
Target Check | 0
Location Check | 0
Perform | 10098810
Action Frame | 0
Projectile Perform | 0
Pad??? | 0
Action Cost | 1008c290
Unknown???| 0


## Action 68

Flags: 90

**Functions:**

Function Type | Address 
--- | ---
Add to Sequence | 100958a0
AI check | 0
Action Check | 1008d410
Target Check | 0
Location Check | 0
Perform | 100948f0
Action Frame | 1008dea0
Projectile Perform | 1008e510
Pad FOUND | 10262530
Action Cost | 1008bfd0
Unknown???| 10091fb0


