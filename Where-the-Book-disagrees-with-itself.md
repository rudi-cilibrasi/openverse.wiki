# Where the Book of Verse disagrees with itself

openverse's rule is to follow the Book of Verse. This page lists the places found so far where the pinned Book (revision `beaa719b`) does not give one answer: its prose against its own tests, its tests against each other, or its tests split by virtual machine. Each entry says what openverse does today.

*Last updated 2026-11-13, against openverse main with PR #624. Line numbers are in the Book's repository, `docs/` for prose and `Tests/` for tests.*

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
- **openverse today (PR #617):** accepts it, as the test does (before #617 it refused every `<override>` with no value). Such a re-declaration drops the inherited default, so the class must then be given the field (`Attributes/override.versetest:37–47`), which the prose does not mention.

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

### `spawn` in a `<decides>` function

- **Blueprint VM** (`Tests/SoftwareTransactionalMemory.versetest:503–508`, `bp_vm_only`): "STM doesn't support spawn, don't allow in decides"; `DoSpawn()<transacts><decides>:void = spawn{ DoSomething() }` is refused (3512).
- **VerseVM** (`Tests/LiveVariables.versetest:450–460`, `verse_vm_only`): a `spawn` inside an `if` whose condition then fails is expected to succeed, and the spawned task never runs.
- **openverse today:** follows the VerseVM tests and the untagged ones (the `FORT-1088027`/`FORT-1126351` assertions spawn inside failure contexts): accepted; a failing context undoes the task's start.

## Documented as a limitation or a known bug

### 9. A tuple parameter whose elements are all named

- **Prose** (ch. 6, "Tuple as Arguments", `06_functions.md:423`): a group with only named, defaulted parameters must still be passed as `()`; "This is a known limitation in the current implementation."
- **Tests:** `NestedNamedTupleParameters.versetest:157` and `:166` record the same behaviour as bugs, JIRA SOL-6937 and SOL-6939.
- **openverse today:** named parameters inside a tuple parameter are not implemented (refused with a message), so the question of whether to reproduce the limitation has not yet been met. A design is in `docs/research/tuple-parameters.md`.

## More, from the audit of openverse's readings

These ten were found when every documented reading of openverse was checked against the Book (`docs/research/readings-audit.md` in the repository, PR #603, which has the full audit). The quotations are the audit's.

### Comparison chains with `<>`

- **Prose** (ch. 1, `01_expressions.md:890-891`): "comparison operators return their left operand when the comparison succeeds, and comparison chains have special syntax that checks all adjacent pairs"; `:905-907`: "Verse does **not** evaluate the comparison chain `A <= B <= C` as `(A <= B) <= C`. Instead, it is special syntax that checks both `A <= B` **and** `B <= C`". The precedence table (`04_operators.md:50`) says the relational operators are right-associative, and `:40` that operators of one precedence "evaluate left to right".
- **Tests:** `Operators/Associativity.versetest:6-9`: "Test that `<>` is left associative", `assert{not 1 <> 2 <> 1}`, which a chain (`1 <> 2` and `2 <> 1`) fails. For `<`, `<=`, `>` and `>=` (`:11-33`) the tests and the chain agree.
- **openverse today:** a chain for every comparison, so `Associativity.versetest:9` differs. A reading that satisfies both: chains for `<`, `<=`, `>`, `>=` ("range checking", `01_expressions.md:868-869`), `<>` and `=` left-associative.

### `ToString` of a float

- **Prose** (ch. 2, `02_primitives.md:853-858`): `Score := 98.5` … `# Both produce: "Age: 25, Score: 98.5"`.
- **API and tests:** the API's `ToString(Val:float)`: "Fixed point with exactly six digits after the decimal point, always"; `Intrinsics/FloatToString.versetest:18`: `"1.000000"`, `:22`: `"1234567890123456.000000"`.
- **openverse today:** the shortest round-trip decimal (`98.5`), the prose's. The change is designed above (C runtime and Core).

### `?` on other values

- **Prose** (ch. 8, `08_failure.md:57`): "The query operator `?` turns any value into a failable expression. When applied to `false`, it always fails. When applied to any other value, it succeeds with that value." Against ch. 4 (`04_operators.md:384`, "checks if a `logic` value is `true`") and the API (`?` of `?t` and of `logic` only).
- **Tests:** `Option.versetest:113` ("unboxing non-options is an error"), `Array.versetest:112`, `Map.versetest:344` refuse `?` of an int, an array and a map (3509).
- **openverse today:** `logic` and `?t` only, as the tests.

### `X = Y`'s value

- **Prose:** ch. 4 (`04_operators.md:58`): "`A = B` tests equality and returns a logic value"; ch. 1 (`01_expressions.md:890`) and ch. 8 (`08_failure.md:251-252`): the left operand.
- **Tests:** `Operators/CompareTypeChecking.versetest:8` (`return(a = b)` in a function of `int`), `CompareMap.versetest:19` ("success returns LHS").
- **openverse today:** the left operand.

### The extent of a `<#>` comment

- **Prose** (`00_overview.md:433`): "Indented comments begin with a `<#>` on its own line; everything indented by four spaces on subsequent lines becomes part of the comment".
- **Tests:** comments indented 3 spaces (`InterfaceWithFields.versetest:5`), 2 and 4 (`SoftwareTransactionalMemory.versetest:2`), `<#>` after code (`Roundtrip/Comments.versetest:309-334`).
- **openverse today:** the tests' (every deeper line, any amount; after code too).

### `Sleep(0.0)`

- **Prose:** `14_concurrency.md:1210`: "`Sleep(0.0)      # One frame, the smallest possible delay`"; `:1227-1228`: "Unlike `Sleep(0.0)` which yields control and may resume in the same tick if no other work is pending"; the API (line 3939): "0.0 resumes on the next update and, crucially, does yield".
- **Tested example** (`14_concurrency.md:385-406`, a `<!--versetest-->` block): in a `race`, an arm `Sleep(0.0); 2` "Completes at once, and wins", and a later arm never begins.
- **openverse today:** always yields to the next tick (#156), so the example's race differs. Designed above.

### How many awaiters one `Signal` wakes

- **Prose** (ch. 14): `14_concurrency.md:1451-1452`: "Each signal delivers one value to each awaiting task"; `:1486-1488`: "If multiple tasks await the same event, each `Signal()` wakes exactly one awaiter—signals and awaits pair up one-to-one."
- **API** (line 4346): waiting tasks are "resumed first, in the order they suspended".
- **openverse today:** every waiter is woken (the first reading).

### `Signal` in a failure context

- **API** (agent_group, line 1070): "subscribable_event_intrnl.Signal has the no_rollback effect, which a `<transacts>` function cannot call"; line 1067: event delivery "is not un-run if the surrounding transaction later rolls back".
- **Tests:** `Event.versetest` 83 and 117 call `Signal` inside `<decides>` functions and expect success.
- **openverse today:** allowed and rolled back by default, as the tests; `--signal-no-rollback` gives the API's.

### `break` in a `for` body

- **Prose** (`07_control.md:764`): "The `break` statement cannot exit `for` loops early."
- **Tests:** `Bugs/SOL-4199-BreakFromIf.versetest:38-48`: "`break` in a `for` body is allowed and breaks the surrounding `loop`", which leaves the `for` too.
- **openverse today:** refuses a `break` in a `for` body ("break is only allowed inside loop (not for)").

### `set X op= e`

- **Prose** (`01_expressions.md:753`): `set Total += 1  # Equivalent to: set Total = Total + 1`, which, taken literally for a right side with an effect, reads `Total` first.
- **Tests:** `ArrayAppend.versetest` 140 and 183 run `e` first and see what it wrote; `:12` (`verse_vm_only`) and its native twin `:23-27` ("TODO (SOL-9022): This doesn't produce the same result as the non-native array. Either it should or we should runtime error") show VerseVM writing through a reference taken before `e`.
- **openverse now:** the tests' (`e`, then the old value read); `:12` still differs.

### Access on an override

- **Prose** (ch. 12, lines 384–386): overriding members "can maintain or narrow that access"; lines 398–399 show an override commented "# Now internal to this module".
- **Tests:** `Attributes/AccessLevelInheritance.versetest` 229–244 refuse narrowing, error 3650 ("Can't narrow scope"); `:524` refuses restating the same level; `:159–179` keep the inherited access.
- **openverse today (PR #604):** follows the tests. An override writes no access specifier and has the access of what it overrides.

### `<private>` on a struct's field

- **Prose** (ch. 12, line 14): `<private>` is "Local to class/struct".
- **Tests and other prose:** `Versions/v1/v1-PublicStructFields.versetest:5` refuses it, error 3594; ch. 9 (line 29) says "All struct fields are public".
- **openverse today (PR #604):** follows the tests. Only `<public>` may be written on a struct's field.

### The result type of `=`

- **Prose** (ch. 11, `11_types.md:944`): "The signatures require that both operands be subtypes of comparable and the return type is the least upper bound of their types."
- **Tests:** `Tests/Comparable.versetest` 3–5 and 7–8 accept `Equal(X:t, Y:comparable where t:subtype(comparable))<decides>:t = X = Y`, which needs the result to be the left operand at its own type.
- **openverse today (PR #605):** follows the tests. See also "`X = Y`'s value" above.

### `break` inside an expression

- **Prose** (ch. 7, `07_control.md:529–530`): "The `break` statement must appear in a code block, not as part of a complex expression."
- **Tests:** `Tests/SemicolonsVsCommas.versetest:97`: `assert{loop{1, @ignore_unreachable break}}` puts a `break` inside a tuple and expects it to run.
- **openverse today (PR #606):** a `,` in a block makes a tuple, as the tests have it; this case needs attributes to be parsed first.

### `at`

- **Test comment** (`Tests/SemicolonsVsCommas.versetest:52`): "The 'at' reserved word seems to be meant to be a counter-part to 'of', but the parser doesn't accept this." The `at` assertions under it are commented out.
- **Tests:** `Tests/Operators/At.versetest` 6–8: `R := SomeFuncThatTakesInt at {42}`, asserted valid.
- **openverse today (PR #607):** `F at X` is `F[X]`, as `F of X` is `F(X)`; `of` and `at` are reserved.

### Casting through a type value

- **Prose** (ch. 11, `11_types.md:1636–1641`): `castable_subtype` "is required when you want to use types as first-class values … and then use those type values to perform casts".
- **Tests:** `Tests/Cast.versetest` 90–100 cast through `t := if (true?) then class2 else classB`, "# t has the type subtype(base)", where `base` is not castable, and expect `t[X]` to work.
- **openverse today (PR #607):** follows the tests; `T[X]` works through any `subtype(c)` value.

### `@experimental`

- **Prose** (ch. 12, `12_access.md:671–672`): "Experimental features can only be used when the `AllowExperimental` package flag is enabled", which reads as an error.
- **Tests:** `Tests/Attributes/experimental.versetest:5` expects code 2304, in the compiler's warning range.
- **openverse today (PR #607):** has no packages and reads the flag as set; `@experimental` is metadata.

### Negative zero

- **Prose** (ch. 11, `11_types.md:691–694`): "When any expression evaluates to Zero, the sign is discarded".
- **API reference:** `prefix'-'`: "negating zero genuinely produces -0.0"; `ToString` of a float prints such a value as `-0.000000`.
- **openverse today:** follows ch. 11; it has no negative zero.

### What `Err` takes

- **Prose** (ch. 8, `08_failure.md:824`): "The `Err()` function explicitly triggers a runtime error with an optional message".
- **API reference:** `Err<public><native>(Message:string)<computes><predicts>:false`, a required message.
- **Tests:** write both `Err()` (133 times) and `Err("…")`.
- **openverse:** `Err` takes nothing, or one string.

### `concrete_subtype` of a type that is not a class

- **Prose** (ch. 11, `11_types.md:1409–1413`): "Unlike `concrete_subtype` and `castable_subtype`, which are specialized for classes and interfaces, `subtype(T)` works with **any type**".
- **Tests:** `Tests/MetatypeConcreteSubtype.versetest` 25–28: "# comparable can be concrete … `ConcType:concrete_subtype(comparable)`"; and `:14`, `ConcType:concrete_subtype(any)`.
- **openverse today (PR #612):** follows the tests.

### A type parameter passed on as a type argument

- **Tests, split by VM:** `Tests/TypeParam.versetest` 41–46, `bp_vm_only`, expects a link error for `Bar(t:type):void = {}; Foo(:t where t:type):void = Bar(t)`; lines 47–52, `verse_vm_only`, assert the same program valid.
- **openverse today (PR #612):** refuses it, as the Blueprint VM's test has it.

### The key of a module-scoped `weak_map`

- **Prose** (ch. 18, `18_evolution.md:251`): "keyed by a session or a player … the compiler asks for a \"`session` or `player` key type\"".
- **Tests:** `Tests/weak_map.versetest` 6, 624, 639, 667–669, and ch. 3 (`03_containers.md:1180`): any class carrying `<module_scoped_var_weak_map_key>`.
- **openverse today (PR #614):** follows the tests.

### Module-scoped weak maps in the Book's own examples

- **Prose:** `16_modules.md:620–632` and `09_structs_enums.md:95–107` show `var … weak_map(session/player, …)` at module scope, with `session := class<unique>{}` and `player := class<concrete><unique>{}` in their hidden preludes: key classes without the specifier.
- **Tests:** `Tests/weak_map.versetest:26` refuses such a key at module scope (3502).
- **openverse today (PR #614):** follows the test: refused at module scope, accepted as a local.

### Must a module-scoped weak map's value be persistable?

- **Prose** (ch. 3, `03_containers.md:1202`): "The value type must be persistable".
- **API reference** (`session`): "Unlike `player` it is not `<persistent>`, so values stored against it need not be persistable".
- **Tests:** only a `<persistent>` key is tested (`weak_map.versetest:20`).
- **openverse today (PR #614):** follows the API reference: required only for a `<persistent>` key.

### A loop inside a `<decides>` function

- **Prose:** ch. 8, `08_failure.md:122`: "Functions marked with `<decides>` create a failure context for their entire body".
- **Tests:** `Tests/Bugs/SOL-4199-BreakFromIf.versetest:79`: "`decides` is not allowed in `loop`."
- **openverse today (PR #615):** follows the tests: a loop's body is no failure context.

### Maps as map keys

- **Prose:** ch. 3, `03_containers.md:1025`: "Maps can be used as keys of other maps if all values and keys from it are comparable."
- **Tests:** the same chapter, line 760: "Arrays and maps are both comparable … yet neither may serve as a map key"; `Tests/Map.versetest:223–224` refuse it.
- **openverse today (PR #615):** follows the tests: no array or map in a map's key (a `string` may be one).

### `var` in a `for` clause

- **Prose:** ch. 7, `07_control.md:842–843`: "Cannot define mutable variables: Using `var` to declare variables in the for clause is not allowed".
- **Tests:** `Tests/FlowControl/for.versetest:236` asserts `for(X:=1 .. 2, var Temp:rational = 10/X)` valid.
- **openverse today (PR #615):** follows the tests: accepted.

### The default effects of a function

- **Prose:** ch. 13, `13_effects.md:302`: "The `<transacts>` is the default for functions."
- **Tests:** `Tests/Effects.versetest:490` refuses `F():void={}; G()<transacts>:void=F()` with 3512, so an unannotated function has more than `<transacts>` (`no_rollback`).
- **openverse today (PR #615):** follows the prose; four cases stay accepted that the tests refuse.

### `(super:)` on another method

- **Prose:** ch. 10, `10_classes_interfaces.md:379`: "it invokes the superclass's implementation of a method on the object you are already in".
- **Tests:** `Tests/Super.versetest:192`, "super on another method", refused with 3612.
- **openverse today (PR #615):** accepts it (27 of openverse's tests use it); the owner's to decide.

### `spawn` "anywhere"

- **Prose:** ch. 14, `14_concurrency.md:737`: "spawn works in immediate functions, class constructors, module initialization—anywhere you can write code".
- **Tests:** `Tests/Effects.versetest:558` and `:573` refuse it in a `<computes>` function.
- **openverse today (PR #615):** accepts it; the owner's to decide.

### A loop holding only `break`

- **Prose:** ch. 7, `07_control.md:532`: "A loop must contain at least one non-break statement".
- **Tests:** `Tests/Break.versetest:4`: `assert_valid { f():void={ loop {break } } }`.
- **openverse today (PR #615):** follows the tests: accepted.

### The second argument of `GetCastableFinalSuperClassFromType`

- **API reference** (`CastableFinalSuperClass`): `GetCastableFinalSuperClassFromType<epic_internal><native>(base_type:type, sub_type:subtype(base_type))<reads><decides>:castable_subtype(base_type)`.
- **Tests:** `Tests/GetCastableFinalSuperClass.versetest:109` (`not GetCastableFinalSuperClassFromType[a_class, base_type]`), 303–304 (`[base_type, int]`, `[base_type, any]`), 330–331: types that are not subtypes of the first argument compile, and the call fails at run time.
- **openverse today (PR #617):** follows the tests: the second argument may be any type.

### Method overrides at signatures that need a conversion

- **Prose** (ch. 10, `10_classes_interfaces.md:3174–3175`): "fields can only be overridden with subtypes, and method signatures must match exactly."
- **Tests:** `Tests/CoercedOverrides.versetest:86–113` override `Method(X:int, Y:int)<decides>` with `Method(X:[]int)<decides>`, then with `Method(X:any):int`; `Bugs/FORT-642876-CollidingCoercedOverrideNames.versetest` likewise.
- **openverse today:** refuses them (13 cases; needs an adapter per override).

### An untyped empty array

- **Prose or first test:** ch. 3, `03_containers.md:273`: "Without a type annotation, the compiler cannot determine what type of array you want, so you must either provide the type explicitly or include at least one element that establishes the type."
- **Tests:** ch. 1, `01_expressions.md:1274` has `Empty := array{}` as a tested example, and `Tests/Array.versetest:90` asserts `A1:=array{}; A2:=A1+array{1}; A2=array{1}`.
- **openverse today (PR #618):** follows the tests: an untyped `array{}` or `map{}` has the type of the empty value and joins with what it meets.

### The parameters of a localized message

- **Prose or first test:** ch. 12, `12_access.md:917–920`: "Three parameter types are supported: `string`, `int`, `float`".
- **Tests:** `Tests/LocalizationJoin.versetest:17`: `MakeDebugString<localizes>(Name:string, Message:message) : message`.
- **openverse today (PR #618):** follows the tests: a `message` parameter is accepted.

### A `var` field of a parametric class

- **Prose** (ch. 6, `06_functions.md:1495`): "`c(t:type) := class{var X:t}  # Mutable field makes c invariant in t`".
- **Tests:** `Tests/ParametricTypes.versetest:163`: "# TODO: classes containing pointer members aren't allowed."
- **openverse today (PR #619):** follows ch. 6: the class is allowed and is invariant in `t` (the test is a comment, not a case).

### Awaiting a cancelled task

- **Prose** (ch. 14, `14_concurrency.md:927–929`): "it propagates cancellation: if the awaited task was canceled, `Await()` passes that cancellation on to the caller".
- **API reference** (`task.Await`): "a cancelled task never resumes its awaiters, so the call does not fail, does not error, and simply stays suspended for ever"; (`task.Cancel`): "If this task has a caller or calls to Await(), they will not be notified (or canceled) and will appear to take forever."
- **Tests:** decide neither (`Tests/SpawnAndTask.versetest:342–355`). `Cancel` is labelled an unreleased feature in ch. 14 (`:873–876`).
- **openverse today (PR #624):** follows the API reference: the awaiters stay suspended. Before, it cancelled them, as the prose has it.

### A function without `<decides>` where a `<decides>` function type is expected

- **Prose** (ch. 13, `13_effects.md:571`, the table at `:711`; ch. 6, `06_functions.md:833–835`): "Functions without `<decides>` are subtypes of functions with `<decides>`".
- **Tests:** `Tests/FunctionTypes.versetest:186–191`: "# Test that there's no subtyping relationship between functions with different async/failing effects", then a semantic error (3509) on `f24(f19)`.
- **openverse today:** follows the prose and accepts it. The one test cannot tell which effect it is refused for (`f19` is unannotated, which other tests make `no_rollback`).

## Looked like disagreements, but are not

- **Comments inside strings.** A test file is named `Versions/v2/v2-CommentsAreIncludedInStringContents.versetest`, but its assertion, like `Literals/String.versetest:234` and the prose (ch. 1, `01_*.md:250`: "The compiler removes comments from strings"), says comments are removed. openverse removes them (PR #595).
- **The left operand of `or` must be able to fail** (`Operators/LogicalOr.versetest:143`, error 3513), while the Book's own tests write `(set Map[I] = I) or Err()` (`RollbackTortureTest.versetest:18`). In Verse a `set` of a map element is a failable expression, so the two agree. openverse's `set M[k] = v` never fails, which is why the rule could not be adopted there as it stands; that is a difference in openverse, not in the Book.
- **`true` as a type name.** The prose (ch. 2) says "the types `void`, `true` and `tuple()` all describe" the empty value, and `Bugs/FORT-582630-BranchResult.versetest:6` refuses `Result:true = branch: …`. The Book is consistent: a `branch:` does not give that value. openverse has no `true` type yet because its `branch:` gives `void`, so adding the name alone would accept the program the test refuses.

### A type parameter named only by a function type's parameter (not a disagreement)

`Tests/ParametricFunctions.versetest:348` refuses `F(G(:t):void where t:type):void = {}` (3503), while `Tests/Bugs/FORT-592189-MaybeCoerceToTypeCrash.versetest:44` accepts `MakeClosure<public>(Callback: tuple(payload, context)->void, Context: context where payload: type, context: type):(payload->void)`. One rule covers both: a type parameter must occur where values go in, in a parameter's type, or in the result inside a function type's parameter. `MakeClosure` names `payload` in its result's function-type parameter, so it is valid; the first function names `t` only inside a parameter's function type, where values come out. The Blueprint-VM twin of the second (`:4`) fails with a different error (IR 3502), not this rule. openverse follows the rule (PR #621).
