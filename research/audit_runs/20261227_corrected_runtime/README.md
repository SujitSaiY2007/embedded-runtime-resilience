# K.10 campaign on the corrected runtime (27 December 2026)

On the corrected runtime, P4's advantage in CF04 and CF07 does not hold. The policies that lack an attempt limit, P2 and P3, still leave the episode open in CF05 and CF06.

## Why it was rerun

The [27 October audit](../../closure/FINAL_RUNTIME_AND_K10_AUDIT_2026-10-27.md) lists four runtime corrections. The committed runtime held only the two for slot exhaustion, so the [27 October data](../20261027_112620/k10_runs.csv) still contains the open-episode defect. This run adds the other two:

- A stale target closes the episode and gives back its quarantine slot.
- Recovery returns `OUTCOME_QUEUE_FULL` when the queue has no room, without using an attempt.

## Design

16 case families, 5 policies and 5 repetitions: 400 executions. All 400 rows report `harness_ok=1`, and a second run produced identical files. Built with GCC on Linux. This is a host simulation, not a hardware test.

## What changed

40 of 400 rows differ from the 27 October data, all in P0 to P3.

| Family | 27 October, P0 to P3 | Corrected, P0 to P3 | P4, both runs |
| --- | --- | --- | --- |
| CF04 association ambiguity | `STALE_REF`, episode open | `STALE_REF`, episode closed | `TERMINAL_ESCALATE`, closed |
| CF07 subsequent fault | `EPISODE_FULL`, episode open | `SUCCESS` in 1 attempt, closed | `SUCCESS` in 1 attempt, closed |

In CF04 the reported outcome still differs: P4 escalates explicitly, while P0 to P3 report a stale reference.

Outcomes over the 16 families per policy:

| Policy | Success | Escalate | Degrade | Stale ref | No terminal | Episode full | Episode left open |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| P0 | 9 | 6 | 0 | 1 | 0 | 0 | 0 |
| P1 | 12 | 1 | 2 | 1 | 0 | 0 | 0 |
| P2 | 12 | 0 | 1 | 1 | 2 | 0 | 2 |
| P3 | 12 | 0 | 1 | 1 | 2 | 0 | 2 |
| P4 | 12 | 2 | 2 | 0 | 0 | 0 | 0 |

## What it supports

- P0, P1 and P4 close every episode. P2 and P3 leave it open in CF05 and CF06.
- P1, a fixed retry followed by a reset, matches P4 on success count and episode closure.
- P2 still recovers in one attempt in CF16, against three for P4.

## Note on the report generator

`evaluate_k10_advantage.py --report` writes fixed text that calls CF04 and CF07 a "genuine P4 advantage". That text does not describe this data, so no generated report is stored here.
