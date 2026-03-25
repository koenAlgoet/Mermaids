# Two Order Scenario - Cargo Optimization

## Scenario Values

| Phase | Item | W | V |
|-------|------|-------|-------|
| **Initiation** | Allowed Max gross weight | **43,000** | |
| | Order 1 | 20,000 | 18,000 |
| | Order 2 | 15,000 | 14,000 |
| **First Weighing** | First weighing | 10,000 | |
| | Expected Total gross weight | **45,000** | |
| | Expected Exceeding Max gross Weight | **2,000** | |
| **Adjusted Quantities** | Order 1 planned | 18,857 | 16,971 |
| | Order 2 planned | 14,143 | 13,200 |
| **After Order 1** | Actual weight | 28,900 | |
| | Order 2 re-planned | 14,100 | 13,160 |
| **After Order 2** | Third weighing | 42,950 | |
| | Final (Allowed - Actual) | **-50** | |

## Sequence Diagram

```mermaid

sequenceDiagram
    actor Visit Data
    participant Cargo Optimizer as Cargo Optimizer
    participant Optimizer as Optimizer
    participant Ops as Operations
    participant Scale as Weighbridge

    Visit Data ->> Cargo Optimizer: AllowedMax=43000, FirstWeighing=10000, O1(W:20000,V:18000), O2(W:15000,V:14000)
    Cargo Optimizer ->> Cargo Optimizer: gets input

    Cargo Optimizer ->> Cargo Optimizer: density1 = 20000/18000 = 1.111, density2 = 15000/14000 = 1.071
    Cargo Optimizer ->> Cargo Optimizer: expectedTotal = 10000 + (20000+15000) = 45000
    Cargo Optimizer ->> Cargo Optimizer: exceed = 45000 - 43000 = 2000

    alt exceed > 0
        Cargo Optimizer ->> Cargo Optimizer: ProRata adjust: total weight = 35000, exceed = 2000
        Cargo Optimizer ->> Cargo Optimizer: O1: adjW1 = 20000 - (20000/35000)*2000 = 18857
        Cargo Optimizer ->> Cargo Optimizer: O1: adjV1 = 18857 / 1.111 = 16971
        Cargo Optimizer ->> Cargo Optimizer: O2: adjW2 = 15000 - (15000/35000)*2000 = 14143
        Cargo Optimizer ->> Cargo Optimizer: O2: adjV2 = 14143 / 1.071 = 13200
        Cargo Optimizer ->> Cargo Optimizer: Write adjusted plan (O1: W=18857,V=16971 | O2: W=14143,V=13200)
    else exceed <= 0
        Cargo Optimizer ->> Cargo Optimizer: Keep original plan (no adjustment)
    end
    Cargo Optimizer ->> Optimizer : request Optimize
    Optimizer ->> Cargo Optimizer : OptimizeResponse

    Cargo Optimizer ->> Ops: Execute Order 1 using adjW1=18857, adjV1=16971
    Ops ->> Cargo Optimizer : executed Order 1

    Ops ->> Scale: Weigh after execution of Order 1
    Scale ->> Cargo Optimizer: actual weight After1 = 28900

    Cargo Optimizer ->> Cargo Optimizer: actualAfter1 = 28900
    Cargo Optimizer ->> Cargo Optimizer: expectedAfter1 = 10000 + 18857 = 28857
    Cargo Optimizer ->> Cargo Optimizer: variance1 = 28900 - 28857 = +43

    alt variance1 != 0
        Cargo Optimizer ->> Cargo Optimizer: Revise remaining order by variance = +43
        Cargo Optimizer ->> Cargo Optimizer: planW2 = 14143 - 43 = 14100
        Cargo Optimizer ->> Cargo Optimizer: planV2 = 14100 / 1.071 = 13160
        Cargo Optimizer ->> Cargo Optimizer: Update plan for Order 2 (W=14100, V=13160)
    else variance1 == 0
        Cargo Optimizer ->> Cargo Optimizer: No change to remaining plan
    end

    Cargo Optimizer ->> Ops: Execute Order 2 using planW2=14100, planV2=13160
    Ops ->> Cargo Optimizer: executed Order 2
    Ops ->> Scale: Weigh after execution Order 2
    Scale ->> Cargo Optimizer: actualAfter2 = 42950
    Cargo Optimizer ->> Cargo Optimizer: actualAfter2 = 42950
    Cargo Optimizer ->> Cargo Optimizer: expectedAfter2 = 28900 + 14100 = 43000
    Cargo Optimizer ->> Cargo Optimizer: variance2 = 42950 - 43000 = -50

    alt variance2 != 0
        Cargo Optimizer ->> Cargo Optimizer: Final result: 42950 kg (under limit by 50 kg)
    else variance2 == 0
        Cargo Optimizer ->> Cargo Optimizer: No additional adjustment needed
    end
```
