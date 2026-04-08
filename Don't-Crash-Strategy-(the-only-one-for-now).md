It attaches Guard hooks to GameMain.Update and GameMain.Draw, logs all events and keeps a dict of occured errors by stack trace

## Stuff it exposes:
* `Guard(methodBase)` - it attaches guard hook to a method
* `Guard(methodBase)` - it attaches guard hook to a method
* `Guard(methodBase)` - it attaches guard hook to a method

      RemoveGuard(methodBase) { return self.RemoveGuard(methodBase) },
      Fallback(methodBase, customFinalizer) { return self.Fallback(methodBase, customFinalizer) },
      MapArgs(methodBase, mapper) { return self.MapArgs(methodBase, mapper) },
      LogArgs(methodBase) { return self.LogArgs(methodBase) },
      AddCustomPrefix(methodBase, prefix) { return self.AddCustomPrefix(methodBase, prefix) },
      ThrowAt(methodBase, count) { return self.ThrowAt(methodBase, count) },
      ThrowChanceAt(methodBase, throwProbability) { return self.ThrowChanceAt(methodBase, throwProbability) },
      EndSpriteBatch() { return self.EndSpriteBatch() },

      get Errors() { return [...self.ErrorMap.values()] },
      get AutoIsolate() { return self.AutoIsolate },
      set AutoIsolate(value) { self.AutoIsolate = value },
      ReportErrors() { self.ReportErrorsBeforeQuit() },
      Crash() { self.Crash() },