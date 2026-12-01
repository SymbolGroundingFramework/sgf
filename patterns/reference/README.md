# Reference material

Two documents the patterns depend on. They are reproduced here because they exist nowhere public — without them, several cards state a rule whose reasoning is unavailable.

## [Roles and Typed Predication Composition](roles-and-composition.md)

The closed fifteen roles and the composition grammar: the one-home rule, role compatibility, the containment and nesting families, and typed inter-predication relations. This is the reasoning behind **P-02 Role-Bound Participant** and **P-06 Recursive Synapse Group**.

> **Status: proposed constitutional amendment.** It is a proposal, not the adopted grammar. It is here because the rationale is not in the book, not because it is settled.

## [Canonical IDs and Microglosses](canonical-ids-and-microglosses.md)

The grammar for canonical identifiers, the variant rule, the injectivity invariant on `sanitize()`, the repair procedure, and measured microgloss quality. This is the substrate under **P-08 Canonical Identity and Alias** and **P-10 Dictionary Grounding**.

It opens by stating that the grammar is **LOCKED — do not extend unilaterally**, which is itself the point of P-08: an address space that grows casually is no longer an address space.

## What is deliberately not here

**The UMS SQL schema.** It exists in several versions — v1, a v1.2 candidate, a 32-table compiler schema — and the authoritative DDL lives in [prose-to-sql](https://github.com/SymbolGroundingFramework/prose-to-sql) as `big_picture_docs/SCHEMA.md`, which the build reads directly on every run. A second copy here would be a third version, and third versions drift.

**Compiler internals.** The composition-model and grounding specifications cite `Stage13_Tech_Spec.md` and `AGENTS.md`, neither of which is public. They would arrive with dangling references, which is worse than a link that admits the gap.

---

*Part of [Knowledge Graph Design Patterns](../README.md).*
