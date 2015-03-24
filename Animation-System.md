The ToEE animation system (called `aas` internally) handles 3D models and how they are animated using skeletal animation. The animation is performed on the CPU in memory and does not offload any computations to the GPU.

As is apparent in some places, the system was written in C++ and uses several classes and vtables.

The system supports up to 5000 loaded models concurrently and stores the data in a global array @ 0x10EFB900.

# Initialization

The system is initialized by gamelib_init directly and does not seem to be part of the game system array. Apparently the system was developed as a reusable part, since some functions are passed in as callbacks. 

```c
// Resolves a numeric mesh id (i.e. from protos.tab) to the actual filename
typedef int (__cdecl *AasResolveFileFn)(int meshId, char *filenameOut);
// Runs an arbitrary piece of script code found in the animation frame events
typedef void (__cdecl *AasRunScriptFn)(const char *script);

// Config structure passed to AasInit from within gamelib_init
struct AasConfig {
        // These are used for translating 2d world coordinates into 3d world coordinates
	float pixelPerWorldTile1; // = 0x41E24630
	float pixelPerWorldTile2; // = 0x41E24630
	AasResolveFileFn getSkaFilename; // = 0x10004230
	AasResolveFileFn getSkmFilename; // = 0x100041E0
	... getAnimName; // = 0
	... animCallback; // = 0
	int unknown; // = 0
	AasRunScriptFn runScript; // = 0x100AD990
};

void AasInit(const AasConfig *config); // @ 0x102640B0
```

# Frame Events
Frames in animations can be associated with events. An event has a type and a string parameter.

There are three types of events.

## script

Executes an arbitrary fragment of Python code when the frame is reached. The python code to execute is the event parameter. All globals are available. No special locals are set for this. Instead, there is a global Python object "anim_obj", which points to the object being animated. In the DLL, this is backed by a `PyObject*` at address 0x10BCA76C. 

This object is initialized in the function @ 0x100B40A0 to be a tuple containing a 64-bit integer, which is initially 0. This value is apparently overwritten with the object handle of the object being animated before the event handler is called. This happens in the function @ 0x100AEDA0.

# Animation Goals

## List of Goals

IDs of the goals start at 0 for ``ag_animate``. There's one additional goal at the end, for which the name is unknown.

- ag_animate
- ag_animate_loop,
- ag_anim_idle,
- ag_anim_fidget,
- ag_move_to_tile,
- ag_run_to_tile,
- ag_attempt_move,
- ag_move_to_pause,
- ag_move_near_tile,
- ag_move_near_obj,
- ag_move_straight,
- ag_attempt_move_straight,
- ag_open_door,
- ag_attempt_open_door,
- ag_unlock_door,
- ag_jump_window,
- ag_pickup_item,
- ag_attempt_pickup,
- ag_pickpocket,
- ag_attack,
- ag_attempt_attack,
- ag_talk,
- ag_pick_weapon,
- ag_chase,
- ag_follow,
- ag_follow_to_location,
- ag_flee,
- ag_throw_spell,
- ag_attempt_spell,
- ag_shoot_spell,
- ag_hit_by_spell,
- ag_hit_by_weapon,
- ag_dying,
- ag_destroy_obj,
- ag_use_skill_on,
- ag_attempt_use_skill_on,
- ag_skill_conceal,
- ag_projectile,
- ag_throw_item,
- ag_use_object,
- ag_use_item_on_object,
- ag_use_item_on_object_with_skill,
- ag_use_item_on_tile,
- ag_use_item_on_tile_with_skill,
- ag_knockback,
- ag_floating,
- ag_close_door,
- ag_attempt_close_door,
- ag_animate_reverse,
- ag_move_away_from_obj,
- ag_rotate,
- ag_unconceal,
- ag_run_near_tile,
- ag_run_near_obj,
- ag_animate_stunned,
- ag_animate_kneel_magic_hands,
- ag_attempt_move_near,
- ag_knock_down,
- ag_anim_get_up,
- ag_attempt_move_straight_knockback,
- ag_wander,
- ag_wander_seek_darkness,
- ag_use_picklock_skill_on,
- ag_please_move,
- ag_attempt_spread_out,
- ag_animate_door_open,
- ag_animate_door_closed,
- ag_pend_closing_door,
- ag_throw_spell_friendly,
- ag_attempt_spell_friendly,
- ag_animate_loop_fire_dmg,
- ag_attempt_move_straight_spell,
- ag_move_near_obj_combat,
- ag_attempt_move_near_combat,
- ag_use_container,
- ag_throw_spell_w_cast_anim,
- ag_attempt_spell_w_cast_anim,
- ag_throw_spell_w_cast_anim_2ndary,
- ag_back_off_from,
- ag_attempt_use_pickpocket_skill_on,
- ag_use_disable_device_skill_on_data
