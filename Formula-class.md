Namespace: BattleRegen

Assembly: BattleRegen.dll

Represents a formula used by the mod for health regen calculation. When the game starts, Battle Regeneration will search for all `*.battleregen.cs` and `*.battleregen.vb` files inside the `ModuleData` folder of every mod, if it exists, and then compile and load them, constructing a single instance of each class that derives from `Formula` for use by the main mod.

```csharp
public abstract class Formula : IComparable<Formula>
```
```vb
Public MustInherit Class Formula
    Implements IComparable(Of Formula)
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) -> Formula

Implements [IComparable](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1)\<[Formula](#)\>

**Table of Contents**
* [Examples](#Examples)
* [Remarks](#Remarks)
* [Properties](#Properties)
* [Methods](#Methods)

## Examples
C# (copied from 00_builtin.battleregen.cs)
```cs
// The following (or their VB equivalent) should be what you need to put at the top of any code file.
using BattleRegen;
using System;
using TaleWorlds.MountAndBlade;

// Namespaces are recommended for organization purposes. You do not need to define your formulas in the BattleRegen.Formulas namespace. In fact, you are discouraged from
// doing so, since it's meant for Battle Regeneration's formulas.
// Supported languages: C# and Visual Basic. Make sure code files end in .battleregen.cs (C#) or .battleregen.vb (Visual Basic).
namespace BattleRegen.Formulas
{
    // Linear regen formula
    public sealed class LinearFormula : Formula
    {
        // You must define this property.
        public override string Name => "{=BattleRegen_Linear}Linear";

        // You must define this property. Battle Regeneration use this to sort when formulas have the same priority.
        public override string Id => "00_Linear";

        // Built-in values must be loaded first. Linear should be the very, very first.
        // By default this property is defined to return 0. Battle Regeneration use this to sort formulas first; see above in case of a priority tie (which is usually).
        public override int Priority => int.MinValue;

        // You must define this method as it is called by the game when regenerating.
        public override double Calculate(RegenDataInfo data)
        {
            return data.RegenRate;
        }
    }

    // Quadratic regen formula
    public sealed class QuadraticFormula : Formula
    {
        public override string Name => "{=BattleRegen_Quadratic}Quadratic";

        public override string Id => "01_Quadratic";

        // Built-in values must be loaded first. Quadratic should be right behind Linear.
        public override int Priority => int.MinValue;

        public override double Calculate(RegenDataInfo data)
        {
            // d = v0*t + (a*t^2)/2 -> 0 = (a*t^2)/2 + v0*t - d
            double maxRegenRate = 2 * data.RegenRate;
            double regenChangeRate = -maxRegenRate / data.OriginalRegenTime;

            if (SolveForFactors(regenChangeRate / 2.0, maxRegenRate, -data.Agent.Health, out double t1, out double t2))
            {
                if (t1 >= 0 && t1 < data.RegenTime)
                    return maxRegenRate * (data.RegenTime - t1) / data.RegenTime;
                else if (t2 >= 0 && t2 < data.RegenTime)
                    return maxRegenRate * (data.RegenTime - t2) / data.RegenTime;
            }

            return 0.0;
        }

        // Helper method for the above formula - yes, you can do that
        private bool SolveForFactors(double a, double b, double c, out double x1, out double x2)
        {
            x1 = 0;
            x2 = 0;
            double discriminant = b * b - 4 * a * c;
            if (discriminant < 0) return false;

            double sqrtDiscriminant = Math.Sqrt(discriminant);
            x1 = (-b + sqrtDiscriminant) / (2 * a);
            x2 = (-b - sqrtDiscriminant) / (2 * a);
            return true;
        }
    }

    // EVE Online regen formula
    public sealed class EveOnlineFormula : Formula
    {
        public override string Name => "{=BattleRegen_EveOnline}EVE Online";

        public override string Id => "02_EveOnline";

        // Built-in values must be loaded first. EveOnline should be right behind Quadratic.
        public override int Priority => int.MinValue;

