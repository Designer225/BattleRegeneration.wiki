Namespace: BattleRegen

Assembly: BattleRegen.dll

Represents a formula used by the mod for health regen calculation. When the game starts, Battle Regeneration will search for all `*.battleregen.cs` files inside the `ModuleData` folder of every mod, if it exists, and then compile and load them, constructing a single instance of each class that derives from `Formula` for use by the main mod.

```csharp
public abstract class Formula : IComparable<Formula>
```
Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) -> Formula

Implements [IComparable](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1)\<[Formula]()\>

## Examples
Directly copied from 00_builtin.battleregen.cs:
```csharp
using BattleRegen;
using System;
using TaleWorlds.MountAndBlade;

namespace BattleRegen.Formulas
{
    public sealed class LinearFormula : Formula
    {
        public override string Name => "{=BattleRegen_Linear}Linear";

        public override string Id => "00_Linear";

        // Built-in values must go to the very bottom. Linear should be the very, very bottom.
        public override int Priority => int.MinValue;

        public override double Calculate(Agent agent, double regenRate, double regenTime)
        {
            return regenRate;
        }
    }

    public sealed class QuadraticFormula : Formula
    {
        public override string Name => "{=BattleRegen_Quadratic}Quadratic";

        public override string Id => "01_Quadratic";

        // Built-in values must go to the very bottom. Quadratic should be right behind Linear.
        public override int Priority => int.MinValue;

        public override double Calculate(Agent agent, double regenRate, double regenTime)
        {
            // d = v0*t + (a*t^2)/2 -> 0 = (a*t^2)/2 + v0*t - d
            double maxRegenRate = 2 * regenRate;
            double regenChangeRate = -maxRegenRate / regenTime;

            if (SolveForFactors(regenChangeRate / 2.0, maxRegenRate, -agent.Health, out double t1, out double t2))
            {
                if (t1 >= 0 && t1 < regenTime)
                    regenRate = maxRegenRate * (regenTime - t1) / regenTime;
                else if (t2 >= 0 && t2 < regenTime)
                    regenRate = maxRegenRate * (regenTime - t2) / regenTime;
                else regenRate = 0;
            }

            return regenRate;
        }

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

    public sealed class EveOnlineFormula : Formula
    {
        public override string Name => "{=BattleRegen_EveOnline}EVE Online";

        public override string Id => "02_EveOnline";

        // Built-in values must go to the very bottom. EveOnline should be right behind Quadratic.
        public override int Priority => int.MinValue;

        public override double Calculate(Agent agent, double regenRate, double regenTime)
        {
            double healthToMaxRatio = agent.Health / agent.HealthLimit;
            return 10 * regenRate * (Math.Sqrt(healthToMaxRatio) - healthToMaxRatio);
        }
    }
}
```

## Properties
### Name
The name of the formula.
```csharp
public abstract string Name { get; }
```
### Id
The Id of the formula.
```csharp
public abstract string Id { get; }
```
### Priority
The priority of the formula in a list of `Formula`s. A `Formula` with a lower `Priority` is placed ahead in such a list. The default value is 0.
```csharp
public virtual int Priority => 0;
```
## Methods
### ToString()
Returns the localized name of the formula.
```csharp
public override string ToString()
```
### Calculate(Agent, Double, Double)
Performs calculation with this formula, given the parameters, and returns a value. Subclasses must provide their own implementations of this method.
```csharp
public abstract double Calculate(Agent agent, double regenRate, double regenTime);
```
### GetFormulas()
Reads and loads all files with the ```battleregen.cs``` suffix, compiles them, creates an instance of each subtype of ```Formula``` within the compiled code, and returns the instances. This will only happen once; subsequent calls will return the formulas created by the first call.
```csharp
public static DefaultDropdown<Formula> GetFormulas()
```
### CompareTo()
Compares the current formula with the other formula. Formulas are sorted first by `Priority` and then by `Id`.
```csharp
public int CompareTo(Formula other)
```
Implements
[CompareTo(T)](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1.compareto)