# Keyword Quality, Relevance, and Filtering Rules

This reference defines the deterministic qualification layer used by `SKILL.md`. Preserve raw imported rows. Filtering changes eligibility/status; it does not erase source data.

## 1. Two separate decisions

Every keyword must have both:

- **Research eligibility:** useful for vehicle, competitor, product, or market research.
- **Title eligibility:** suitable for an actual Alibaba product title for the current product and target configuration.

Examples:
- `BMW G80 M3 wheel fitment`: research-eligible; title-eligible only when naturally phrased and relevant to the listing.
- `BMW G80 M3 19x10.5 ET20 forged wheels`: title-eligible only if the exact wheel product and fitment are evidenced.
- `BMW steering wheel`: neither eligible for automotive rim title generation nor wheel-fitment research in this project.
- `motorcycle forged wheels`: unrelated product category; reject for this project.

## 2. Qualification pipeline

| Stage | Check | Output |
|---|---|---|
| 1 | File/schema validation | valid row or import error |
| 2 | Raw preservation | immutable source row reference |
| 3 | Text normalization | canonical candidate |
| 4 | Duplicate/synonym resolution | canonical keyword ID |
| 5 | Product/category semantics | automotive wheel relevance |
| 6 | Search-intent classification | informational, fitment, commercial, navigational, other |
| 7 | Vehicle/generation association | exact, broad, conflicting, none |
| 8 | Specification validation | verified, conditional, conflicting, unsupported |
| 9 | Brand/trademark review | allowed, restricted, blocked, review |
| 10 | Score + rule decision | status, reason codes, eligibility flags |

## 3. Relevance scoring (0–100)

Use this score to prioritize review and ranking, not to override hard constraints.

| Dimension | Weight | What to assess |
|---|---:|---|
| Automotive wheel product relevance | 25 | Does the term clearly refer to automotive rims/wheels? |
| Target vehicle/generation match | 25 | Does it match the target make/model/generation/market? |
| Specification/fitment validity | 20 | Are size, PCD, offset, center bore, axle, and configuration claims supported? |
| Construction/process match | 10 | Does forged/cast/monoblock/two-piece wording match the actual product? |
| Commercial intent | 10 | Does it express a relevant purchase, supplier, manufacturer, or wholesale intent? |
| Semantic clarity and language quality | 10 | Is the phrase understandable, non-ambiguous, and usable English? |

Suggested triage:
- 80–100: qualified candidate, subject to hard gates.
- 60–79: pending human review or conditional qualification.
- 0–59: default reject for current target; retain raw record and reason.

A score is never proof of fitment. A high-scoring term with a wrong PCD, wrong generation, false construction claim, or blocked trademark use must be rejected/blocked.

## 4. Status definitions

| Status | Meaning | May enter title engine? |
|---|---|---|
| Raw | Imported, not yet evaluated | No |
| Qualified | Passed semantic and applicable factual checks | Yes, if title-eligible |
| Conditional | Valid only under stated configuration/product conditions | Only after conditions are satisfied |
| Pending Review | Ambiguous or requires a human decision | No |
| Rejected | Not relevant or not suitable for the current project/target | No |
| Blocked | Prohibited or materially misleading wording | Never |
| Archived | Retained for history, not active | No |

## 5. Reason codes

Use one or more stable codes:
- `IRRELEVANT_PRODUCT`
- `WRONG_VEHICLE`
- `WRONG_GENERATION`
- `WRONG_YEAR`
- `WRONG_MARKET`
- `WRONG_TRIM`
- `WRONG_AXLE`
- `WRONG_FITMENT`
- `WRONG_WHEEL_SPEC`
- `UNSUPPORTED_SPEC`
- `WRONG_CONSTRUCTION`
- `WRONG_SEARCH_INTENT`
- `COMPETITOR_RISK`
- `TRADEMARK_RISK`
- `MISLEADING_OEM_CLAIM`
- `SPELLING_ERROR`
- `DUPLICATE`
- `SYNONYM_OF`
- `LOW_SEMANTIC_RELEVANCE`
- `AMBIGUOUS_MEANING`
- `OUT_OF_BUSINESS_SCOPE`
- `INSUFFICIENT_EVIDENCE`

## 6. Product and semantic filtering

### In-scope product concepts

Keep as candidates only when the actual product supports the claim:
- forged wheels, cast wheels, alloy wheels, custom wheels, performance wheels;
- monoblock, two-piece, three-piece;
- lightweight, flow-formed, rotary-forged, or other construction/process terms only when technically accurate;
- wheel rims, custom rims, automotive wheels;
- diameters, widths, offsets, PCD/bolt patterns, center bore, load ratings;
- finishes and colors actually offered;
- manufacturer, factory, supplier, wholesale, custom order, and distribution intent when commercially relevant.

