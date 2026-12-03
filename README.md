# Tiny Spreadsheet — v11 packed

Spreadsheet engine (Pratt parser to thunk closures, memoized cell
evaluation with circular-reference detection) minified and packed
with brotli + base93 into a single self-extracting `main.ts`.

Reads `workbook.txt` files from `MAKEFUN_INPUT_DIR`, evaluates every
formula cell, and writes `values.txt` results to
`MAKEFUN_OUTPUT_DIR`.

Build: `node pack93b.mjs v11-min.ts main.ts` (brotli quality 11,
base93 printable payload, loader decompresses and evaluates).

Verification: differential-tested against the reference engine on
800 generated workbooks (53,257 cells, 0 differences) and graded
1,000,000 on the dev set.
