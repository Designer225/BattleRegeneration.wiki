Namespace: BattleRegen

Assembly: BattleRegen.dll

An immutable class representing the regeneration data for a given agent in the current regen tick.

```cs
public sealed class RegenDataInfo
```
```vb
Public NotInheritable Class RegenDataInfo
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) -> RegenDataInfo

**Table of Contents**
* [Examples](#Examples)
* [Remarks](#Remarks)
* [Properties](#Properties)

## Examples
C# (copied from 00_builtin.battleregen.cs)
```cs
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
```
VB (copied from 01_vb.battleregen.vb)
```vb
        Public Overrides Function Calculate(data As RegenDataInfo) As Double
            Dim ratio As Double = data.Agent.Health / data.Agent.HealthLimit
            Return 2.5 * data.RegenRate * Math.Sin(Math.PI / 2 * ratio)
        End Function
```
## Remarks
This class replaces the parameters passed in the now-deprecated [Formula.Calcuate(Agent, Double, Double)](Formula-class#calculateagent-double-double), and contains the regeneration data needed for a formula to work. This is done to allow for future introduction of properties hopefully without breaking existing formulas. When Battle Regeneration uses a formula, it passes an instance of this object for the formula to do work.

## Properties
| Property | Description |
| --- | --- |
| [Agent](#Agent) | The agent to be healed. |
| [HealthLimit](#HealthLimit) | The health limit of the agent. The original health limit can be obtained through `Agent.HealthLimit`. |
| [RegenRate](#RegenRate) | The regeneration rate for the agent. |
| [RegenTime](#RegenTime) | The time it takes for the agent to heal from zero to the health limit. |
| [OriginalRegenTime](#OriginalRegenTime) | The time it takes for the agent to heal from zero to full health. |

### Agent
The agent to be healed.
```cs
public Agent Agent { get; }
```
```vb
Public ReadOnly Property Agent As Agent
```
### HealthLimit
The health limit of the agent. The original health limit can be obtained through `Agent.HealthLimit`.
```cs
public float HealthLimit { get; }
```
```vb
Public ReadOnly Property HealthLimit As Single
```
### RegenRate
The regeneration rate for the agent.
```cs
public double RegenRate { get; }
```
```vb
Public ReadOnly Property RegenRate As Double
```
### RegenTime
The time it takes for the agent to heal from zero to the health limit.
```cs
public double RegenTime { get; }
```
```vb
Public ReadOnly Property RegenTime As Double
```
### OriginalRegenTime
The time it takes for the agent to heal from zero to full health.
```cs
public double OriginalRegenTime { get; }
```
```vb
Public ReadOnly Property OriginalRegenTime As Double
```