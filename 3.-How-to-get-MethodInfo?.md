## 1. from lib object
it's `HostTypeCollection` with all barotrauma and c# types, it's structured like namespaces and types on c# side
it contains HostObjects, you can get Types from them like this `xHost.typeOf(lib.Barotrauma.GameMain)`  
And then get methods with reflection `xHost.typeOf(lib.Barotrauma.GameMain).GetMethod('Draw', lib.HarmonyLib.AccessTools.all)`

## 2. with Global.GetMethod(path) func
It accepts string path to the method, `GetMethod('Barotrauma.GameMain.Draw')`  
It also can accept BindingFlags `GetMethod('Barotrauma.GameMain.Draw', flags)`

## How to get BindingFlags 
You can get them from lib, but you can't combine them
Making something similar on js side is still wip
Workaround for now just add their values with calc and then use xHost.cast(lib.System.Reflection.BindingFlags, value) to cast them