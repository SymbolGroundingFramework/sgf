# Knowledge Graph Design Patterns

> Knowledge graphs rarely fail because they lack nodes, edges, labels, or queries.
> They fail when they lose the distinctions needed to defend a consequential answer.

Thirty patterns for building knowledge graphs that can defend their answers. Each pattern is a **card**: a named, reusable distinction that a graph must preserve — canonical identity, source basis, evidence, conflict, authority, time, correction, projection fidelity — together with the query that uses it, the guard that proves it can fire, and the platform encodings for carrying it.

Each card carries twenty sections: classification, one-line purpose, trigger, problem, why the simple model fails, minimum semantic form, canonical example, what it preserves, what it does not establish, why it matters, cost, when not to use, platform encodings (UMS/SQL, Neo4j, RDF, TypeDB), good-case query, guard, prove it can fire, cross-domain transfer, and related patterns. [`CARD_FIELDS_SPEC.md`](CARD_FIELDS_SPEC.md) specifies four further fields the cards do not yet carry, and says why they are written down before being filled in thirty times.

## The thirty, by volume

### Volume I — Claim Structure Patterns
`P-01` Canonical Synapse Card · `P-02` Role-Bound Participant · `P-03` Source-Span Anchor · `P-04` Nested Content · `P-05` Ordered Synapse Stream · `P-06` Recursive Synapse Group · `P-07` Typed Beside Link — [read](patterns_volume_1.md)

### Volume II — Identity and Grounding
`P-08` Canonical Identity and Alias · `P-09` Candidate Entity Resolution · `P-10` Dictionary Grounding · `P-11` Semantic Profile · `P-12` Ontology Adoption Gate — [read](patterns_volume_2.md)

### Volume III — Evidence, Uncertainty, and Authority
`P-13` Candidate, Ghost, and Gap · `P-14` Evidence and Proof Trace · `P-15` Conflict and Supersession · `P-16` Authority Reference · `P-17` Finding Record · `P-18` Decision Record — [read](patterns_volume_3.md)

### Volume IV — Time and Lifecycle
`P-19` Multi-Clock Time Anchor · `P-20` Correction and Supersession Row · `P-21` Retraction, Deletion, and Redaction Split · `P-22` Transition Receipt — [read](patterns_volume_4.md)

### Volume V — Projection and Explanation
`P-23` Convenience Relation Projection · `P-24` Projection Fidelity Contract · `P-25` ProjectionContract · `P-26` Qualified Rehydration · `P-27` Progressive Explanation Ladder — [read](patterns_volume_5.md)

### Volume VI — Operation and Proof
`P-28` Canonical Semantic Store · `P-29` Dual Compiler · `P-30` Semantic CI and Guard Battery — [read](patterns_volume_6.md)

## Start here, then go deeper

| Document | What it settles |
|---|---|
| [The Pattern Compass](patterns_part_1.md) | Why these patterns exist — the distinctions a graph loses first |
| [The Thirty-Pattern Design Language](patterns_part_2.md) | How the full catalog fits together |
| [Pattern Interaction Matrix](Pattern_Interaction_Matrix.md) | Which pattern requires which — dependencies, triggers, invalidations, guards |
| [Domain Casebook](domain_casebook.md) | Four consequential systems, one accountable pattern language |
| [Minimal Viable Semantic System](Minimal_Viable_Semantic_System_guide.md) | The smallest system that can still defend its answers |
| [Developer Starter Kit](Developer_starter_kit.md) | A runnable minimal semantic system |
| [Implementation Playbook](implementation_playbook.md) | End-to-end, through a warranty-claim walkthrough |
| [Implementation Companion Sections](implementation_companion_sections.md) | The complete companion set |
| [LLM and RAG Implementation Guide](LLM_RAG_implementation_guide.md) | Using generative AI without losing semantic standing |

## Reference material

Two documents the patterns depend on, which exist nowhere public: the [closed-role and composition grammar](reference/roles-and-composition.md) and the [canonical-ID and microgloss grammar](reference/canonical-ids-and-microglosses.md). See [reference/](reference/README.md) for what each settles — and for why the UMS SQL schema is linked rather than copied.

## The patterns are not a checklist

They form a dependency network: a source claim creates a need for source basis; source basis creates a need for identity and grounding; grounding and evidence create a need for uncertainty, authority, time and review. As the interaction matrix puts it:

> A pattern becomes necessary not because another pattern exists, but because a new question, consequence, transformation, or audience boundary requires a distinction the current model cannot preserve.

## Relationship to the book

These are the operating detail behind *[THE SYNAPSE](../books/SYNAPSE.pdf)*'s appendix, **The Thirty Pattern Cards**. The book argues why the predication is the unit; these volumes show what a graph built on it has to preserve, pattern by pattern, with the queries and guards that prove each one is doing work.
---

*Part of [Knowledge Graph Design Patterns](README.md).*
