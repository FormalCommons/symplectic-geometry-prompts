{{/* The reviewer's four angles (review.md), in short, for authors to check before they push. */ -}}
- **Correct.** Each statement and definition says what it should: its
  quantifiers and edge cases (dimension zero, odd dimension, a degenerate
  form), the sign conventions of the plan; no hypothesis
  that is the claim's content, no placeholder, no new predicate without a
  theorem that uses it or an example. A milestone has the atlas's
  hypotheses and conclusion, under the library's conventions, or
  `ERRATA.md` records the error as `AGENTS.md` says. `ERRATA.md` also has
  each entry that `AGENTS.md` asks for in *Differences from the plan and
  its sources*, and a docstring that credits a result of a source says how
  the theorem differs from it. If you add a milestone's theorem or
  definition or change its statement, the description says in which copy
  you read each result that the atlas cites, or the source's key is under
  **Sources not read** in `ERRATA.md`. Main theorems use only the standard
  axioms.
- **Not a duplicate.** You searched Mathlib, Tau Ceti and this library for
  each new declaration and for the steps of each long proof, including the
  declarations that the plan's items name in their correspondence, and the
  open pull requests. No thin wrapper restates what exists. Search again
  on that diff, Tau Ceti as hard as Mathlib, since most duplicates that
  reviews find are steps proved inline: for each new lemma, `private` ones
  included, and each `have` that takes more than a few lines and would
  hold outside its proof, grep the three source trees for the identifiers
  of its statement. Grep is the main search: most of what reviews find is
  a known lemma, specialized or unfolded. Then state those you still doubt
  as `example`s closed by `exact?`, in one scratch file under `/tmp` that
  imports `Mathlib` and your file, and run it once
  (`lake env lean /tmp/….lean`). `exact?` sees only what the scratch file
  imports.
- **In scope.** It does what its issue asks and nothing unrelated, as one
  topic, as the design says, with the API its new definitions need. The
  description says what it does and why, names the sources it follows, and
  ends with its `Closes #…` line (`Part of #…` for a pull request that only
  adds an unresolved entry to `ERRATA.md`). The description claims only
  what the diff does: each declaration it names is there, and is used
  where it says. If the issue says how to tell that it is done, that test
  passes on the branch merged with the base branch.
- **The design matches.** The design is the plan, not a list of what the
  library has. A Lean file, an import or a lemma that you add beyond those
  the design names needs no entry in `DESIGN.md` or under `design/`, so add
  none, even where the issue, an earlier review or the design itself asks
  for that record: no row in a table of files, no line in a list of
  imports, no sentence under an issue or a file. A file of its own for a
  step of a planned file gets none either; only where the design names a
  declaration of that step, correct the file it gives for it, as below.
  The file's module docstring says what it is for. The other open pull
  requests of the part would write theirs at the same place, and a
  conflict there costs a fix and a second review. The design's lists of a
  part's files and of what it imports may fall behind, "used by" and
  "imports only" notes included: leave them. What the design does say
  stays true: where the pull request moves or renames a file or a
  declaration that the design names, first writes one at another path or
  under another name, or gives one a statement or an attribute that
  differs from the design's, correct it wherever `DESIGN.md` or `design/`
  gives the old one: grep for it. Change
  only the lines that name what changed, write no more than the code
  shows, and give the reason in the description. If the pull request makes
  any other sentence of the design false, such as a count of files or
  lemmas, or the lemma a step says it uses, correct that sentence only,
  and for a count take the number out instead of raising it. If the pull
  request already has entries for files, imports or lemmas that the design
  did not name, and it conflicts there, take all of them out, not only the
  lines in conflict, keep the base branch's text, and take what the
  description says of them out too. Where the design is wrong in more than
  that, such as a definition, a milestone or the build order, do as
  `AGENTS.md` says: propose the change in an issue.