        public override double Calculate(RegenDataInfo data)
        {
            double healthToMaxRatio = data.Agent.Health / data.Agent.HealthLimit;
            return 10 * data.RegenRate * (Math.Sqrt(healthToMaxRatio) - healthToMaxRatio);
        }
    }
}
```
VB (copied from 01_vb.battleregen.vb)
```vb
' I'm not as well-versed in VB as I'm in C#. Apologies if it look bad.
Imports BattleRegen
Imports System
Imports TaleWorlds.MountAndBlade

Namespace BattleRegen.Formulas
    ' Sine regen formula - credit: WyrdOh (https://forums.nexusmods.com/index.php?showtopic=8702373/#entry86794963)
    ' Rewritten in VB as an example. I personally prefer C#, but VB works.
    Public NotInheritable Class SineFormula
        Inherits Formula
        Public Overrides ReadOnly Property Name As String = "{=BattleRegen_Sine}Sine"

        Public Overrides ReadOnly Property Id As String = "03_Sine"

        ' Built-in values must be loaded first. Sine should be right behind EveOnline.
        Public Overrides ReadOnly Property Priority As Integer = Integer.MinValue

        Public Overrides Function Calculate(data As RegenDataInfo) As Double
            Dim ratio As Double = data.Agent.Health / data.Agent.HealthLimit
            Return 2.5 * data.RegenRate * Math.Sin(Math.PI / 2 * ratio)
        End Function
    End Class
