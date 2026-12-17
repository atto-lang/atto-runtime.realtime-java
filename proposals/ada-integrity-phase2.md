# Analyzable actor scheduling profile

Non-normative proposal. Tracks #13. Depends on atto-lang/atto-spec#859 and atto-lang/atto-formal-verification#115.

Use existing actor scheduler and supervision. Strict profile requires static topology, bounded resources and fixed priorities; relaxed profile permits explicitly bounded dynamic resources. Java remains soft real-time. Target WCET and interference evidence required before deadline guarantees.

## Acceptance matrix

| Case | Status |
|---|---|
| bounded-mailbox | NOT_EXECUTED |
| priority-ceiling | NOT_EXECUTED |
| nested-lock-order | NOT_EXECUTED |
| no-suspend-in-critical | NOT_EXECUTED |
| absolute-period | NOT_EXECUTED |
| deadline-miss | NOT_EXECUTED |
| bounded-control-path | NOT_EXECUTED |
| hotload-restriction | NOT_EXECUTED |

Reference: https://ada-rapporteur-group.github.io/ARM/Ada_2022/RM-D-13.html
