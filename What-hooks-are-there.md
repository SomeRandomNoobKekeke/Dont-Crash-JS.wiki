* `Guard` - it just swallows exceptions, but after 3 exceptions it breaks, it doesn't detach it just emits GuardBreakEvent
* `CrashHandler` - singleton hook that's attaching to Program.CrashHandler to add more info to the final log
* `Thrower` - it skips method and make it so it throws _**the balls**_ exception at the end, it does that N times then emits ThrowerStopedEvent which usually means "detach me"
* `ChanceThrower` - it makes method throw with some probability\
* `Fallback` - this is just custom finalizer, it's a method that runs after some method accepts its args and exception it can change result, pass or swallow the exception, is accepts func that should match `public delegate Exception JSFinalizer(object __instance, LilParamTable __args, FakeRefObject __result, Exception __exception);`
* `ArgLogger` - it logs the args, but it uses ToString()
* `ArgMapper` - it accepts func that can log or change args
* `CustomPrefix` - this is just normal prefix, it accepts func that must match `public delegate bool JSPrefix(object __instance, LilParamTable __args, FakeRefObject __result);`