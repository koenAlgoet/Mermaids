```mermaid

sequenceDiagram
    actor Visit Data
    participant Cargo Optimizer as Cargo Optimizer
    participant Optimizer as Optimizer
    participant Ops as Operations
    participant Scale as Weighbridge

    Visit Data ->> Cargo Optimizer: Enter AllowedMax, FirstWeighing, Orders 1..4 (W,V)
    Cargo Optimizer ->> Cargo Optimizer: Send inputs

    Cargo Optimizer ->> Cargo Optimizer: Compute density[i] = Wi / Vi for i=1..4
    Cargo Optimizer ->> Cargo Optimizer: expectedTotal = FirstWeighing + sum(W1..W4)
    Cargo Optimizer ->> Cargo Optimizer: exceed = expectedTotal - AllowedMax

    alt exceed > 0
        Cargo Optimizer ->> Cargo Optimizer: ProRata adjust all orders
        Cargo Optimizer ->> Cargo Optimizer: adjWi = Wi - (Wi/sumW)*exceed
        Cargo Optimizer ->> Cargo Optimizer: adjVi = adjWi / density[i]
        Cargo Optimizer ->> Cargo Optimizer: Write adjusted plan (adjW1..adjW4, adjV1..adjV4)
    else exceed <= 0
        Cargo Optimizer ->> Cargo Optimizer: Keep original plan (no adjustment)
    end
    Cargo Optimizer ->> Optimizer : request Optimize
    Optimizer ->> Cargo Optimizer : OptimizeResponse

    Cargo Optimizer ->> Ops: Execute Order 1 using adjW1
    Ops ->> Cargo Optimizer : executed Order 1

    Ops ->> Scale: Weigh after execution of Order 1
    Scale ->> Cargo Optimizer: actual weight After1

    Cargo Optimizer ->> Cargo Optimizer: Provide actualAfter1
    Cargo Optimizer ->> Cargo Optimizer: expectedAfter1 = FirstWeighing + adjW1
    Cargo Optimizer ->> Cargo Optimizer: variance1 = actualAfter1 - expectedAfter1

    alt variance1 != 0
        Cargo Optimizer ->> Cargo Optimizer: Revise next remaining order
        Cargo Optimizer ->> Cargo Optimizer: planW2 = adjW2 - variance1
        Cargo Optimizer ->> Cargo Optimizer: planV2 = planW2 / density2
        Cargo Optimizer ->> Cargo Optimizer: Update plan for Order 2
    else variance1 == 0
        Cargo Optimizer ->> Cargo Optimizer: No change to remaining plan
    end

    Cargo Optimizer ->> Ops: Execute Order 2 using planW2
    Ops ->> Cargo Optimizer: executed Order 2
    Ops ->> Scale: Weigh after execution Order 2
    Scale ->> Cargo Optimizer: actualAfter2
    Cargo Optimizer ->> Cargo Optimizer: Provide actualAfter2
    Cargo Optimizer ->> Cargo Optimizer: expectedAfter2 = actualAfter1 + planW2
    Cargo Optimizer ->> Cargo Optimizer: variance2 = actualAfter2 - expectedAfter2

    alt variance2 != 0
        Cargo Optimizer ->> Cargo Optimizer: planW3 = adjW3 - variance2
        Cargo Optimizer ->> Cargo Optimizer: planV3 = planW3 / density3
        Cargo Optimizer ->> Cargo Optimizer: Update plan for Order 3
    else variance2 == 0
        Cargo Optimizer ->> Cargo Optimizer: No change to remaining plan
    end
```