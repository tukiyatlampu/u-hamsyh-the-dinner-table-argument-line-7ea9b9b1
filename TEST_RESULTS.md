# TEST_RESULTS — u-hamsyh-the-dinner-table-argument-line-7ea9b9b1

## 1. Entry
- Line: "Put ketchup on sushi; if the chef gets to skip cooking, I get to skip respecting him."
- Length: 85 characters (gate: 1–180), 17 words (limit 25), exactly one sentence, single line, UTF-8, no surrounding whitespace.

## 2. Judge critique (SolAPI gpt-6.1-sol, harsh critic)
- Draft ("Bread should cost more than the main course; … I'm tipping the butter 20%"): **81/100**. Fix applied per the judge: the Paul Hollywood detour blunted the price opinion; the line is now one sharp take with a recontextualizing second beat (raw fish = the chef skipping cooking).
- Final line: the judge's replacement, adopted as written. Honest note: the replacement was NOT re-scored in a third pass, so no score ≥95 is claimed for the shipped line — it is the judge's own fix for the stated weakness.

## 3. Local QA (zero-fail)
- `node --check main.ts`: OK (Node v24.22.1, no type annotations).
- Run 1 (`MAKEFUN_OUTPUT_DIR=/tmp/out1`): exit 0, output "Put ketchup on sushi; if the chef gets to skip cooking, I get to skip respecting him."
- Run 2 (`MAKEFUN_OUTPUT_DIR=/tmp/out2`): exit 0, output identical.
- `cmp` of both `entry.txt` outputs: byte-identical.
- Gate validation inside main.ts: length, at most 25 words, exactly one terminator, single line, no double spaces, no control characters, read-back byte-identical — all enforced at runtime; any violation throws.

## 4. Package checklist
- main.ts at root, Node 22 TypeScript, no type annotations.
- README.md starts with the 3 live make.fun badges (badge, rank, reward).
- LICENSE: MIT (full text, OSI-approved).
- .makefun/owner.json: exactly 58 bytes, wallet G9dDsodYieJBpsE5wBZS2drwBBRrRCF6ait6z7fhdod.
- No entry.txt shipped in the package (written at grade time only).
- No secrets in the package.
