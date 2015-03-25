Time events seem to be a system that schedules callbacks for ToEE subsystems in a very flexible way.

### Clock Types

Directly above the subsystem table are these three strings:
* Real-Time
* Game-Time
* Game-Time2 (Animations)

Which leads me to believe that these are the clock types supported by the game and are referenced as clock types 0 to 2.

### Time representation

Time generally seems to be stored as a number of days and the current time of day in milliseconds.

```c
struct GameTime {
  uint32_t day;
  uint32_t timeOfDayInMs;
};
```

| Clock Type | Time stored at | Remarks |
| --- | --- | --- |
| Real-Time | 0x10AA83B8 | Always increased every timestep. |
| Game-Time | 0x10AA83C0 | Only advances while out of combat, [0x10AA83D8] is 0 and the dialog UI is not visible. |
| Game-Time2 (Anims) | 0x10AA83C8 | Advances as long as the dialog UI is not visible |

### Queues

Each clock type has two queues of timed events. The events are sorted earliest to latest. The secondary queue for each type seems to be used for map initialization, but details are still not known. 

The queued events contain the ``GameTime`` when they will expire. Whenever game time is advanced, each queue is checked for expired events. The system will expire at most 500 events at once before suspecting an infinite loop and breaking out of the function. Infinite loops can happen when expiring an event immediately adds another event that is also expired immediately.

Each event is associated with a subsystem (see table below), which defines the function to be called for expired events. The function is passed a pointer to the expired event as an argument so it can read it's own arguments from the event.

### Event Structure

When an event is added to the timer system, the following structure is used:

```c
struct TimeEvent {
  uint32_t inDays;
  uint32_t inMilliseconds;
  uint32_t subsystem;
  uint32_t padding;
  TimeEventArg args[4];
};

struct TimeEventArgs {
  uint32_t value0;
  uint32_t value1;
  uint32_t value2;
  uint32_t value3;
}
```

### Subsystems

Each subsystem applies only to a single clock type and any event scheduled for a subsystem will be enqueued in the queue for the specified clock type.

If the event type is associated with object handles, it will only be called upon expiry if that object handle is still valid. This restriction does not apply to the "Expire Always Callback", which will even be called if object handles are no longer valid.

Id | Name | field_14 | field_18 | Clock Type | Expired Callback | Expire Always Callback
--- | --- | --- | --- | --- | --- | --- | ---
0 | Debug | 0 | 0x9 | 0 | 0x10061250 | 0x0 
1 | Anim | 1 | 0x1 | 2 | 0x1001b830 | 0x0 
2 | Bkg Anim | 0 | 0x49 | 0 | 0x101f5850 | 0x0 
3 | Fidget Anim | 0 | 0 | 0 | 0x100144c0 | 0x0 
4 | Script | 1 | 0x489 | 1 | 0x1000bea0 | 0x0 
5 | PythonScript | 1 | 0x30000 | 1 | 0x100ad560 | 0x0 
6 | Poison | 1 | 0x51 | 1 | 0x101f5850 | 0x0 
7 | Normal Healing | 1 | 0xA | 1 | 0x1007efb0 | 0x0 
8 | Subdual Healing | 1 | 0xA | 1 | 0x1007eca0 | 0x0 
9 | Aging | 1 | 0 | 1 | 0x101f5850 | 0x0 
10 | AI | 0 | 0xA | 1 | 0x1005f090 | 0x0 
11 | AI Delay | 1 | 0x2 | 1 | 0x100584b0 | 0x0 
12 | Combat | 1 | 0 | 1 | 0x101f5850 | 0x0 
13 | TB Combat | 1 | 0 | 0 | 0x101f5850 | 0x0 
14 | Ambient Lighting | 1 | 0 | 1 | 0x101f5850 | 0x0 
15 | WorldMap | 1 | 0 | 0 | 0x101f5850 | 0x0 
16 | Sleeping | 0 | 0x1 | 0 | 0x101f5850 | 0x0 
17 | Clock | 1 | 0 | 1 | 0x101f5850 | 0x0 
18 | NPC Wait Here | 1 | 0x2 | 1 | 0x100579a0 | 0x0 
19 | MainMenu | 0 | 0x1 | 0 | 0x101f5850 | 0x0 
20 | Light | 0 | 0x9 | 2 | 0x100a8010 | 0x0 
21 | Lock | 1 | 0x2 | 1 | 0x10021230 | 0x0 
22 | NPC Respawn | 1 | 0x2 | 1 | 0x1006deb0 | 0x0 
23 | Decay Dead Bodies | 1 | 0xA | 1 | 0x1007f230 | 0x0 
24 | Item Decay | 1 | 0xA | 1 | 0x101f5850 | 0x0 
25 | Combat-Focus Wipe | 1 | 0xA | 1 | 0x10080510 | 0x0 
26 | Fade | 1 | 0x4209 | 1 | 0x10051c10 | 0x0 
27 | GFadeControl | 1 | 0 | 0 | 0x101f5850 | 0x0 
28 | Teleported | 0 | 0x2 | 1 | 0x10025250 | 0x0 
29 | Scenery Respawn | 1 | 0x2 | 1 | 0x101f5850 | 0x0 
30 | Random Encounters | 1 | 0 | 1 | 0x1009a610 | 0x0 
31 | objfade | 1 | 0x11 | 2 | 0x1004c490 | 0x1004c570 
32 | Action Queue | 1 | 0xA | 1 | 0x100151f0 | 0x0 
33 | Search | 1 | 0x2 | 1 | 0x10046f00 | 0x0 
34 | intgame_turnbased | 0 | 0x9 | 0 | 0x1009a880 | 0x0 
35 | python_dialog | 1 | 0x52 | 0 | 0x100acc60 | 0x0 
36 | encumbered complain | 1 | 0x2 | 1 | 0x10037df0 | 0x0 
37 | PythonRealtime | 1 | 0x30000 | 0 | 0x100ad560 | 0x0 
