Welcome to the BattleRegeneration wiki!

For formula definitions, see [Formula class](Formula-class) and [RegenDataInfo Class](RegenDataInfo-class).

For localization, see [Localization](Localization)

## How to Create A Formula
Some C# or Visual Basic knowledge is required. [C# tutorial here.](https://www.tutorialspoint.com/csharp/index.htm) [VB tutorial here.](https://www.tutorialspoint.com/vb.net/index.htm)

Declare a class and derive it from Formula. Make sure to add `using BattleRegen` (if using C#) or `Imports BattleRegen` (if using VB) to the top of the mod file.

If defining the class in a standalone code file, it must have the suffix of `.battleregen.cs` (for C# code) or `.battleregen.vb (for VB code), and you need to put it inside the ModuleData folder of a mod. If defining the class as part of your compiled code, call Formula.AddFormula method with the type of the formula you have defined.