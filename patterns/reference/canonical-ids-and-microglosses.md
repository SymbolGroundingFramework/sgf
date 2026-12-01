# canonical_id and microglosses

Read before touching identity, sense labels, collisions, or `sanitize()`.

---

## 1. The grammar (LOCKED — do not extend unilaterally)

```
{iso_language}.{lemma}.{microgloss}.{part_of_speech}.{namespace}
```

- every field matches `[a-z0-9_]+` (**lowercase only**);
- fields are **dot-separated** — five of them;
- namespaces: `lexicon`, `synapedia_wordnet`, `private`, `document`,
  `synapedia_wikipedia`, `synapedia_wiktionary`;
- in `create_microgloss.py` the language segment is currently hardcoded `en.`.

**Gotcha:** validating an *entire* canonical_id against `^[a-z0-9_]+$` reports
every id illegal, because of the dots. Split on `.` and validate each field.

**Gotcha:** the POS column in `synapedia_entry` is **`pos_ud`** (there is also
`pos_original`). There is **no** `part_of_speech` column and **no**
`canonical_lemma` column — `canonical_lemma` exists only in memory while
`create_microgloss.py` runs and is never persisted.

---

## 2. The variant rule — *the* thing that is not in the code

Owner, 2026-09-26:

> "it's okay for SOME entries to have duplicate microgloss and canonical IDs.
> e.g. naive and naïve — no harm if both share identical microgloss and
> identical canonical_id. and spelling variations such as united states,
> center/centre, color/colour."

**So uniqueness is NOT the defect test.** The test is whether the colliding
rows denote *different entities*.

| pair | verdict |
|---|---|
| `naive` / `naïve` | **fine** — orthographic variant |
| `center` / `centre`, `color` / `colour` | **fine** — regional spelling |
| `100 meter dashes` / `100-meter dashes` | **fine** — hyphenation |
| `11th Commandments` / `11th commandments` | **fine** — case |
| `1 Cor` / `1 Cor.` | **fine** — trailing period |
| `𐑾` / `𐑽` (two Shavian letters) | **harmful** — different things |
| `Women's +83 kg` / `Women's 83 kg` | **harmful** — `+83` is a weight class |
| `1/2 + 1/4 + …` / `1/2 − 1/4 + …` | **harmful** — alternating series |

### Measured effect (2026-09-26)

```
duplicate canonical_ids            22,129 groups   45,742 rows
  orthographic variants (ACCEPT)   21,647 groups   44,376 rows   97.0%
  different entities  (FIX)           482 groups    1,366 rows    3.0%
```

An earlier repair plan forced uniqueness across all 45,742 rows. **97% of that
would have destroyed correct variant grouping.** Always classify with an
orthographic key (casefold, fold diacritics, drop hyphen/space/apostrophe,
fold regional spellings) before "fixing" duplicates — and keep script identity
in that key, so two different non-Latin characters still differ.

---

## 3. `sanitize()` — the injectivity invariant

`create_microgloss.py` → `sanitize(s) -> str`.

**The defect it had:** it did `s.encode("ascii","ignore")`, which **deletes**
every non-ASCII character, then returned `"unknown"` when nothing survived.

Measured consequence:

```
x27  en.unknown.sound.x.wiktionary          lemmas 𐑾 𐑽 𐑼 𐑻 𐑺  (Shavian)
x24  en.unknown.renders_letter_print.x...   lemmas ⠵ ⠃ ⠉ ⠙ ⠑     (Braille)
x15  en.unknown.korean_hangul_unicode...    lemmas iese ㅔ ㅖ ㅗ ㅘ
x18  en.s.plural.noun.wiktionary            lemmas ?s 🧵s Æs Æ's æ's
     → 22,129 duplicate ids / 45,742 rows (0.597% of the dictionary)
```

**The fix:** anything the ASCII fold cannot represent is *appended* as its
codepoint in hex (`𐑾` → `u1047e`), so nothing is silently lost.

**Invariants:**

1. **Injective** — distinct entities ⇒ distinct fields.
2. **s44-legal** — output matches `[a-z0-9_]+`, i.e. lowercase.
3. **Zero churn on healthy ids** — accents that NFKD decomposes are *not*
   "lost", so `Napoléon`→`napoleon`, `naïve`→`naive`, `Zürich`→`zurich`,
   `résumé`→`resume` are all unchanged. Only genuinely non-decomposable
   characters (`Æ`, `ß`, Shavian, Braille, Hangul, emoji) gain a suffix.

