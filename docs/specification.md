
# FAULTSCOPE — Technical Specification

## 1. Project Overview

Design and verification of a fault-aware SRAM Built-In Self-Test (MBIST) controller using the March C- algorithm.

## 2. Memory Specifications

| Parameter | Value |
|---|---|
| Memory type | Single-port SRAM |
| Architecture | Behavioural |
| Depth | 256 words |
| Data width | 8 bits |
| Address width | 8 bits |
| Total capacity | 2048 bits |
| Read operation | Synchronous |
| Read latency | 1 clock cycle |
| Write operation | Synchronous |
| Clock edge | Positive edge |
| Reset | Active-low |

## 3. SRAM Interface

Inputs:
- clk
- rst_n
- cs
- we
- addr[7:0]
- wdata[7:0]

Output:
- rdata[7:0]

## 4. Memory Behaviour

- A write occurs when cs=1 and we=1.
- A read occurs when cs=1 and we=0.
- Read data updates on the positive clock edge.
- When cs=0, the output retains its previous value.
- During a write, the read output retains its previous value.
- Reset clears the read output but does not erase the memory array.
- Memory initialization is handled by the verification environment.

## 5. March C- Algorithm

| Element | Direction | Operations |
|---|---|---|
| M0 | Ascending | w0 |
| M1 | Ascending | r0, w1 |
| M2 | Ascending | r1, w0 |
| M3 | Descending | r0, w1 |
| M4 | Descending | r1, w0 |
| M5 | Ascending | r0 |

Total elementary operations:

10 × 256 = 2560

## 6. Fault Models

1. Stuck-at fault
2. Transition fault
3. Address decoder fault
4. Coupling fault

Fault injection will be implemented separately from the synthesizable MBIST controller.

## 7. Verification Objectives

- Verify normal SRAM read/write operations.
- Verify complete March C- execution.
- Verify correct ascending and descending address traversal.
- Detect and report injected faults.
- Capture first failing address and expected/actual data.
- Generate reproducible test results.
