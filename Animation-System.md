The ToEE animation system (called `aas` internally) handles 3D models and how they are animated using skeletal animation. The animation is performed on the CPU in memory and does not offload any computations to the GPU.

As is apparent in some places, the system was written in C++ and uses several classes and vtables.

The system supports up to 5000 loaded models concurrently and stores the data in a global array @ 0x10EFB900.
