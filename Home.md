## how to connect debugger
https://github.com/SomeRandomNoobKekeke/JSForBarotrauma--DLC-testing-/wiki/Debugging

## Core concepts
All stuff is exposed via global Debugger object, or its alias Global.d

Hooks are prebuilt wrappers around harmony patches usually with one simple purpose, hooks can be attached and detached from the game, they are autonomous
HookManager is repository for hooks, it keeps track on all added hooks and patched methods
Hooks don't log or do any actions ob their own, they emit events, and the way debugger reacts to those event controlled by strategy object
Strategy exposes convenient high-level methods for interacting with the game, and in theory you should be able to do everything just using those without touching the hooks






## Don't Crash Strategy (the only one for now)







