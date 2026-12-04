# Print Bindery Signature Planner

Phase 1 of [the program](https://github.com/jortega0033/print-bindery-signature-planner/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Choose a legal signature plan | Optimize group sizes and stock switches | The example chooses eight and four |
| Keep pages in order after folding | Verify the front and back slots with a separate stack model | A changed slot fails the reading check |
| Share the job with the next station | Export faces, cost and source revision | The saved run reopens with the same sheet order |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable inputs and exact results. Exports retain the source revision.

Phase 1 uses fixed saddle-style signature groups of 4, 8, 12 or 16 pages. A section may span groups and must start a new one. The plan handles up to 300 content pages and four entered stock types. It exports a coordinate convention and sheet map.

### Core method

1. Normalize sections into ordered page IDs and allowed stock/signature sizes. Each group consumes consecutive content from one section. Padding occurs only at the section tail. Optimize total stock and stock-change cost, then blank count. Keep a stable order for exact ties.
2. Use dynamic programming over section, first unconsumed page and previous stock. A transition fills a legal group and advances the content position. Include the entered change cost at every stock switch. Save predecessor choices and exact score.
3. For group capacity P and outer-to-inner sheet index i, front face left to right is P minus 2i and 1 plus 2i. Back is 2 plus 2i and P minus 1 minus 2i. Number pages from one within the group. Mark tail positions blank and keep declared front/back viewing directions.
4. Use an independent tiny partition enumerator and a labelled-sheet stack model that rebuilds reading order from the face rows. Verify every content page appears once, blanks appear only where allowed and the sheet cost matches the saved score.

### Data contracts

- Job has indexed sections, page IDs, stock capacity costs and a directed stock-change cost matrix. Signature has source section, ordered content and blank positions.
- Result holds stock, face slots, exact total cost, blank count and source revision.

### Local workflow and failure boundaries

Open the five-page and three-page example, inspect the sheet faces, and export the checked plan. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Two sections have five and three content pages. On one stock, size four costs three and size eight costs five. Choose eight then four for total cost eight and four blanks.
2. One four-page group uses front slots 4 and 1 and back slots 2 and 3. On an eight-page group the inner sheet uses front 6 and 3 and back 4 and 5.
3. A stock switch that costs two can change the best plan. A section with no allowed stock has no plan.
4. BI-Large has 20 sections of 15 pages each. Stock A offers sizes 4, 8 and 16 for 3, 5 and 9 cents. B offers 4, 12 and 16 for 2, 6 and 9. C offers 8, 12 and 16 for 4, 7 and 10. D offers 4, 8 and 12 for 2, 5 and 7. Even sections allow A, B and D, odd sections B, C and D. Charge two cents per stock switch. The optimum is 160 cents. Record proof status and elapsed time.

Match exact minimum cost and tie behavior on 240 small jobs. The five- and three-page fixture costs eight with four blanks.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/print-bindery-signature-planner/issues/1) lists the finish line. Estimated effort is 81 engineer hours.

1. Match exact minimum cost and tie behavior on 240 small jobs. The five- and three-page fixture costs eight with four blanks.
2. Independently rebuild reading order from every returned sheet face and reject a swapped pair of slots.
3. Complete a pinned 300-page 20-section job within 60 seconds on the recorded CPU. In offline Chrome, save, reopen and export the same checked sheet plan.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 BI-01 Define job sections and paper stock | The current scaffold | 13 |
| 2 | #3 BI-02 Choose signatures by exact dynamic programming | #2 BI-01 | 13 |
| 3 | #4 BI-03 Build and verify sheet-face maps | #3 BI-02 | 16 |
| 4 | #5 BI-04 Compare every small legal partition | #2 BI-01 | 13 |
| 5 | #6 BI-05 Build job setup and sheet inspection | #4 BI-03 | 13 |
| 6 | #7 BI-06 Connect offline replay and sheet export | #5 BI-04, #6 BI-05 | 13 |

Freeze inputs in BI-01. The engine follows BI-02 and BI-03. Reference work in BI-04 can start after input format is fixed. The browser and verification tickets bring the results together.
