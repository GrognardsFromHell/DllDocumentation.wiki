This page documents the command line arguments present in vanilla ToEE.

* *-3dsound*

    Prints the list of available miles 3d sound providers to the debug output. Example output:

        Miles Fast 2D Positional Audio initialized.
        01: Aureal A3D Interactive (TM)
        02: Aureal A3D 2.0 (TM)
        03: DirectSound3D Software Emulation
        04: DirectSound3D Hardware Support
        05: DirectSound3D 7+ Software - Pan and Volume
        06: DirectSound3D 7+ Software - Light HRTF
        07: DirectSound3D 7+ Software - Full HRTF
        08: Creative Labs EAX 3 (TM)
        09: Creative Labs EAX 2 (TM)
        10: Creative Labs EAX (TM)
        11: RAD Game Tools RSX 3D Audio
        12: Dolby Surround
        13: Miles Fast 2D Positional Audio

* *-3dsound:NN* or *-3dsound:SSSSS*

    Allows the 3d sound provider used by the Miles sound system to be set. It either allows setting it by index or by name.

* *-rng:SSSSS*

    Sets the random number generator used by the game. Available types: default, arcanum, mt19937ar
    Arcanum is just the basic rand() C function, while default is equivalent to mt199937ar, which is the mersenne twister random number generator.
   
* *-defaultpartyN*
    
    Where N is 1-5. Will add the given number of template PCs to your party and immediately start the game after the difficulty is chosen. The PCs are created from protos 13100-13104.
* *-dialogcheck*

    Runs through all dlg files and performs several sanity checks (dead links, line length, non existing scripts, etc.). Results are printed to the debug output, which has to be enabled for this to do anything meaningful.

* *-dialognumber*

    Shows the response number in front of each dialog line ingame.

* *-startmapNNNN*

    Given any number NNNN, forces the start map to this. **Untested**

* *-scrollfps:NNN*

    Sets a memory location (0x102AC230) with the number after the colon (1000 / that number to be exact). The location seems to never be read. The default number is 60. **Untested**

* *-scrolldist:NNN*

    Sets a memory location (0x10307374) with the number after the colon. Default is 10. **Untested**

* *-mod:SSSSSSS*

    Sets the module name to load to the string after the colon. Default is "ToEE". **Untested**

* *-nofog*

    Clears the init-flag for map_fogging, which probably disables the fog of war ingame. **Untested**

* *-dicetestAAdBB+CC*

    Runs a test of dice rolling and outputs its result to the debug output. The +CC is optional. It runs with AA dice having BB sides and adds CC after the roll. It rolls as often as it can for 10 seconds and then outputs a histogram of how often each roll-result occured. [Example Output](https://gist.github.com/shartte/bf536ec7d08182ae9eeb)