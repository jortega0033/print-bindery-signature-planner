# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `print_bindery_signature_planner/server.py` | BI-01 | Loopback entry point and static resource allowlist. |
| `print_bindery_signature_planner/contracts.py` | BI-01 | Define job sections and paper stock. |
| `print_bindery_signature_planner/signatures.py` | BI-02 | Choose signatures by exact dynamic programming. |
| `print_bindery_signature_planner/imposition.py` | BI-03 | Build and verify sheet-face maps. |
| `print_bindery_signature_planner/oracle.py` | BI-04 | Compare every small legal partition. |
| `print_bindery_signature_planner/browser.py` | BI-05 | Build job setup and sheet inspection. |
| `print_bindery_signature_planner/verification.py` | BI-06 | Connect offline replay and sheet export. |

The input module freezes data shapes used by the engine. Tests compute expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
