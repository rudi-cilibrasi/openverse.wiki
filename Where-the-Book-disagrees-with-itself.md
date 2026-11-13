# Where the Book of Verse disagrees with itself

openverse's rule is to follow the Book of Verse. This page lists the places found so far where the pinned Book (revision `beaa719b`) does not give one answer: its prose against its own tests, its tests against each other, or its tests split by virtual machine. Each entry says what openverse does today.

*Last updated 2026-11-13, against openverse main with PR #601. Line numbers are in the Book's repository, `docs/` for prose and `Tests/` for tests.*

## Prose against tests

### 1. Subclasses of a `<concrete>` class

- **Prose** (ch. 10, "Concrete", `10_*.md:2110`): "A concrete class C can be constructed with C{}. A concrete class may have subclasses that are not concrete."
- **Tests:** a subclass of a concrete class must still give every field a default, error 3519 ("needs an initializer because base is concrete"). Seven cases: `Bugs/SOL-3366-MakeClassesConcreteByDefault.versetest` 8, 15, 24; `Attributes/concrete.versetest` 38, 76; `Bugs/SOL-7781-…` 28, 54.
- **openverse today:** follows the plain reading of the prose (accepts the subclass).
- **Status:** open, waiting for the owner. Details and a recommendation are on [their own page](Concrete-classes-and-their-subclasses).

### 2. `false` where an empty map is expected

- **Prose** (ch. 2, `02_*.md:1276`): "The empty value also stands in for empty containers. `false` is accepted wherever an empty array or map is expected". The example that follows shows only an array.
- **Tests:** `Map.versetest:343` refuses it for a map, error 3509: `C := class { var IntMap:[string]int = false }`.
- **openverse today (PR #600):** follows the test. `false` converts to arrays and options, not to maps. An empty map still *equals* `false`, which both prose and tests agree on.

### 3. Re-declaring a field with `<override>` and no value, below a concrete class

- **Prose** (ch. 10, `10_*.md:2113`): for a `<concrete>` class, "Re-declaring the member with `<override>` does not satisfy the requirement — it still needs an initializer."
- **Tests:** `Attributes/concrete.versetest:110–114` accept a *subclass* of a concrete class that re-declares an inherited, defaulted field as `value1<override>:int` with no value. The test carries its authors' own comment: "is this actually valid?"
- **openverse today:** accepts it, as the test does.

### 4. `(local:)` for a local named like a member

- **Prose** (ch. 10, "Shadowing and Qualification"): there is no `(local:)` qualifier for a local that has a member's name.
- **Tests:** use exactly that, for example `Tests/Pointers.versetest:53`: `var (local:)result:int`.
- **openverse today (PR #601):** follows the tests; `(local:)X` may qualify a local, a `var`, a `for` variable or a parameter.

### 5. Functions of one name in different scopes

- **Prose** (ch. 10): a definition may not take the name of one in an enclosing scope, with nothing said about functions.
- **Tests:** `Tests/Overloading.versetest:41–43` allow a function to share a name with one in an enclosing scope when no call fits both.
- **openverse today (PR #601):** follows the tests, using the same distinctness test as for overloads in one scope.

### 6. The value of `X?` on a `logic`

- **Prose** (ch. 8, on the query operator): `?` on a value that is `true` "succeeds with that value", so `true?` is `true`.
- **Tests:** `Tests/Operators/BoolQuery.versetest` 3 and 4 (and `LogicalAnd.versetest:29`, `Precedence.versetest:121`) make the value of `true?` the empty value, the same value as `false` and `()`.
- **openverse today:** follows the prose; `true?` is `true`. Four test cases differ.

## Tests split by virtual machine

The Book's tests tag some cases `bp_vm_only` (the Blueprint VM) or `verse_vm_only` (VerseVM). Where the two expect different outcomes for the same program, there is no single Book answer.

### 7. Joining function values of different named-parameter types

- **Tests:** `DefaultNamed.versetest`, around lines 627–685 and 739–771. Joining two branches whose function types have different named parameters, at an expected type such as `type{_():int}`, is an error under `bp_vm_only` and valid under `verse_vm_only`.
- **openverse today:** accepts it, as the VerseVM tests do (PR #588).

### 8. Integer range

- **Tests:** 26 cases, all `verse_vm_only`, expect unbounded integers (`Operators/BinaryAddInt`, `BinarySubInt`, `BinaryMulInt`, `BinaryDivInt`, `Negate`, `Intrinsics/Abs`, `WhereConstrainedInts`). The Blueprint VM's integers are 64-bit, with a runtime error on overflow.
- **openverse today:** 64-bit with a runtime error on overflow, the Blueprint VM's behaviour. The same split decides most of the 62 VerseVM-only bitwise-function cases.

## Documented as a limitation or a known bug

### 9. A tuple parameter whose elements are all named

- **Prose** (ch. 6, "Tuple as Arguments", `06_functions.md:423`): a group with only named, defaulted parameters must still be passed as `()`; "This is a known limitation in the current implementation."
- **Tests:** `NestedNamedTupleParameters.versetest:157` and `:166` record the same behaviour as bugs, JIRA SOL-6937 and SOL-6939.
- **openverse today:** named parameters inside a tuple parameter are not implemented (refused with a message), so the question of whether to reproduce the limitation has not yet been met. A design is in `docs/research/tuple-parameters.md`.

## Looked like disagreements, but are not

- **Comments inside strings.** A test file is named `Versions/v2/v2-CommentsAreIncludedInStringContents.versetest`, but its assertion, like `Literals/String.versetest:234` and the prose (ch. 1, `01_*.md:250`: "The compiler removes comments from strings"), says comments are removed. openverse removes them (PR #595).
- **The left operand of `or` must be able to fail** (`Operators/LogicalOr.versetest:143`, error 3513), while the Book's own tests write `(set Map[I] = I) or Err()` (`RollbackTortureTest.versetest:18`). In Verse a `set` of a map element is a failable expression, so the two agree. openverse's `set M[k] = v` never fails, which is why the rule could not be adopted there as it stands; that is a difference in openverse, not in the Book.
- **`true` as a type name.** The prose (ch. 2) says "the types `void`, `true` and `tuple()` all describe" the empty value, and `Bugs/FORT-582630-BranchResult.versetest:6` refuses `Result:true = branch: …`. The Book is consistent: a `branch:` does not give that value. openverse has no `true` type yet because its `branch:` gives `void`, so adding the name alone would accept the program the test refuses.
