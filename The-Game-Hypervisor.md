The [Game Hypervisor](https://github.com/Pheonix-org/SplashX6/blob/master/master/core/src/com/shinkson47/SplashX6/game/GameHypervisor.kt) is one of the fastest growing and most commonly mutated places in the project.

It's the control centre for API calls to interact with the games systems, acting as a wrapper for common functions, and an overall game manager. It's also one of the few places that should interact with the GameData directly.

Some of the things it's in charge of include : 
 - Creating, saving and loading a game
 - Preparing the gaming environment (Screen, audio, etc)
 - Unloading and disposing of the game and environment.
 - Selecting and interacting with units
 - Executing turns
 - Hooking events on turns
 - Sending instructions to the camera
 - Misc game utilities.

TODO
API validation,
naming convention