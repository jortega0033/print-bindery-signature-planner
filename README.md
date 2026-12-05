# Print Bindery Signature Planner

Independent print bindery job planning. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8871/ in Chrome.

    python -m print_bindery_signature_planner serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline bindery planner that simulates fold programs, proves the cheapest legal signature plan and exports reproducible sheet maps.

**Score.** Count face-map and readback differences on 70 reference folds, wrong plans on 240 oracle jobs and valid plans rejected or bad proofs accepted by the independent checker. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Simulate fold programs and prove the cheapest legal bindery plan. Match exact faces, orientation and page readback on 70 independently checked fold patterns. | 90 | [#1](https://github.com/jortega0033/print-bindery-signature-planner/issues/1) |
| 2 | Mixed covers. Sixty cover and text block plans preserve page order and stock differences. | 86 | [#9](https://github.com/jortega0033/print-bindery-signature-planner/issues/9) |
| 3 | Custom fold program editor. Import, edit and replay 50 original program revisions with stable face results and field errors. | 89 | [#10](https://github.com/jortega0033/print-bindery-signature-planner/issues/10) |
| 4 | Gang jobs. Fifty small group jobs match exact reference material costs. | 90 | [#11](https://github.com/jortega0033/print-bindery-signature-planner/issues/11) |
| 5 | Revision comparison. Eighty amended books explain each signature and cost change. | 88 | [#12](https://github.com/jortega0033/print-bindery-signature-planner/issues/12) |
| 6 | Print proof export. Thirty job bundles replay each face position and cost locally. | 92 | [#13](https://github.com/jortega0033/print-bindery-signature-planner/issues/13) |

Phase 1 is estimated at 90 engineer hours. The full program is estimated at 535 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/print-bindery-signature-planner/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