End Namespace
```
## Remarks
There are two ways to define a formula. The first is to create a `.battleregen.cs` or `.battleregen.vb` file (depending on your programming language preference) inside a module's ModuleData directory, and then declare a class that derives from [Formula](#) and implements or overrides its members. The other way to define is to declare a class that derives from [Formula](#) in your mod's source code.

If doing the first approach, Battle Regeneration will compile the code file and add an instance of the class to the available formulas. If doing the second approach, Battle Regeneration will not; you will have to call [AddFormula\<T\>()](#addformulat) or [AddFormula(Type)](#addformulatype), preferably when the game starts.

Formulas are sorted, first by [`Priority`](#priority), then by [`Id`](#id). `Id` must be defined, while `Priority` defaults to 0. Formulas predefined by Battle Regeneration each have a priority of [`Int32.MinValue`](https://docs.microsoft.com/en-us/dotnet/api/system.int32.minvalue), but in most cases you do not need to override `Priority`. You must define [`Name`](#name) and [`Calculate()`](#CalculateRegenDataInfo), as well, but that's about it.

## Properties
| Property | Description |
| --- | --- |
| [Formulas](#Formulas) | Returns a list of formulas loaded by the mod. |
| [Name](#Name) | The name of the formula. |
| [Id](#Id) | The ID of the formula. |
| [Priority](#Priority) | The priority of the formula in a list of `Formula`s. A `Formula` with a lower `Priority` is placed ahead in such a list. The default value is 0. |
### Formulas
Returns a list of formulas loaded by the mod.
```csharp
public static IEnumerable<Formula> Formulas { get; }
```
```vb
Public Shared ReadOnly Property Formulas As IEnumerable(Of Formula)
```
### Name
The name of the formula.
```csharp
public abstract string Name { get; }
```
```vb
Public MustOverride ReadOnly Property Name As String
```
### Id
The ID of the formula.
```csharp
public abstract string Id { get; }
```
```vb
Public MustOverride ReadOnly Property Id As String
```
### Priority
The priority of the formula in a list of `Formula`s. A `Formula` with a lower `Priority` is placed ahead in such a list. The default value is 0.
```csharp
public virtual int Priority => 0;
```
```vb
Public Overridable ReadOnly Property Priority As Integer = 0
```
## Methods
| Method | Description |
| --- | --- |
| [ToString()](#ToString) | Returns the localized name of the formula. |
| [Calculate(RegenDataInfo)](#CalculateRegenDataInfo) | Performs calculation with this formula, given regeneration data, and returns a value. |
| [Calculate(Agent, Double, Double)](#CalculateAgent-Double-Double) | **Obsolete.**<br />Performs calculation with this formula, given regeneration data, and returns a value. |
| [CompareTo(Formula)](#CompareToFormula) | Compares the current formula with the other formula. |
| [AddFormula\<T\>()](#AddFormulaT) | Adds a formula, given the type parameter. If two formulas with the same [Id](#id) exists, the one being added will replace the other. |
| [AddFormula(Type)](#AddFormulaType) | Adds a formula, given the type parameter. If two formulas with the same [Id](#id) exists, the one being added will replace the other. |
### ToString()
Returns the localized name of the formula.
```csharp
public override string ToString()
```
```vb
Public Overrides Function ToString() As String
```
### Calculate(RegenDataInfo)
Performs calculation with this formula, given regeneration data, and returns a value. Subclasses should provide their own implementation of this method, for this method returns zero by default.
```cs
public virtual double Calculate(RegenDataInfo data)
```
```vb
Public Overridable Function Calculate(data as RegenDataInfo)
```
#### Parameters
* `data` [RegenDataInfo](RegenDataInfo-class) - The regeneration data information. See [RegenDataInfo](RegenDataInfo-class).
#### Returns
[Double](https://docs.microsoft.com/en-us/dotnet/api/system.double) - The modified regeneration rate.
### ~Calculate(Agent, Double, Double)~
_Obsolete. Superseded by [Calculate(RegenDataInfo)](#CalculateRegenDataInfo); override that method instead._

Performs calculation with this formula, given regeneration data, and returns a value. Subclasses should provide their own implementation of this method, for this method returns zero by default.

Obsoleted in v1.2.4; override [Calculate(RegenDataInfo)](#CalculateRegenDataInfo) instead. This method only remains for compatibility reasons.
```csharp
[Obsolete("Superseded by Calculate(RegenDataInfo); override that method instead.")]
public virtual double Calculate(TaleWorlds.MountAndBlade.Agent agent, double regenRate, double regenTime);
```
```vb
<Obsolete("Superseded by Calculate(RegenDataInfo); override that method instead.")>
Public Overridable Function Calculate(agent As TaleWorlds.MountAndBlade.Agent, regenRate As Double, regenTime As Double) As Double
```
#### Parameters
* `agent` TaleWorlds.MountAndBlade.Agent - The agent whose stat will be used for calculation.
* `regenRate` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double) - The regeneration rate for the specified agent.
* `regenTime` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double) - The time it takes for the specified agent to be fully healed from zero.
#### Returns
[Double](https://docs.microsoft.com/en-us/dotnet/api/system.double) - The modified regeneration rate.
### CompareTo(Formula)
Compares the current formula with the other formula. Formulas are sorted first by `Priority` and then by `Id`.
```csharp
public int CompareTo(Formula other)
```
```vb
Public Function CompareTo(other As Formula) As Integer Implements System.IComparable(Of BattleRegen.Formula).CompareTo
```
#### Parameters
* `other` Formula - The object to be compared to.
#### Returns
[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32) - A value indicating the current object's relative position to the other.
#### Implements
[CompareTo(T)](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1.compareto)
### AddFormula\<T\>()
Adds a formula, given the type parameter. If two formulas with the same [Id](#id) exists, the one being added will replace the other.
```csharp
public static bool AddFormula<T>() where T : Formula
```
```vb
Public Shared Function AddFormula(Of T As Formula)() As Boolean
```
#### Type Parameters
* `T` A subtype of [Formula](#).
#### Returns
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean) - Whether the addition is successful.
### AddFormula(Type)
Adds a formula, given the type parameter. If two formulas with the same [Id](#id) exists, the one being added will replace the other.
```csharp
public static bool AddFormula(Type type)
```
```vb
Public Shared Function AddFormula(type As Type) As Boolean
```
#### Parameters
`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type) - A [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type) representing the subtype of [Formula](#).
#### Returns
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean) - Whether the addition is successful.