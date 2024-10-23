## Do i have to use *specific version* of an emulator?
Yes.
## Why?
The way different versions of emulators handle memory means that some versions are easier to work with than others. In the future, I plan to increase support for other emulators and versions.
## I'm getting an error about "Unable to enumerate the process modules."
This means that your ProcessId has not been set. This happens when you pass the IGameClient in to the ArchipelagoClient, or can be done manually by setting Memory.CurrentProcId
## Can you add *feature*? 
Maybe, let me know on discord, and i'll see whether it makes sense to add to the library, or if there is another way to solve your problem.
## What features are you planning on adding?
[Click here to see a list of currently planned work](https://github.com/ArsonAssassin/Archipelago.Core/wiki/Planned-Features)
## Linux support?
Unfortunately, this library makes use of windows native libraries to get hold of a running process and use its memory, so this is a windows only library.
## How do I set up and play <game>?
[Click here for a guide](https://github.com/ArsonAssassin/Archipelago.Core/wiki/How-to-start-playing-a-game-using-this-library)