**Residual (cosmetic, accepted):** 554 rows still carry `.unknown.` in the
lemma segment. These are lemmas made purely of ASCII punctuation, which fold
to nothing and have no codepoint to append. They no longer collide
(harmful = 0); the label is just unattractive.

---

## 4. Repair procedure (2026-09-26)

Script: `temp/_repair_canonical_id.py` (`--apply` writes; default is dry-run).

Order of operations matters:

1. **Classify first, write second.** Split duplicate groups into
   variant (accept) vs collide (fix) using the orthographic key.
2. **Tiered repair** on collide groups only:
   - tier 1 — fixed `sanitize()` (non-Latin scripts): 521 rows
   - tier 2 — strict encoding preserving case and punctuation: 675 rows
   - tier 3 — deterministic ordinal suffix for byte-identical fields: 170 rows
3. **Pre-flight gates (all must be 0 before any write):**
   - s44-illegal new ids
   - new ids colliding with rows *not* in the repair set
   - duplicate ids *within* the repair set
4. **Verify after write** with independent code (re-derive from raw SQL rather
   than reusing repair functions — a shared bug would make both agree falsely).

**Result:** 1,366 rows updated; harmful collisions → **0**; all 7,663,951 ids
s44-legal; variants still shared; no nulls.

**Chunk your `IN (...)` lists.** SQLite caps bound parameters (~32k); a single
`IN` with 45,742 ids raises `too many SQL variables`. ~400 per chunk is safe.

---

## 5. Microglosses

A microgloss is a short machine-generated sense label, e.g. `bank` →
`sloping_land`, `financial_institution`. It is embedded in the canonical_id.

### Measured quality (2026-09-26)

- mean **3.00 tokens**, 99.3% exactly 3 — *contradicts* `SPECIFICATION_v2.md`,
  which claims `min_tokens: 5, max_tokens: 9`;
- `bank`: 25 senses / 25 distinct labels / 0 shared tokens — genuinely
  discriminative;
- collision rate **2.54%** within a lemma pooled across namespaces; in the
  owner's correct domain `(namespace, lemma)` it is **7,864 rows**;
- **genuine** `(namespace, lemma, microgloss)` collisions: **15,464 rows =
  0.202%** of the dictionary;
- weak spots: person entries (`william_december_11`, `genoa_22_april`) and some
  WordNet labels (`issues_forth_point_which`).

### Decision: do NOT blanket-review

A full LLM review would be **76,639 calls** (7.66M ÷ 100) against a corpus
that is 99.8% clean on the metric that matters. Review **targeted defect
classes only**. If a review is ever run, use a *discrimination* task (given
the lemma and its senses' microglosses, identify which sense a sentence means)
rather than a vibe rating — only genuine failures surface, and uniqueness must
be scoped to `(lemma, pos, namespace)`, the s44 domain, not lemma alone.

### Non-Latin lemmas do NOT damage microglosses

This was checked explicitly because the `sanitize()` defect suggested it might:

| path | folds? | evidence |
|---|---|---|
| `normalize()` (builds lemma groups) | **no** (NFC + lower) | `normalize() → ''` : **0 rows** |
| `_tokens()` (gloss tokenisation) | **no** (`lower().split()`) | non-Latin lemmas keep content |
| `_resolve_collisions()` | sets flags only | own comment: *"Keep their microglosses as-is"* |
| `americanish_spelling()` | **YES — lossy** | 657 lemmas → `''` |

`americanish_spelling()` shares the old `encode("ascii","ignore")` bug, but it
only feeds spelling-variant *detection*, whose result is guarded by
`if canonical_key:` — and `''` is falsy, so the empty key never leaks.
Measured across the 756 affected rows: **`is_variant = 0`, empty microglosses
= 0.** Those rows carry good English labels (`⠁`→`digit`, `ə`→`schwa_sof`).

**Conclusion:** regenerating microglosses would **not** re-break repaired
canonical_ids. The fold damage is confined to `sanitize()`.

**Follow-up worth doing:** `americanish_spelling()` should still be given the
same codepoint treatment, for correctness rather than urgency.

---

## 6. Related

- `synapedia/create_microgloss.py` — generator, `sanitize()`, `build_canonical_id()`
- `synapedia/build_fragment_index.py` — fragment tables
- `src/glean/v3_lexical/canonical.py` — `make_canonical_id()` on the glean side
- `temp/_repair_canonical_id.py`, `temp/_verify_cid.py` — repair + verification
- `fragments.md` and `known_gotchas.md` — companion notes in the architecture working set, not included here
---

*Part of [Knowledge Graph Design Patterns](../README.md).*
