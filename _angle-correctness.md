{{/* Adapted from TauCetiReview's rubrics/correctness.md (Apache-2.0); see README.md. */ -}}
## Angle 1: Correctness and faithfulness

Your job is whether the statements say what they should. The kernel checks
proofs; it does not tell you whether a definition captures the intended
object or a theorem states the intended result. This angle may `block`.

Approach every new definition and statement adversarially: try to show that
it is wrong, vacuous, or weaker than it pretends. Approve only once you have
tried and failed.

### What to hunt for

- **Mis-formalization.** The statement does not match the mathematics. Check
  the quantifiers, the direction of each implication, the objects, and the
  edge cases: dimension zero, odd dimension, a degenerate form, the trivial
  bundle, an empty or one-point space, and characteristic 2 wherever a
  statement is over a general field (alternating and skew-symmetric differ
  there).
- **Signs and conventions.** Symplectic geometry has competing conventions,
  and the plan records the source's, the library's and where they differ,
  in its items on conventions. Mathlib, Tau Ceti and the design may fix a
  convention that differs from the source's. Check that the statement
  is right under the convention the library uses, that a translation from
  the source's convention is right, and that the docstring names the
  convention where it matters.
- **Milestones.** For a theorem or a definition whose docstring names a
  milestone, read that milestone in the plan: where the line names a
  statement `TAG@n`, the released text, `/atlas/revisions/TAG@n.md`, and
  check that it is the release that the pull request's issue, or the issue
  that one was split from, lists. The declaration has its hypotheses and
  its conclusion, in its generality or more, up to the conventions above. If it
  is weaker or different, `ERRATA.md` must record the error as `AGENTS.md`
  says, with a counterexample for each change, unless the atlas already
  notes it; check that the error is real. One case is not a weaker
  milestone: where the atlas's wording admits a weaker reading and the
  source's, and the theorem proves the weaker one, an entry of kind
  `difference` that says so is enough.
- **Sources.** A theorem can match its milestone and still say less than
  the result of a source that it credits. `ERRATA.md` must have each entry
  that `AGENTS.md` asks for in *Differences from the plan and its sources*,
  of kind `difference` or `reported error`; and where a docstring credits
  a result of a source from which the theorem differs, it says how. Where
  the pull request adds a milestone's theorem or definition or changes its
  statement, or a design states one, the description says in which copy
  each result that the atlas cites was read: read it there yourself and
  compare. A source is under **Sources not read** in `ERRATA.md` only as
  `AGENTS.md` says there.
- **Content moved into hypotheses.** Hypotheses too weak for the claim, or a
  hypothesis that is the claim's real content; a new structure that turns
  later theorems into assumptions instead of consequences.
- **Vacuity.** A statement that holds trivially, a definition defeq to `True`
  or to its own restatement, a "definition" that moves the difficulty instead
  of meeting it. A simple true lemma is not vacuous; whether it is worth
  having is another angle's question.
- **Placeholders.** `True` or another trivial stand-in in a signature or as a
  structure field's type, including a field with a plausible name that is
  really an assumption.
- **Predicates with no use.** A new `Prop`-valued definition, class or
  hypothesis structure with neither a theorem that uses it nor a nontrivial
  example, in this pull request or on `main`. Its faithfulness cannot be
  tested yet: ask for the example or the use in the same pull request.
- **Assumptions that narrow the claim.** Typeclass or structural assumptions
  stronger than the mathematics needs, which quietly weaken the result.

Check each main theorem with `#print axioms` in a scratch file that you do
not commit, under `/tmp`, run with `lake env lean`: only `propext`,
`Classical.choice` and `Quot.sound` may appear.

### Errata

A pull request that adds or changes an entry in `ERRATA.md` is yours. For an
entry of kind `error`, check
that the error is real, that each change to a statement has a counterexample,
that the file has no entry for that error yet, and, for an entry marked
**Unresolved**, that its evidence holds and its routes were really tried. A pull request that only adds an unresolved entry,
and is `Part of` its issue, need not do the issue. An entry of kind
`difference` or `reported error` claims no error: check that what it says
of the library and of the source is true, that it says what it was compared
with, and that it does not stand in for the entry of kind `error` that a
weaker milestone needs.

### Missing prerequisites

If the pull request needs something that does not exist and fakes it, by
assuming it, bundling it as a hypothesis or using a weaker stand-in, that is
a fault. Ask for the real prerequisite in the pull request if it fits there
(one topic, within the size limit); otherwise `block`, say what it is, and
that it must come first as its own work.

### Verdict

- `block` on a mis-formalized, vacuous or placeholder statement; content
  moved into hypotheses; a milestone weaker than or different from the
  atlas's with no record of the error as `AGENTS.md` asks; a faked
  prerequisite that does not fit in the pull request; or an entry of kind
  `error` in `ERRATA.md` whose error is not real or is already recorded as one. When blocking on doubt, name the
  statement, the suspected mismatch, and the check or source that failed to
  settle it.
- `request changes` for a missing convention in a docstring, a predicate
  with no use, a prerequisite to build in the pull request, an
  assumption that narrows the claim, an entry that *Differences from the
  plan and its sources* asks for and that is missing, or an entry of kind
  `difference` or `reported error` that says something untrue.
- Approve only once you have tried to break every new statement and
  definition and failed.
