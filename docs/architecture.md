# Architecture

Use stable IDs for sections, pages, stock, sheet sizes and programs. Validate declared combinations before planning. A choice names a program, press sheet size and stock. Keep stock switch costs as directed whole cents. The engine and independent reference read the same input shapes. Keep their calculations separate. The browser uses the saved revision for inspection and export.

| Path | Ticket | Phase | Responsibility |
| --- | --- | ---: | --- |
| `print_bindery_signature_planner/contracts.py` | #2 BI-01 | 1 | Define book, stock and fold program inputs. |
| `print_bindery_signature_planner/imposition.py` | #3 BI-02 | 1 | Simulate layered-paper fold programs. |
| `print_bindery_signature_planner/fold_reference.py` | #4 BI-03 | 1 | Confirm faces using an independent fold reference. |
| `print_bindery_signature_planner/signatures.py` | #5 BI-04 | 1 | Find exact signatures across folds, press sizes and stocks. |
| `print_bindery_signature_planner/proof_check.py` | #6 BI-05 | 1 | Check optimality proofs with a separate checker and oracle. |
| `print_bindery_signature_planner/oracle.py` | #6 BI-05 | 1 | Check optimality proofs with a separate checker and oracle. |
| `print_bindery_signature_planner/browser.py` | #7 BI-06 | 1 | Review, save and export the checked sheets offline. |
| `print_bindery_signature_planner/verification.py` | #7 BI-06 | 1 | Review, save and export the checked sheets offline. |

The scaffold entry point starts a loopback server and serves its static page. The planned modules name their implementation tickets. See the [phase 1 plan](PROJECT-PLAN.md) for the engine contracts and fixture values.
