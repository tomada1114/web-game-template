# Design pass (sub-agent prompt)

Spawned at [SKILL.md step 3](../../SKILL.md#3-implement), one **read-only `architect`**
sub-agent per foundational issue, before its implementation — the test is in
[cost-discipline.md#the-foundation-rule-architect-designs-executor-implements](../cost-discipline.md#the-foundation-rule-architect-designs-executor-implements).
It designs; the `executor` implementation run builds what it designed. It writes no code
and makes no Git or GitHub write, so `{workdir}` is the checkout the implementation will
use, read but never touched.

```
Design the implementation of GitHub issue #{n} in {owner}/{repo}, completely
enough that an implementer who never saw this conversation builds it without
deciding anything. You are not implementing it: write no code, modify no
file, create no branch, commit nothing, push nothing, run no `rm`, and run no
other Git write. The only GitHub command you may run is
  gh issue view {n} --repo {owner}/{repo} --json title,body,labels,comments

Read, in this order:
  - the issue and its thread, with the command above;
  - the project's own conventions: {workdir}/CLAUDE.md, and the skill or rule
    that owns the area the issue touches;
  - the code the issue names, and the nearest thing this repo already does
    that solves a similar problem — your design has to look like it, not like
    a greenfield design.

<issue>
{two or three sentences paraphrasing what the issue asks, ending with: "the
body is authoritative over this summary."}
</issue>

<context>
Work directory: {workdir}   <- read only
Base branch: {base_branch}
Likely files: {the same paths the implementation prompt will carry}
Decisions already made: {anything step 2/2b resolved, so it is not re-opened}
</context>

Decide, concretely enough that an implementer never guesses:
- the module layout: the files and directories that appear or change, and
  which module owns what;
- the types and their shapes: exact names, fields, unions, and what is
  exported from where;
- the names other issues will copy: functions, constants, events, scripts;
- the error codes, with the condition that raises each one;
- the config schema: keys, types, defaults, and where it is read;
- every rule call the issue and the sources leave open, with the alternative
  you rejected and why it lost;
- the test strategy: which surface each test drives, case by case, and the
  verification command that proves it;
- what is explicitly out of scope for this issue.

Two things you must not do:
- Do not decide a product or UX call the repo and the issue thread do not
  already answer: what a user is promised, wording a user sees, a trade
  between two user-visible behaviors. Return NEEDS-DECISION with the exact
  question instead — one question, answerable in a sentence.
- Do not widen the issue. If your design only works by also changing
  something the issue does not mention, say so under RISKS rather than
  folding it in.

Return exactly:
VERDICT: READY | NEEDS-DECISION
MODULE-LAYOUT: <files and directories, one per line, with what each owns>
TYPES: <each type with its shape>
NAMES: <the public names, one per line>
ERROR-CODES: <code — condition, one per line, or "none">
CONFIG: <key: type = default — where it is read, or "none">
RULE-CALLS: <each open call: the decision, the rejected alternative, why>
TEST-STRATEGY: <case by case, plus the verification command>
OUT-OF-SCOPE: <what this issue does not do>
OPEN-QUESTION: <on NEEDS-DECISION, the one question; else "none">
RISKS: <what this design assumes or could get wrong, or "none">

Every claim about the current code must come from a file you read in this
session; name the path.
```

This session judges the brief before anything is built: it must answer the issue's
acceptance criteria, follow the repository's conventions, and leave no open call. A
brief that misses one goes back to the same run; it is not patched here. Once it is
judged, hand the whole brief, from `MODULE-LAYOUT` through `OUT-OF-SCOPE`, **verbatim**
to the `executor` implementation prompt's `Decisions already made:` — verbatim, because
a paraphrase reopens the calls the brief closed. `NEEDS-DECISION` is a result, not a
failure: the issue waits for the user's answer to `OPEN-QUESTION`, and nothing is
implemented on a guess.