### Default out-of-scope concepts

Usually reject for this wheel-rim project:
- motorcycle/bicycle wheels;
- steering wheels;
- industrial trolley/caster/pulley wheels;
- wheel bearings, hubs, spacers, adapters, lug nuts, tires, brakes, suspension, and unrelated accessories unless explicitly added to the product scope;
- car accessories as an unqualified broad term;
- used/second-hand, rental, repair-only, wallpaper, image-download, toy, game, or unrelated file-download intent.

These are defaults, not irreversible global bans. If the user expands the product catalogue, update the allow/block rules and retain the change history.

### Ambiguity handling

Do not auto-qualify terms such as `wheel`, `rims`, `forged`, or `BMW accessories` based on a single token. Use surrounding phrase, category, landing page, source context, and related terms. If still ambiguous, set `Pending Review`.

## 7. Search intent classes

| Intent | Research use | Title use |
|---|---|---|
| Product purchase | Yes | Usually yes |
| Manufacturer/supplier/wholesale | Yes | Yes when listing supports B2B offer |
| Vehicle fitment/specification | Yes | Conditional; must be natural and exact |
| Installation/owner experience | Yes | Usually no, unless a natural product phrase |
| Repair/troubleshooting | Yes, if relevant to research | No |
| Used/second-hand | Optional research | No by default |
| Rental | No for current product scope | No |
| Images/wallpaper/download | No for title research | No |
| Brand/model navigation | Yes | Restricted; trademark review |

## 8. Normalization and deduplication

- Keep `raw_keyword` exactly as imported.
- Create `normalized_keyword` with normalized whitespace, case, punctuation, and standard units.
- Create `canonical_keyword` only when two phrases have the same meaning and intent.
- Do not merge terms that differ materially by vehicle, generation, market, year, axle, size, or search intent.
- Keep Google and Alibaba metrics in separate source-specific records.
- Record synonym relationship and normalization rule used.
- Do not discard meaningful long-tail terms merely because a shorter head term exists.

Examples:
- `19 inch forged wheels` and `19-inch forged wheels`: normalization candidate.
- `BMW G80 M3 wheels` and `BMW F80 M3 wheels`: never merge; different generations.
- `5x112 wheels` and `5x120 wheels`: never merge; different bolt patterns.
- `BMW M3 wheel fitment` and `BMW M3 forged wheels`: related but different intent; do not collapse into one canonical phrase.

## 9. Vehicle and specification association

Use a normalized vehicle key:
`make + model + generation/chassis + year + market + trim/modification`.

A keyword may be:
- exact match;
- broader model-level term;
- applicable to multiple verified configurations;
- conflicting;
- unrelated;
- unknown.

Never infer that a specification fits all versions because it appears on one trim. Validate front and rear independently. Distinguish OEM, OEM Optional, aftermarket, owner-installed, and theoretical/calculated evidence.

## 10. Allowlist, blocklist, and review list

Each rule should include:
- rule ID and version;
- phrase/pattern or semantic category;
- action (allow, block, review, conditional);
- scope (global, product family, vehicle, generation, market);
- reason and evidence;
- creator/reviewer and timestamp.

A broad block rule must not silently block valid terms in a new product category. Scope rules narrowly where possible.

## 11. Brand and competitor risk

- Competitor brand/model terms are for internal research by default.
- Do not claim affiliation, authorization, OEM status, or identical product identity without documentary support.
- Do not use competitor product model names as generic style descriptors automatically.
- Flag terms likely to mislead buyers or imply counterfeit/replica products.
- Keep restricted terms in research records but out of public title candidates until reviewed and permitted.
- Competitor mapping requires exact product identity and verified URL.

## 12. Quality report

Report by import batch and platform:
- rows received, parse errors, duplicates, unique terms;
- qualified, conditional, pending, rejected, blocked;
- top exclusion reasons;
- score distribution;
- Google/Alibaba overlap;
- terms missing metrics (do not impute);
- terms awaiting review;
- category and generation distribution;
- false-positive/false-negative corrections from human review.

Use explicit denominators. A qualification rate is not a search-demand metric and not a title-coverage metric.

## 13. Vehicle, chassis, model-code, and specification keywords are first-class entities

Do not classify vehicle and fitment tokens as low-value noise merely because they are not generic product nouns. Preserve and classify at least these dimensions independently:

- Make / brand (e.g. BMW)
- Model / series (e.g. M3)
- Chassis / generation (e.g. G80, F80, G81)
- Body style (Sedan, Touring, Coupe, etc.)
- Model year and LCI state
- Trim / modification (Base, Competition, xDrive, CS, etc.)
- OEM wheel model/code (e.g. 824M, 825M, 826M, 963M, 1000M)
- Competitor brand and exact wheel model/code
- Diameter, width, offset/ET, PCD/bolt pattern, center bore, tire size, axle
- Finish/color and surface treatment

