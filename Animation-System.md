The ToEE animation system (called `aas` internally) handles 3D models and how they are animated using skeletal animation. The animation is performed on the CPU in memory and does not offload any computations to the GPU.

As is apparent in some places, the system was written in C++ and uses several classes and vtables.

The system supports up to 5000 loaded models concurrently and stores the data in a global array @ 0x10EFB900.

# Initialization

The system is initialized by gamelib_init directly and does not seem to be part of the game system array. Apparently the system was developed as a reusable part, since some functions are passed in as callbacks. 

    typedef int (__cdecl *AasResolveFileFn)(int meshId, char *filenameOut);
    typedef void (__cdecl *AasRunScriptFn)(const char *script);

    struct AasConfig {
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
