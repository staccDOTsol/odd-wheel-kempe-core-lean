> Support independent formalization work (one-time or monthly): https://github.com/sponsors/staccDOTsol

# odd-wheel-kempe-core-lean

Standalone, zero-import Lean `v4.37.1` formalization of odd wheel structural invariants, odd-cycle matching bounds, Kempe equivalence on proper 3-edge-colorings of `W_3 = K_4`, and matching-incidence conservation under Kempe switches from:

- Ayana Kuroki and Hidefumi Ohsugi, *"Kempe Equivalence on Odd Wheels and Unbounded Generator Degrees for Toric Ideals of Matching Polytopes"*, `arXiv:2612.45005v1` (December 28, 2026).

Author: Jarett Dunn (`@staccoverflow`). License: MIT.

## Scope

This file formalizes the core odd-wheel invariants, matching bounds, and `W_3 = K_4` Kempe-equivalence / toric-conservation theorems with zero external dependencies (`0` imports, `0` `set_option`, zero Mathlib, zero `Std`, zero `sorry`, zero `native_decide`):

- Odd wheel `W_{2m+1}` invariants: even order (`wheelV_even`), exact handshaking lemma (`wheel_handshaking`), maximum degree `2m + 1` (`wheel_max_deg`), matching bounds (`wheel_matching_size_le`, `odd_rim_matching_size_le`, `spoke_color_max_size`).
- `W_3 = K_4` Kempe equivalence: `kempeSwap_preserves_isPerm3` and zero-axiom `k4_all_3colorings_kempe_equiv_in_2` (every pair of proper 3-edge-colorings is connected in at most 2 Kempe switches).
- Matching-incidence conservation: zero-axiom `k4_matching_switch_conserves_degrees` and `kempe_preserves_total_mult`.

It does not formalize the general Theorem 1.1 for arbitrary odd wheels `W_{2m+1}` with arbitrary edge multiplicities and palette size `k >= 1`.

## Theorems and Axioms

Verified with `lean -DautoImplicit=false OddWheelKempeCore.lean` on Lean `v4.37.1` (`0` errors, `0` warnings).

| Theorem (`OddWheelKempeCore.*`) | Axioms |
| --- | --- |
| `k4_all_3colorings_kempe_equiv_in_2` | none (`0` axioms) |
| `k4_matching_switch_conserves_degrees` | none (`0` axioms) |
| `wheelV_even` | `[propext, Classical.choice, Quot.sound]` |
| `wheel_handshaking` | `[propext, Classical.choice, Quot.sound]` |
| `wheel_max_deg` | `[propext, Classical.choice, Quot.sound]` |
| `wheel_matching_size_le` | `[propext, Classical.choice, Quot.sound]` |
| `odd_rim_matching_size_le` | `[propext, Classical.choice, Quot.sound]` |
| `spoke_color_max_size` | `[propext, Classical.choice, Quot.sound]` |
| `kempeSwap_preserves_isPerm3` | `[propext, Classical.choice, Quot.sound]` |
| `kempe_preserves_total_mult` | `[propext, Classical.choice, Quot.sound]` |

## Reproduce

```sh
elan run leanprover/lean4:v4.37.1 lean -DautoImplicit=false OddWheelKempeCore.lean
sha256sum -c SHA256SUMS.txt
```
