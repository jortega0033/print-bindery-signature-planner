# Print Bindery Signature Planner

Phase 1 of [the program](https://github.com/jortega0033/print-bindery-signature-planner/issues/8). The engine is planned. The runnable scaffold is available now.

## Product requirements

| User story | First-release behavior | Evidence |
| --- | --- | --- |
| Pick an exact signature plan across folds, sizes and stocks | Find the least-cost legal plan and show why it wins | 240 small jobs match the brute-force result and pass a separate checker |
| Check each face before press setup | Simulate folds, creep and trim and read back page IDs in order | 70 independent reference programs match the simulator |
| Share a checked setup with the next station | Review both faces in Chrome and export the saved plan with its certificate | Offline restart reproduces the sheet map and checked result |

## Technical design

### Runtime and boundaries

Use Python 3.12 and the standard library. The local browser scaffold runs on 127.0.0.1. SQLite saves immutable job revisions and checked results, including the input hash and proof version.

Phase 1 supports jobs up to 320 content pages, 20 sections and four paper stocks. It uses declared press sheet sizes and fold programs. Sections start a new signature. Creep and trim use exact millimetres. Each job offers up to eight programs and four press sheet sizes. The first release handles bounded rectangular sheets on one common panel grid per program.

### Core method

1. Use stable IDs for sections, pages, stock, sheet sizes and programs. Validate declared combinations before planning. A choice names a program, press sheet size and stock. Keep stock switch costs as directed whole cents.
2. Start with blank panel IDs and outward normals for the two faces of each declared sheet. A fold reflects the moving stack over a horizontal or vertical axis, reverses its stack order, flips the panel faces and places it above or below the stationary stack as the step declares. Track an exact transform and physical layer order. A work-and-turn press pass swaps sheet halves and flips the press-facing side before the fold steps.
3. Read physical panels in finished leaf order to assign the page IDs and invert the transforms to map pages to the press faces. Apply declared signed creep per layer along the trim edge and clip to the trim box. Use Fraction for distances and reject layouts whose required page box falls outside the usable panel after that adjustment.
4. Build the reference with independently authored labelled-panel traces and a separate list-of-stacks interpreter. Compare face, position, orientation and folded leaf order. Re-read all content IDs and trailing blanks from the returned face rows.
5. Search the acyclic state graph keyed by section, next content page and previous stock. Enumerate legal choices from the simulated catalog, preserving section order. Prefer total cents, then blanks, then the lexicographic sequence of stable choice IDs. A state advances at least one content page. Only the last signature of a section may have trailing blanks. A stock change charges the entered directed switch cost.
6. The certificate carries the input hash, the selected path and exact suffix scores or an unreachable marker for every state in the finite graph. The checker shares only the input and result formats with the search. It rebuilds legal transitions from the source catalog and independent fold reference. It checks every outgoing choice, zero terminal scores, unreachable-state claims, legal path, score and stable tie order. A separate bounded brute-force oracle enumerates tiny jobs without the search, checker or their transition code.

### Data contracts

- Job contains ordered sections and page IDs, catalogue IDs and a directed stock-change table. The choice table links stock, press sheet and program IDs to a nonnegative cost in cents.
- Stock has a rational caliper. Press sheet declares dimensions and usable bounds. Fold program declares its panel grid, hinges, moving sides, top or bottom landing, and optional work-and-turn pass. Reject duplicate IDs, unknown references and invalid geometry with the source field.
- A sheet face map carries panel ID, page ID or blank marker, physical side, orientation, position and trim box. Coordinates are exact rational millimetres measured from the front-view top left. The back export records its viewing transform.
- A result carries status, input hash, ordered signatures, exact score and per-state proof rows with versioned format. A cancelled, capped or unchecked result cannot be saved as checked. An infeasible result needs an independently checked unreachable start state.

### Benchmark case

BI-Large has 20 sections of 15 pages each. Offer all 20 sections the same 4-, 8-, and 16-page programs on three declared sheet sizes. Provide legal candidates on four stocks, with zero initial stock charge and two cents per change to another stock. For stock D quote 2, 3 and 8 cents for 4, 8 and 16 pages. Add one, two or three cents to each quote for A, B and C respectively. Give each offered program an actual declared fold sequence and sheet fit. The expected optimum is 120 cents and 20 blanks, using two 8-page signatures on stock D per section. The other cheapest possible size mix for a section uses at least one extra cent. Require the exact plan and independent certificate check within 60 seconds. Record the fixture hash, CPU, Python version, elapsed time and checker status. Time starts with job loading and ends when the checker returns.

### Local workflow and failure boundaries

The bindery lead enters a job, checks the computed plan and views both press faces with creep and trim. Save and export the same checked revision in SQLite and JSON. Preserve prior checked revisions if a new input or certificate fails.

## Verification fixtures

These are expected results for the future engine. Keep the fixture expectations independent of production code.

1. Tiny two-section job T01 has five and three content pages. One stock offers only a legal 4-page program at three cents and a legal 8-page program at five cents. The plan uses eight then four, costs eight cents and leaves four blanks. Read back the original page IDs from the sheet map.
2. On a rectangular 100 by 50 mm sheet, reflect the left panel through the hinge at x = 50 onto the right panel. The front point (20, 15) becomes (80, 15) with its face normal flipped. With a one-half mm creep offset along positive x it is at (161/2, 15) before clipping. Use this check alongside full front and back expectations.
3. The 70 pinned reference inputs include parallel folds, right-angle folds and work-and-turn with a half exchange. Include mixed fold sequences, reversed landing order, a labelled corner and nonzero creep and trim. Swap a pair of faces, reverse one panel or remove one fold step and require an independent mismatch.
4. The 240 brute-force jobs cover cost ties, paid stock switches, incompatible sheet choices, tail padding and infeasible sections. Delete a proof row, forge a suffix score, flip the claimed tie winner and change the input hash. Each corrupted certificate must fail.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/print-bindery-signature-planner/issues/1) lists the finish line. Estimated effort is 90 engineer hours.

1. Match exact faces, orientation and page readback on 70 independently checked fold patterns.
2. Match the exhaustive oracle on 240 pinned small jobs. Every exact result must pass the independent certificate checker. Reject corrupted proofs.
3. Finish the pinned 300-page, 20-section job and check its certificate within 60 seconds on the recorded CPU. It costs 120 cents with 20 blanks.
4. Reopen the saved example in offline Chrome and export the identical sheet map and proof. Run the test suite with Python 3.12 on Linux and Windows.

| Ticket | Work | Prerequisites | Estimated hours |
| --- | --- | --- | ---: |
| #2 BI-01 | Define book, stock and fold program inputs | Current scaffold | 13 |
| #3 BI-02 | Simulate layered-paper fold programs | #2 | 17 |
| #4 BI-03 | Confirm faces using an independent fold reference | #2 | 15 |
| #5 BI-04 | Find exact signatures across folds, press sizes and stocks | #3 | 15 |
| #6 BI-05 | Check optimality proofs with a separate checker and oracle | #4, #5 | 15 |
| #7 BI-06 | Review, save and export the checked sheets offline | #6 | 15 |

Start with BI-01. The simulator in BI-02 and independent fold reference in BI-03 can proceed separately after that. BI-04 uses the simulator. BI-05 checks the solver with the separate fold reference. BI-06 uses the checked result in Chrome.
