# The four missing card fields — specification

**Status: SPECIFIED.** These four fields do not exist in any of the 30 cards today. Verified: a
search for `round-trip` across `kg_design_patterns\` returns **zero matches in sixteen files.**

They are written here, as a spec, **before** they are written into cards, because a field whose
meaning is settled after it has been filled thirty times has been filled thirty times wrongly.

**What the cards already have** — twenty sections each, confirmed from `patterns_volume_1.md`:
Classification · One-line purpose · Trigger · Problem · Why the simple model fails · Minimum
semantic form · Canonical example · What it preserves · What it does not establish · Why it
matters · Cost · When not to use · Platform encodings (UMS/SQL, Neo4j, RDF, TypeDB) · Good-case
query · **Guard** · **Prove it can fire** · Cross-domain transfer · Related patterns.

**The four fields fill real gaps in that set.** A card can tell you what a pattern costs and when
not to use it, and still not tell you how you know you broke it, what must travel with it, or
what it leaves behind.

---

## 1. Round-trip test

**The question:** *if I take this pattern out of the projection and put it back into the ledger,
do I get the claim I started with?*

Not "is the data there." **Is the claim there.** A projection can contain every column of a
synapse and still fail to carry the fact that it was *reported* rather than *believed* — and the
round trip returns a different claim, correctly formed, that nobody wrote.

**Format:**

```text
## Round-trip test

Out:    <what leaves the ledger — by object and field>
Back:   <what a rehydration reconstructs>
Result: same claim / different claim / incomplete claim
Lost:   <what does not survive, named, or "nothing">
```

**Rules.**
- **"Nothing" is a legal answer** and occasionally the right one — but it must be argued, and
  one sentence saying so is not an argument.
- **The round trip is out-and-back, never one-way.** A pattern that projects losslessly but
  cannot be rebuilt is still broken, because the ledger is the home and the graph is a view.
- **A round trip that returns the same rows but a different claim is a FAILURE, and this is the
  case the field exists to catch.** Row equality is not claim equality.
- **Never write a round-trip test that has not been reasoned through.** This is a specification,
  not a measurement. Nothing in this workspace executes.

## 2. Provenance requirement

**The question:** *what provenance must travel with this pattern, or it is not this pattern?*

**Format:**

```text
## Provenance requirement

Minimum:   <the fields that must be present>
Source:    <what may assert them — a named writer, never "the system">
Time:      <which clocks must be stamped>
Identity:  <what must be resolvable>
Absent ->  <what the pattern degrades into, stated plainly>
```

**Rules.**
- **The `Absent ->` line is the field.** A card that lists provenance without saying what the
  pattern becomes when it is missing has not specified anything.
- **Name the writer.** A governance reader's first question is not *is this there* but *who put
  it there* — and "the system" is not an answer.
- **Do not require provenance the pattern does not use.** Over-specifying is its own defect: a
  card that demands a proof trace for a pattern with no evidence is a card nobody will follow.

## 3. Common failure modes

**The question:** *how does this actually break in a real deployment?*

**Format:**

```text
## Common failure modes

1. <the mistake>  ->  <what it produces>  ->  <which guard catches it>
2. ...
```

**Rules.**
- **Each line names a guard that already exists.** A failure mode with no guard is a complaint;
  a failure mode with a guard is a reason the guard is there.
- **Draw from `Cost`, `When not to use`, and `Prove it can fire`** — do not invent a fourth
  source. Most real failure modes are a guard written for a failure nobody anticipated.
- **Prefer the failure that looks like success.** A claim that is present, well-formed, and
  wrong outranks a crash. **This is the book's whole argument, applied to its own catalog.**
- **No more than five.** A list of twelve is a list nobody has prioritised.

## 4. Canonical objects

**The question:** *which ledger objects does this pattern create or require?*

**Format:**

```text
## Canonical objects

Creates:  <tables / objects>
Requires: <objects that must already exist>
Touches:   <objects it reads or updates but does not own>
```

**Rules.**
- **`Requires` is the load-bearing column.** A pattern whose preconditions are unstated is a
  pattern that gets applied in the wrong order, which is what `pattern-interaction` exists to
  catch.
- **Use the canonical object names from the schema.** Do not invent table names in a card. If the
  name is unsettled, say the concept, not a guess at the column.
- **`Touches` prevents the double-write error** — two patterns both writing a field neither owns.
- **No row counts, no entity counts.** **Three different Synapedia counts circulate in this
  corpus and `canon_lock.md` lock 10 forbids citing any of them.** A card that names a count is
  asserting a number nobody has measured.

---

## Where these four go

Each card gains four sections, placed so the card reads in the order a drafter needs:

```text
... existing ...
## Guard
## Prove it can fire
## Round-trip test          <- new
## Provenance requirement   <- new
## Common failure modes     <- new
## Canonical objects        <- new
## Cross-domain transfer
## Related patterns
```

**After `Prove it can fire` and before `Cross-domain transfer`.** The first three close the
verification argument — what breaks it, what it needs, how it fails — and `Canonical objects`
belongs with them because it is the card's dependency declaration. `Cross-domain transfer` then
reads as the outward-facing material it is meant to be.

---

## The rule these four fields exist to serve

**A card that cannot be verified is a brochure.** The book already argues this in
`proof-patterns`: *a guard never made to fail is a line in a file.* These four fields extend the
same demand to the catalog itself — **a pattern nobody can round-trip, nobody can bound, and
nobody has watched fail is documentation, and the book should not ship thirty of them.**

## Rights and honesty constraints that bind all thirty

- **`discourse_dependency_framework.md` is third-party** — arXiv:2407.12473v1, Kun Sun (Tübingen)
  & Rong Wang (Stuttgart), **CC BY-NC-ND 4.0. Do not reproduce its text or tables. Cite only.**
- **Nothing has been run.** Every "Prove it can fire" is a specification of a test, not a record
  of a result. **No card may use the past tense about a guard firing.**
- **Do not coin laws to be quotable** — `chapter_method.md:67`.
- **Do not smooth a collision** — give it a status in `book_catalog.md` §7 instead.
---

*Part of [Knowledge Graph Design Patterns](README.md).*
