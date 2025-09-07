# Ideas Guidelines
September 06, 2025 — Owner: Dave

## Status system
- 🔴 Exploring: hypothesis; shaping problem and outcome
- 🟠 Drafting: brief exists; scope, impact metrics, approach defined
- 🟢 Validated: evidence accepted; ready to use or promote; designate canonical
- 🔵 Promoted→(Strategy|Execution): moved out of Ideas; Ideas keeps a pointer
- ⚪ Merged→ID-XXX: combined into another idea; keep pointer only
- ⚫ Archived (reason): closed; keep evidence links for traceability

## Row fields
- status: bracketed emoji status, e.g., `[🟢 Validated]`
- tags: short topical labels for filtering
- badge: 📌 Canonical cue when a canonical doc exists
- canonical: single source-of-truth file path
- evidence: supporting sources and references
- related: adjacent resources
- promoted: target docs after promotion
- what/origin/purpose/milestone/next: optional clarity fields

## Canonical rules
- Layers 01–04 are canonical for their scope.
- 05-research may mix canonical/non-canonical; mark canonical in front-matter and reference from Ideas.
- Canonical at Drafting is optional; at Validated it should be set.

## Example row
```
ID-007 · Meaning-Making Through Creative Expression
status: [🟢 Validated] · tags: [creativity, art, expression, meaning] · badge: 📌 Canonical
canonical: @docs/05-research/c--creative-expression-meaning-research.md
evidence: @docs/05-research/art-therapy-outcomes-study.md
related: @docs/05-research/narrative-identity-construction.md
promoted: @docs/03-specs/prds/creative-expression-program-v1.md
```

## Changelog
- September 06, 2025 — Initial guidelines created for Meaning Institute ideas management.