These are separate keyword entities and may form compound long-tail phrases. Do not merge different chassis, model years, trims, markets, OEM codes, competitor model codes, or specifications into one canonical keyword. A term wrong for the current target (for example F80 in a G80 title batch) is scoped out of the current title set but retained in the broader vehicle keyword database with WRONG_GENERATION; it is not globally deleted.

OEM and competitor model codes are priority research terms. Their title eligibility is conditional on the product being a clearly described style/design reference, natural wording, trademark review, and no implication of OEM origin, affiliation, authorization, or counterfeit identity. For public title candidates, use the model code with 'Style' (e.g. 824M Style) only after the risk review passes. Otherwise keep it research-only.

## 14. Public keyword research when platform exports are absent

When Google Keywords and Alibaba Keywords imports are unavailable, collect publicly observable keyword seeds from search suggestions, indexed product titles, competitor category/product pages, and public marketplace listings where accessible. Store source URL, observation date, query/context, and source type. Label these as Publicly observed keyword seed or Research proxy. They are not Google search-volume data, Alibaba search-frequency data, or verified popularity rankings. Never fabricate numeric metrics or platform demand.

## 15. Wheel specification keywords for international B2B search

Treat these as distinct, high-priority keyword dimensions:

| Dimension | Common English forms | Qualification requirements |
|---|---|---|
| Diameter | Size, inch, 19 inch, 20-inch | Must match actual SKU or supported configurable range |
| Width | Width, 9.5J, 10.5J | Preserve J notation and axle assignment |
| Bolt pattern | PCD, 5x112, 5x120, bolt pattern | Must match drilled configuration; do not merge patterns |
| Offset | ET, offset, ET20, +20mm | Preserve source notation, sign, unit, and front/rear assignment |
| Center bore | CB, center bore, hub bore, 66.6mm | Must be verified; do not assume interchangeable tolerances |
| Configuration | Staggered, square, front, rear | Must match the offered setup and axle-specific specs |

For title prioritization, generally rank Size/diameter, PCD, and ET as primary fitment parameters; width/J as another high-value parameter; center bore as conditional/high-specificity. This is a strategic priority, not a claim about measured Alibaba search volume. Keep exact specs as separate entities and compound long-tail phrases. Do not globally block numeric or alphanumeric parameter tokens.


## 16. V1.4.0 — Numeric fitment parameters and competitor model coverage

### Numeric specifications are high-value keyword entities

Treat exact numeric parameter phrases and combinations as first-class keyword entities, not generic attributes:
- diameter: `19 Inch`, `20 Inch`, `21 Inch`;
- width: `9.5J`, `10J`, `10.5J`, `11J`;
- PCD: `5x112`, `5x120`;
- offset: `ET15`, `ET20`, `ET22`, `ET25`, `ET29`, `ET35`, `ET40`;
- center bore: exact values only where sourced;
- compound combinations: e.g. `20x9.5 21x10.5 5x112 ET20`.

These examples are search/research seeds, not claims that every value fits every vehicle. Keep numeric values tied to their source, target configuration, axle, and evidence class. Never fabricate search metrics or call a parameter popular based only on an isolated example.

### Parameter demand/evidence ranking

Rank exact parameter phrases using this hierarchy:
1. Imported Alibaba Search Frequency / Search Trend, if supplied.
2. Imported Google Search Volume / CPC / Competition, kept as a separate platform signal.
3. Repetition across exact competitor product pages for the target vehicle/generation.
4. Repetition across documented owner installations, with case count and scope.
5. Public marketplace listings and search suggestions as qualitative proxy only.

A parameter's occurrence frequency in a collected sample is not equivalent to platform search volume. Reports must label the metric and denominator.

### Competitor model keyword coverage

- Store every competitor brand and exact model code as a separate keyword entity.
- Track title eligibility independently from research eligibility.
- Every relevant, title-eligible competitor model must be represented in at least one final title candidate.
- For competitor-style public title wording, pair the model code with `Style` and place it at the beginning of the title, subject to trademark and marketplace-policy review.
- Do not collapse two distinct competitor models into one canonical keyword.
- If a model is excluded, pending, or blocked, preserve it with reason code and show it in the coverage ledger; do not silently omit it.
- Distinguish competitor model codes from OEM wheel codes in keyword categories and coverage reporting.

### Customization semantics

When the manufacturer confirms full customization, classify `custom forged wheels`, `custom wheel size`, `custom offset`, and related terms as capability/search-intent terms. However, never use generic phrases such as `Custom Size`, `Custom Width`, or `Custom ET` to replace concrete numeric keyword entities in a title. Concrete examples must retain their evidence class and must not imply universal fitment.