- **Blockers that match the design.** Agents do not change other issues'
  blockers, so they stay as they were set. If the work changes which parts
  or issues build on which (the build order in `DESIGN.md`, a part's
  *Builds on*, the order of a design file's issues), so that an open issue
  needs a blocker added or removed, then once the pull request is open,
  create an issue, labelled `proposed`, that names the pull request and
  each such change, unless an open issue already asks for it. Mark it as
  blocked by the issue the pull request closes as soon as you create it,
  so that it waits for the merge.
- **Credited, and no atlas text.** The module docstrings name the published
  sources the work follows. A proof that adapts one from Tau Ceti or
  Mathlib, with the same steps in another setting, is credited in the
  module docstring by the name of the declaration it adapts; the
  description alone is not enough. Declarations taken from Tau Ceti's
  main branch, which the pinned version does not have, are in a file of
  their own, as *Files* in `AGENTS.md` says. Its header, every line before
  `module`, is that of Tau Ceti's file, with Tau Ceti's copyright line and
  `Authors:` line and not the library's. Its module docstring names Tau
  Ceti's file and each commit, and says each change you made to a
  statement or a proof. It keeps what Tau Ceti's file says of where those
  declarations come from. Tau Ceti's license requires this, and CI checks
  only the header's form. No prose copies the atlas's text: not in code,
  comments, the description or commit messages. An item's
  title, a Lean declaration's name, a formula and a citation of a published
  source are not copies. Write what you post in your own words from the
  start: a posted description is public at once. Run the atlas check
  below before you push or post, and reword each passage it finds that
  follows the atlas. Never quote what it prints, in a comment, a commit
  message or the description.
- **Good library code.** A minimal public surface with the API that
  characterizes each definition (`foo_def`, `mem_foo_iff`, `@[ext]`,
  `@[simp]`); statements at their natural generality and in their natural
  files, as `AGENTS.md` and `DESIGN.md` say; Mathlib-style names in the
  right namespace; docstrings about the mathematics; robust proofs, with
  long ones split into lemmas. Reviews most often find the following, so
  check each on that diff:
  - a `private` lemma that is not a step of one proof. One whose statement
    mentions only Mathlib or Tau Ceti types and whose proof uses nothing
    of this file's subject, or one that several proofs use, is public, in
    the file and namespace of its subject, with a Mathlib-style name and
    at its natural generality;
  - a docstring that says more than its statement, or the reverse of it.
    Read each docstring you wrote, or whose declaration you changed,
    against the statement: the direction of a map or an implication, the
    hypotheses, and each thing it says the conclusion gives;
  - `@[simp]` on a lemma that `simp` already proves, or whose left side
    `simp` rewrites. In a scratch file under `/tmp` that imports the files
    you changed, `#lint only simpNF in SymplecticGeometry` reports none of
    your lemmas;
  - inside a proof, a `rfl`, `change`, `show`, or a closing `exact` or
    `rwa`, that works only by unfolding a definition through a wrapper or
    a coercion. Use the lemma that states the equality, or add it (its own
    proof may be `rfl`); a `change` or `show` that stays has a comment
    saying why it is needed;
  - an import that the file does not use, and a step proved twice in one
    file;
  - a definition without the lemmas that say how it meets the operations
    around it, and a lemma not named after its statement as its neighbours
    are.
- **It answers earlier reviews**, if there are any.
- **It still works with the latest base branch**, which may have moved since
  the branch was made: `git fetch origin`, merge the base branch
  (`git merge origin/main`, or whichever branch the pull request targets),
  and build again as `AGENTS.md` says, and test.

The atlas check searches `/atlas` for every run of eight words, ignoring
case and punctuation, in the files the branch changes, its commit messages
and the description. It leaves out the runs that the changed files
already have on `origin/main`: the plan quotes the library in places, and
those are not yours. An item's title may show in what it prints. Save the
description you will post as
`/tmp/description.md` (in a fix or continue job, start from the pull
request's current one, from `gh pr view <number> --json body -q .body`),
and post
that file (`gh pr create --body-file /tmp/description.md`, or
`gh pr edit <number> --body-file /tmp/description.md`). Then run:

```
git log --format=%B origin/main..HEAD > /tmp/commits.txt
node - $(git diff --name-only --diff-filter=d origin/main...) /tmp/commits.txt /tmp/description.md <<'EOF'
const fs = require("fs"), path = require("path"), { execFileSync } = require("child_process");
const words = t => t.toLowerCase().match(/[a-z]+/g) || [];
const walk = d => fs.readdirSync(d, { withFileTypes: true }).flatMap(e =>
  e.isDirectory() ? walk(path.join(d, e.name)) : [path.join(d, e.name)]);
const atlas = new Set();
for (const f of walk("/atlas").filter(f => /\.md$/.test(f))) {
  const w = words(fs.readFileSync(f, "utf8"));
  for (let i = 0; i + 8 <= w.length; i++) atlas.add(w.slice(i, i + 8).join(" "));
}
const had = new Set(), git = (...a) => execFileSync("git", a,
  { encoding: "utf8", maxBuffer: 1 << 28, stdio: ["ignore", "pipe", "ignore"] });
for (const p of git("diff", "--name-only", "--no-renames", "origin/main...").split("\n")) {
  let b = [];
  try { b = words(git("show", `origin/main:${p}`)); } catch {}
  for (let i = 0; i + 8 <= b.length; i++) had.add(b.slice(i, i + 8).join(" "));
}
const copied = r => atlas.has(r) && !had.has(r);
for (const p of process.argv.slice(2)) {
  const w = [], line = [];
  fs.readFileSync(p, "utf8").split("\n").forEach((l, n) =>
    words(l).forEach(x => { w.push(x); line.push(n + 1); }));
  for (let i = 0; i + 8 <= w.length; ) {
    let j = i;
    while (j + 8 <= w.length && copied(w.slice(j, j + 8).join(" "))) j++;
    if (j > i) { console.log(`${p}:${line[i]}: ${w.slice(i, j + 7).join(" ")}`); i = j; }
    else i++;
  }
}
EOF
```

Each line it prints gives a file, the line where a run starts, and the run
of words that the atlas also has. A commit already pushed cannot be
reworded without force-pushing: leave it, and say in your comment that its
message needs a maintainer, without quoting it. Check an issue or comment
you create the same way, by saving its text to a file and passing it too.
