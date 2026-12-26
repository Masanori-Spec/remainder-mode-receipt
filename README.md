# RemainderModeReceipt

[配布ZIPをダウンロード](./RemainderModeReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A local regression workbench for migrations between Python floating-point **%**, **math.fmod**, and **math.remainder**. These operations can return different signed values, signed zeros, exceptions and results near representable boundaries. Record both exact quotient/remainder evidence and actual binary64 output, then find the minimum permitted set of policy changes preserving declared observations. This is not integer modulo compatibility or a general numerical-accuracy guarantee.

Example: -7 % 3 returns 2, fmod(-7,3) returns -1; for remainder(3,2) the nearest even quotient is 2, yielding -1. More subtly, on the tested runtime -1e-100 % 3 rounds to 3 (the divisor), while fmod retains the small negative value. A bound on the mathematical remainder does not imply the rounded output strictly satisfies it. Examples 12/13 preserve that distinction and the exact reconstruction error.

## Run offline

Requirements: CPython 3.12, IEEE binary64, round-to-nearest and matching runtime probes (verified 3.12.16). Standard library only; no network, accounts, packages, arbitrary expressions or shell evaluation. The CPython runtime and platform libm are external, not bundled.

```sh
python3 -B remainder_mode.py plan examples/01-floor-vs-trunc.json --out receipt.json --export replay
python3 -B remainder_mode.py check examples/01-floor-vs-trunc.json receipt.json
python3 -B replay/replay.py replay/recipe.json --out-dir rerun
```

Use fresh paths. Certified match/repair exports standalone replay.py, recipe, trace, observations, exact report bytes (16-digit lowercase big-endian binary64 result word + LF; E + LF for exception) and per-pair remainder details. These are the application's report bytes, not stdout from CPython's math function. The inherited diagnostic field names exit_code and stderr_hex mean 0/1 and encoded diagnostic JSON; they are not subprocess status or stderr. A HOLD receipt includes evidence but has no accepted output/export. Plan/replay exit 0 certified; 3 HOLD; 2 malformed input or I/O. Check recomputes the entire receipt and returns 0 for a matching successful or HOLD receipt.

## Contract v1

- 1–48 independent sites with old and 1–5 distinct choices, first choice=initial candidate. Stage 0 empty; each subsequent site evaluates a selected batch independently, not the previous site's output. 1–6 fixtures; each has exact batch keys A/B/C/S/O and probes. Each batch <=24 pairs of ordered operand strings; duplicate occurrences preserved. Literal <=48 characters and combined <=4096 per fixture. Up to 16 unique nonempty lowercase hex byte probes (1–8 bytes).
- Policy: batch, mode modulo/fmod/remainder, swap boolean. Mode modulo invokes float %, fmod invokes math.fmod, remainder invokes math.remainder. swap reverses effective operand order (original and effective literals both recorded). No other methods, user expressions or dynamic function dispatch supplied by user.
- Operand literals: decimal strings with optional sign/fraction/exponent (e/E followed by optional sign and 1–3 exponent digits); nan, inf, -inf; or bits: followed by 16 lowercase hex digits encoding the big-endian binary64 word. Only canonical positive quiet NaN word 7ff8000000000000 is permitted as literal. Operand decimal overflow/underflow may become signed infinity/zero. Conversion bits are recorded. No JSON numeric operands, whitespace, arithmetic expressions or arbitrary NaN payloads.
- views 1–60 unique named observations; fixture, stage, metric and target old/candidate/soft. At least one hard view. Metric count additionally specifies a declared probe (non-overlapping report-byte occurrences). Available metrics: state, status, output_hex, size, valid_utf8, lf_count, nul_count, counts/count, parts, pair_count, records, result_bits, quotients, exact_remainders, reconstruction_errors, rounded_count, half_ties, bound_ok, bound_violation_count, reasons, error_count, zero_count, infinite_count, nan_count, pair_evidence, diagnostic, unsafe_hex.
- Finite dividend A and finite nonzero divisor B after binary64 conversion: derive mathematical exact quotient N with floor (modulo), truncation toward zero (fmod), or nearest integer ties-to-even (remainder), and exact R = A - N B as a reduced rational. These are **reference integer/rational values, not an extracted quotient from C/libm or float //**. quotients are decimal strings, exact_remainder and reconstruction_error are [numerator, denominator] decimal-string pairs. The mathematical values use the represented operands, not the original unrounded decimal strings. Exact zero has rational [0,1] while binary64 sign is preserved separately. For special nonfinite or error paths mathematical quotient/remainder/delta/tie/bound are null.
- Reconstruction error is represented rounded result minus exact rational remainder (equivalently N B + result - A for the chosen exact N), independent of further rounded-arithmetic reconstruction operations. rounded_count counts nonzero exact errors. half_tie tests whether the exact quotient is halfway between integers, irrespective of selected mode. Mathematical floor remainder can be rounded onto the divisor under %, resulting in strict magnitude bound violation; this is **a native behavior observation, not a model mismatch**. fmod and modulo report abs(rounded R) < abs(B), remainder reports 2*abs(rounded R) <= abs(B), computed exactly on represented values.
- For exact-zero output, modulo follows divisor sign, fmod/remainder dividend sign. Special-case behavior is version/platform specific: modulo rejects zero divisor before NaN; math functions propagate supplied canonical NaN before rejecting zero divisor/infinite dividend. Modulo with infinity dividend and otherwise nonzero non-NaN divisor generates negative quiet NaN on tested runtime; math functions raise ValueError. Finite x with infinite y returns x for fmod/remainder; modulo selects x for same sign, y for opposite nonzero sign, and divisor-signed zero for x=0. Result NaN word and exception class/message checked by probes and per-case actual native calls.
- Every evaluated pair executes the actual selected CPython operation and compares exact result word or exception class/message with model. Unsupported runtime or mismatch HOLD. Invalid reference stage holds; invalid candidate can be repaired only through valid declared alternatives; no invalid selected stage. Successful identical policies cached within a fixture trace only. Empty batch invokes nothing.
- Optimization: fewer candidate-changed sites, then fewer total view changes from candidate, then lexicographic choice vector. Hard target observations must equal declared reference. Full first successful depth required before proof. Cap 1–10000 candidate vectors (default 10000); HOLD if exhausted before proof. JSON input/receipt caps 6 MB. Proof limited to declared observations and choices.

## Tests and official sources

```sh
python3 -B tests/oracle.py
python3 -B tests/matrix.py
python3 -B tests/release.py
sha256sum -c SHA256SUMS
```

Primary reference: [Python 3.12 math.fmod and remainder](https://docs.python.org/3.12/library/math.html), [Expressions / binary arithmetic](https://docs.python.org/3.12/reference/expressions.html#binary-arithmetic-operations), [CPython v3.12.16 floatobject.c](https://github.com/python/cpython/blob/v3.12.16/Objects/floatobject.c), [mathmodule.c](https://github.com/python/cpython/blob/v3.12.16/Modules/mathmodule.c). The built-ins already perform individual remainder computations. This workbench adds exact represented-operand quotient/reconstruction evidence, special case and sign preservation, and bounded multi-policy migration.

Production models quotient using Fraction floor/trunc/round and output conversion. Independent oracle decodes decimal via Decimal/Fraction, reconstructs binary64 word with integer ties-to-even rounding, selects quotients with signed integer divmod of cross-multiplied numerators/denominators, and verifies rational reconstruction. Tests then compare actual native result bits/exception. Synthetic test coverage and exact measured counts are in VALIDATION.md and verification JSON. No claim for other Python/platform/libm versions, integer arithmetic, arbitrary real-number representations, or safety-critical numerical assertions. MIT, reused MIT Receipt scaffold contributor notices retained.
