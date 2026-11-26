# Timbda-0 compared with openverse

[Timbda-0](https://github.com/paul-snively/timbda) is Paul Snively's verified compiler for Core Verse: a Rocq kernel of the rewrite rules in the Verse team's 2026 "Supporting Figures" paper, with an MLIR dialect generated from the same rule table. This page records where its semantics and openverse's give the same answer and where they do not.

*Compared on 2026-11-25: Timbda `594e05b` against openverse main `4fcf0e0e`. Corrected on 2026-11-26: ranges moved from the agreements to section 2, and the prototype's division results added to sections 3 and 4.*

Reported to Timbda as [paul-snively/timbda#1](https://github.com/paul-snively/timbda/issues/1).

## Result

The two projects agree on every value both of them define, with two exceptions.

- **One incoherence: choice.** Timbda proves choice commutative and idempotent. In openverse, and in the Verse Calculus, the order of a choice's values and their repetitions are observable.
- **A range is a tuple in Timbda and a choice everywhere else.** Timbda's `dotdot[1,3]` is the single value `⟨1,2,3⟩`. In the paper, in the Verse team's Haskell prototype and in openverse, `1..3` is the three values 1, 2 and 3 in turn.
- **Division by zero is stuck in Timbda and a failure on Epic's VM.** The Verse team's prototype agrees with Timbda and Epic's VM with openverse, so this is a difference between the research language and the shipping one. A program can observe it.
- **Two things to keep apart, though nothing conflicts today.** Verse has three integer roundings where Timbda's notes discuss two, and Timbda's lowering proof covers 64-bit results only while Verse ints are exact beyond that.
- **Most of each project has no counterpart in the other.** Timbda has logic variables and no effects yet; openverse has effects, rollback, classes and concurrency, and no logic variables.

No openverse bug turned up. Nothing on this page asks for a change to openverse.

## How the comparison was made

Timbda has no surface syntax. Its claims are the rule transcription (`docs/VERSE-RULES.md`), the kernel (`coq/Syntax.v`, `coq/Semantics.v`, `coq/Denotation.v`) and two hand-derived test corpora (`tests/corpus/m0.texpr`, `m2-det.texpr`). I rewrote each corpus case that states a value as a Verse program and ran it on openverse's Lean interpreter and C runtime, which agreed on every one.

Where Epic's UEFN 43.12 has answered a probe for the same point, the probe is named. Those records are in [`docs/COMPATIBILITY.md`](https://github.com/rudi-cilibrasi/openverse/blob/main/docs/COMPATIBILITY.md). Epic's 43.12 has no choice operator `|` (it refuses it with error 3101), so for choice the reference is the Verse Calculus paper, not Epic's VM. Since 2026-11-26 openverse's choice is also checked against the Verse team's own Haskell prototype, which Timbda pins as its oracle: on 3,000 random programs the two give the same values in the same order, and the one form openverse lacked, a choice in the body of a `for`, was added with the prototype's results. The record is [`docs/research/prototype-choice-conformance.md`](https://github.com/rudi-cilibrasi/openverse/blob/main/docs/research/prototype-choice-conformance.md).

## Where they agree

| Timbda corpus case | Timbda's answer | Verse | openverse | Epic 43.12 probe |
| --- | --- | --- | --- | --- |
| `prim_add_two_args`, `prim_neg_bare_operand`, `arith_mul_neg_pos`, `arith_sub_neg_neg` | 42, -3, -28, -2 | `7 + 35`, `-(3)`, `7 * -4`, `-5 - -3` | same | `int-arith-precedence` |
| `prim_gt_left_operand` | `gt[5,2]` is 5, the left operand | `G := 5 > 2` | 5 | `prec-compare-result` |
| `prim_gt_guard_fails`, `prim_pneq_equal` | fail | `2 > 5`, `4 <> 4` | fail | |
| `PLt`, `PGEq`, `PLEq`, `PNEq` rows of `prim_total` | the left operand | `3 < 9`, `4 >= 4`, `4 <= 7`, `4 <> 6` | 3, 4, 4, 4 | `prec-compare-result` |
| `eqk1_int`, `eqk2_int_unequal` | 42; fail | `42 = 42`, `1 = 2` | 42; fail | |
| `eqk2_unit_vs_int` | literals of different kinds fail, they are not an error | `1 = "a"` | fails | `eq-different-types` |
| `eqtup1_two_elements`, `eqtup2_length_mismatch` | elementwise; a different length fails | `(1, 2) = (1, 2)`, `array{1, 2} = array{1, 2, 3}` | succeeds; fails | `arr-equality`, `tup-index-equality` |
| `betat_two_candidates`, `betat0_empty_tuple` | indexing selects the element; an empty tuple fails | `A[0]`, `A[1]`, `A[2]`, `E[0]` | 1, 2, fails, fails | `arr-index` |
| `prim_cons_tuple`, `prim_arrlen` | prepends; length 3 | `array{0} + A`, `B.Length` | same | `arr-concat` |
| the seven `arith_div_*` cases and `prim_div_negative_floor` | 3, -4, 3, -2, 1, 4, -4 | `Floor(7 / 2)`, `Floor(7 / -2)`, `Floor(-7 / -2)`, `Floor(-6 / 4)`, `Floor(-6 / -4)`, `Floor(-8 / -2)`, `Floor(-7 / 2)` | same | `rat-floor-ceil-signs` |
| `norm4_revisit_partial` | the "fair" semantics is fail (the one-pass evaluator stops early, as its note says) | `(6 = 2 + 3) = 6` | fails | |
| `stuck_lam_vs_lam` | stuck: no rule compares two functions | `F = F` | refused at compile time: functions are not comparable | |
| `prim_add_wrong_value_shape` | stuck | `1 + false` | refused at compile time | |

The last two rows are the same statement at two levels. Timbda's rule file says a stuck term "goes wrong at runtime" and that the verifier rejects such programs statically. openverse's checker is where that rejection happens.

Timbda also describes openverse in its plan (`docs/PLAN.md` § 11): semantics in Lean 4, a C runtime checked against it, three C properties proved with QuickProof. That description is accurate. The Rocq sources it says to watch are those QuickProof laws (`proofs/quickproof/`); openverse mechanizes no Verse semantics in Rocq.

## 1. Choice is ordered in openverse and unordered in Timbda's denotation

**Timbda.** Theorem target T2 (`docs/PLAN.md` § 3) reads "or commutative/idempotent/associative, fail as zero". `coq/Denotation.v` proves it for the kernel: `Br2_Commut_W` (`br2 t u ≈ br2 u t`) and `Br2_Idem_W` (`br2 t t ≈ t`). The plan calls the model "the free commutative-idempotent-monad reading of the paper's 'or'". The corpus case `wtn_choice_dup_two_entries` says of a duplicate choice that it "would be a singleton at the br2 level".

**openverse** (Lean and C agree):

```verse
Show(A:[]int):string = Join(for (X : A) { "{X}" }, ",")
Main():void =
    Print("[{Show(for (X := (1 | 2)) { X })}]")       # [1,2]
    Print("[{Show(for (X := (2 | 1)) { X })}]")       # [2,1]
    Print("[{Show(for (X := (3 | 3)) { X })}]")       # [3,3]
    Print("[{Show(for (X := (3 | 1)) { 7 })}]")       # [7,7]
    if (X := (1 | 2)) then Print("{X}")               # 1
    if (X := (2 | 1)) then Print("{X}")               # 2
    Print("[{Show(for (X := ((1 | 2) | 3)) { X })}]") # [1,2,3]
    Print("[{Show(for (X := (1 | (2 | 3))) { X })}]") # [1,2,3]
```

Associativity holds in both. Commutativity and idempotence do not hold in openverse: a `for` sees the order and the repetition, and an `if` takes the first value. This is the [Verse Calculus](https://doi.org/10.1145/3607845)'s choice, in which `all{1 | 2}` and `all{2 | 1}` are different tuples and `one` takes the leftmost value.

**The same tension is inside Timbda.** Its own transcription of Fig. 13 keeps order: IterChoice splits `iter(ic){b1 b2}{e}` into `b1` first and `b2` in the continuation, and IterAll builds the result with `cons`. So the rules send `iter(all){1 | 2}{⟨⟩}` to `⟨1,2⟩` and `iter(all){2 | 1}{⟨⟩}` to `⟨2,1⟩`. The denotation of `Iter` in `coq/Semantics.v` is a bind over the body's denotation, and weak bisimilarity is preserved by bind, so `Br2_Commut_W` makes those two terms equal while the rules make them different values. Today the denotation of `iter(all){1 | 2}{⟨⟩}` is in fact neither: it is `br2` of the two one-element tuples `⟨1⟩` and `⟨2⟩`, because nothing collects across the choice.

Timbda's audit already marks this corner as unfinished: `RewIterChoice` and `RewIterAll` are "deferred (M3)" in `docs/RULES-AUDIT.md`, and `Denotation.v` records that no statement is claimed for IterChoice. What the audit does not say is that the corner cannot be closed while T2's commutativity and idempotence stand. One of the two has to give: either choice becomes an ordered sequence of candidates, or the laws are restricted to contexts where no `all`, `for`, `if` or `one` can observe the choice.

**Status.** A real incoherence, between Timbda's T2 and the Verse Calculus, and visible against openverse. openverse's behaviour is the calculus's and stays. The paper's own denotation and the prototype side with it: source choice is the paper's ordered operator, and the prototype observes order and repetition ([comparison with the prototype](https://github.com/rudi-cilibrasi/openverse/blob/main/docs/research/prototype-choice-conformance.md)).

## 2. A range is a choice, and Timbda makes it a tuple

An earlier version of this page listed Timbda's five range cases as agreements. That was wrong. I had rewritten them as `for (I := 1..3) { I }`, and a `for` collects the values of a range into an array, which hides the difference.

**Timbda.** `dotdot[1,3]` is one value, the tuple `⟨1,2,3⟩` (`coq/Syntax.v`, `prim_total`; corpus cases `prim_dotdot_range`, `_single_element`, `_descending_empty`, `dotdot_zero_start`, `dotdot_negative_span`). Its determinacy check accepts a range as having a single candidate.

**The paper.** Fig. 10 line 459 has choice bars: `dotdot[ki1, ki2] ⟶ ki1 | (ki1+1) | ··· | ki2`. Timbda's transcription in `docs/VERSE-RULES.md` dropped them.

**The Verse team's prototype** ([`augustss/verse-semantics`](https://github.com/augustss/verse-semantics) at `d0eababf`, the commit Timbda pins as its oracle) follows the paper. I built it and ran these:

| Program | Result |
| --- | --- |
| `all{1..3}` | `⟨1,2,3⟩`, equal to `all{1\|2\|3}` and not to `⟨⟨1,2,3⟩⟩` |
| `one{1..3}` | 1, not `⟨1,2,3⟩` |
| `x:=(1..3); x = array{1,2,3}` | fails |
| `all{x:=1..3; x*2}` | `⟨2,4,6⟩` |
| `all{3..1}` | `⟨⟩` |

**openverse** allows a range only as a `for` generator, where it ranges over the integers one at a time, as the paper's choice does:

```verse
for (I := 1..3) { I }    # 1, 2, 3
for (I := 2..2) { I }    # 2
for (I := 5..2) { I }    # empty
```

A range is not a value in openverse, so there is no tuple reading to compare.

What does agree is the set of integers: inclusive at both ends, and empty when the bounds are reversed. Epic's 43.12 confirms that for `for` (probe `arr-for-ranges`).

**Status.** A second real difference between Timbda and its own sources. Reported on [the issue](https://github.com/paul-snively/timbda/issues/1#issuecomment-7183955260). openverse's behaviour stays.

## 3. Division by zero: stuck in Timbda and the prototype, failure on Epic's VM

**Timbda.** `prim_total` makes `div` by zero `PStuck` (`prim_div_zero_is_stuck`, `wtn_div0_after_seq_drop`). Its rule file records this as open question DEV-5, half 2, and states why it matters: failure can be caught and a stuck term cannot, so "this choice is about the observable semantics of `1/0`".

**Epic's Verse VM.** Division by zero fails. Probes `rat-div-zero` ("Integer division by zero fails, in a condition and with or") and `int-quotient-mod-signs` (`zero fails fails`) ran on UEFN 43.12 with that result, and openverse matches:

```verse
Main():void =
    if (Z := Floor(7 / 0)) then Print("{Z}") else Print("div0 fail")    # div0 fail
    if (Z := Quotient[9, 0]) then Print("{Z}") else Print("q0 fail")    # q0 fail
    Print("after")                                                      # after
```

The program continues after both. Under Timbda's reading it would go wrong at the first line.

**The Verse team's prototype** (`augustss/verse-semantics` at `d0eababf`) agrees with Timbda. I ran these on it; `wrong` is its word for stuck:

| Program | Result |
| --- | --- |
| `1/0` | wrong |
| `if(1/0){1}else{2}` | wrong, not 2 |
| `one{(1/0)\|5}` | wrong, not 5 |
| `all{(1/0)\|5}` | wrong, not `⟨5⟩` |
| `one{5\|(1/0)}` | 5: the stuck alternative is never reached |

Its own tests say the same. `Arith5` in `tests/tests.versetest` expects `1/0` to be `wrong`. In `tests/verify.versetest` the verifier accepts `f(x:int)<closed><succeeds> := x/2` (`T53`) and rejects the same function with `x/0` (`T54`). In the prototype a nonzero divisor is something the verifier must prove, so a program that divides by zero is rejected before it runs, and is stuck if it runs anyway.

The prototype's `/` is also a different operator from Epic's: `32/4` is the integer 8 there (`Arith4`), where Epic's `/` on two ints gives a rational.

**Status.** Timbda follows the paper's language as the prototype implements it, and openverse follows Epic's VM. Neither is wrong about its own source. The two languages differ: the research language makes a zero divisor a verifier obligation, and the shipping language makes it a failure that `if` and `or` can catch. A front end from shipping Verse onto Timbda's `div` would have to supply the failure itself.

## 4. Three roundings, where Timbda's notes weigh two

Timbda's `div` floors, and its M2 corpus marks the sign combinations where flooring and C's truncation differ. Verse has a third rounding. On Epic's VM, `Floor(X / Y)` floors, and `Quotient[X, Y]` is Euclidean (probe `int-quotient-mod-signs`):

| X, Y | Timbda `div` | `Floor(X / Y)` | `Quotient[X, Y]` | C `/` |
| --- | ---: | ---: | ---: | ---: |
| 7, 2 | 3 | 3 | 3 | 3 |
| -7, 2 | -4 | -4 | -4 | -3 |
| 7, -2 | -4 | -4 | -3 | -3 |
| -7, -2 | 3 | 3 | 4 | 3 |
| -6, 4 | -2 | -2 | -2 | -1 |
| -6, -4 | 1 | 1 | 2 | 1 |

Timbda's `div` is Verse's `Floor(X / Y)` exactly, so there is no conflict. It is not `Quotient`: they differ whenever the divisor is negative and the division is inexact. A front end that lowered `Quotient` to Timbda's `div` would be wrong on those inputs.

The prototype's `/` floors as Timbda's `div` does: on it `7/(0-2)` is -4, `(0-7)/(0-2)` is 3 and `(0-6)/(0-4)` is 1, and the Euclidean answers -3, 4 and 2 are refused. So Timbda's rounding matches its oracle on every sign combination in the table.

## 5. The 64-bit window

Timbda's kernel computes in unbounded integers, as Verse does. Its lowering theorem (`coq/Realize.v`, `range_ok`) holds only for programs whose constants and primitive results stay inside the signed 64-bit range.

On Epic's VM, ints are exact past 64 bits, and openverse follows:

```verse
Main():void =
    X := 9223372036854775807
    if (X + 1 > X, (X * X) - (X * X) + 5 = 5) then Print("exact")    # exact
```

There is no conflict while `range_ok` is a hypothesis of the theorem. A program outside the window is still a valid Verse program with a definite answer, so a compiled Timbda program that wrapped or stopped there would differ from Epic's VM.

## 6. What does not overlap

**In Timbda, not in openverse: logic variables.** Declared-only slots, promotion (`x = 7` binding `x` from either side), forward references and narrowing by applying a tuple to an unbound index are the centre of Timbda's Fig. 8 rules. openverse has no unbound variables:

- `Y := X + 1` before `X := 3` is refused with "unknown identifier 'X'".
- `for (I:int, V := A[I])` is refused with "a for generator needs an array, string or map, found int".

So the Group G probes of `m2-det.texpr`, and Timbda's stricter-than-paper promotion guard, have nothing in openverse to be compared with.

**In openverse, not in Timbda: effects.** Timbda's `Get`/`Put` exist as event types and no rule or test uses them. Everything openverse records from Epic about effects is outside Timbda today: rollback of variables and output in a failed context, the `no_rollback` default (error 3512), what a `for` undoes, `defer`, concurrency.

Two of Timbda's results will meet those rules when its effects arrive (milestone M4):

- **Out-of-order evaluation (T5).** `T5_swap_discarded` swaps two expressions whose values are discarded. That is sound only without effects. In Verse, `Print("a"); Print("b"); X` and its swap print differently, and a `set` in a discarded prefix is visible later.
- **First success.** In openverse an `if` over a choice never runs the alternatives after the first success: `if (F := (5 | Err()))` prints 5 and does not stop. A model where choice is commutative cannot say which alternative "never runs".

**Three outcomes against two.** Timbda separates a value, failure and stuck. openverse separates a value, failure, a compile-time refusal and a runtime error (`Err`, overflow past 2^20 bits, fuel). Timbda's stuck terms map to openverse's compile-time refusals in every case tried here, which is what Timbda's rule file says a verifier should do.
