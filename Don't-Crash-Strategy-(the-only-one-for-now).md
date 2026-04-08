It attaches Guard hooks to GameMain.Update and GameMain.Draw, logs all events and keeps a dict of occured errors by stack trace
Note that it uses HookManager and it doesn't allow multiple hook of same type on a method

## Stuff it exposes:
* `Guard(methodBase)` - it attaches guard hook to a method
* `RemoveGuard(methodBase)` - removes guard
* `Fallback(methodBase, customFinalizer)` - adds Fallback hook with provided JSFinalizer, pass null to detach
* `MapArgs(methodBase, mapper)` - adds ArgMapper, mapper should be `void function(args)`, pass null to detach
* `LogArgs(methodBase)` - adds ArgLogger hook, it's toggle, call again to detach
* `AddCustomPrefix(methodBase, prefix)` - adds CustomPrefix hook with provided JSPrefix, pass null to detach
* `ThrowAt(methodBase, count)` - makes method throw balls count times, then detaches
* `ThrowChanceAt(methodBase, throwProbability)` - makes method throw balls with throwProbability chance, set throwProbability to 0 to detach
* `EndSpriteBatch()` - calls GameMain.spriteBatch.End(), call this manually if you get stuck in 'Begin cannot be called again until End has been successfully called.', but detach all throwers first or you'll get 'Cannot call Present when a render target is active.' inside monogame which is fatal
* `Errors` - an object with all occured errors
* `AutoIsolate` - when set to true debugger will try to attach Guard to TargetSite on errors, this can localize the issue leaving more game code intact, but it will drastically uglify stack traces, so not recommended
* `ReportErrors()` - Prints all occured errors to console, also happens on crash
* `Crash()` - Detaches all Guards and makes GameMain.Update throw once, which should crash the game