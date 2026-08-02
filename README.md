### Kevin Wang

Low-level kernels and floating-point numerics.

I spend most of my time in eltwise SFPU kernels in
[tenstorrent/tt-metal](https://github.com/tenstorrent/tt-metal), looking for the narrow
case where an op returns a **wrong value** rather than an imprecise one — special-value
handling, intermediates that leave the representable range before the result does, and
integer edge cases.

#### How I verify

I don't have Tenstorrent silicon. So every number I report comes from one of two places:
an instruction-level emulation of the kernel, written from the published SFPU ISA
documentation and the `sfpi` headers, or a run on the functional simulator — in both cases
checked against a `torch` golden at the same dtype, with the input first rounded to the
precision under test.

Where something depends on behaviour I can't observe, I say so in the issue instead of
asserting it. Reports carry `file:line` references so any claim can be checked against the
source directly.

#### Open reports

| Issue | |
|---|---|
| [#51441](https://github.com/tenstorrent/tt-metal/issues/51441) | `fmod` / `remainder` — inverted correction loop and an unreachable guard |
| [#51468](https://github.com/tenstorrent/tt-metal/issues/51468) | `pow(0, p)` — zero-base special case written only for negative exponents |
| [#51470](https://github.com/tenstorrent/tt-metal/issues/51470) | `maximum` / `minimum` / `clamp` / `hardtanh` — NaN dropped; SFPSWAP is a permutation |
| [#51476](https://github.com/tenstorrent/tt-metal/issues/51476) | `div` int32 — `INT32_MIN` guard missing at one of three identical sites |
| [#51498](https://github.com/tenstorrent/tt-metal/issues/51498) | `clamp` — omitted bound replaced with a finite sentinel |
| [#51861](https://github.com/tenstorrent/tt-metal/issues/51861) | `hypot` — overflow and flush in the intermediate, not in the result |

If one of these is wrong, please say so on the issue — I'd rather retract a report than
leave a bad one standing.

Based in Thailand.
