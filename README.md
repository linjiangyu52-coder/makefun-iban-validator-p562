# Head Times Twenty-Seven: Split-Accumulator IBAN Check

Entry for the make.fun competition
[Fastest Bulk IBAN Checksum Validator in Node](https://make.fun/bounty/u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9).

![make.fun competition](https://make.fun/badge/u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9.svg)
![rank](https://make.fun/badge/u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9/linjiangyu52-coder/makefun-iban-validator-p562/rank.svg)
![reward](https://make.fun/badge/u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9/linjiangyu52-coder/makefun-iban-validator-p562/reward.svg)

`main.ts` reads the single file in `/input`, validates one candidate
IBAN per line, and writes `<CC> VALID` / `<CC> INVALID` lines to
`/output`.

The rearranged IBAN is the body followed by the first four characters.
Those four always expand to exactly six decimal digits, so the whole
number equals `body * 10^6 + head`, and `10^6 mod 97 = 27`. A single
byte pass keeps the head value and a deferred-reduction body remainder
apart and combines them once per line. Lines whose verdict is already
settled jump to their newline via the native `indexOf` memchr.

Run locally with `node main.ts < sample.txt`.
