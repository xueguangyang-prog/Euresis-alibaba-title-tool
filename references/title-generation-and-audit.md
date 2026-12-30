# Alibaba Title Generation and Quality Audit

## 1. Purpose

Generate accurate, readable, competitive Alibaba International product titles from verified product facts and qualified keywords. Optimize coverage without keyword stuffing. The maximum title length is 128 characters; the preferred target is exactly 128 characters only when the title remains fully relevant and accurate.

## 2. Separate candidate research from product listing

### Candidate research titles
- Used to explore keyword structures for a vehicle generation or market.
- May include multiple fitment concepts only if clearly framed as research candidates, not as a claim that one SKU supports every combination.
- Do not mix incompatible generations or unsupported specifications.

### Live listing titles
- Must bind to one real SKU or clearly defined product family.
- Must reflect actual construction, finish, available sizes, and supported fitment.
- Must not claim fitment to a vehicle configuration without evidence.
- Must not use competitor terms in a way that implies affiliation or product identity.

## 3. Title construction model

Use a flexible structure, not a rigid keyword concatenation template:

`[Vehicle / Generation] + [Core Wheel Product] + [Verified Specification or Construction] + [Supported Benefit / Finish] + [Commercial Intent]`

Possible elements:
- vehicle make/model/generation;
- forged or cast wheels;
- custom alloy wheels / performance wheels / rims;
- diameter/width/offset/PCD only when supported and useful;
- monoblock/two-piece/three-piece only when true;
- finish/color only when offered;
- manufacturer/wholesale/supplier only when true.

Do not include every element in every title. Prefer the strongest coherent phrase.

## 4. Hard gates (must pass all)

| Gate | Pass condition | Fail action |
|---|---|---|
| Product identity | Forged/cast and construction claims match product facts | Reject |
| Vehicle accuracy | Make/model/generation/year/market/trim are supported | Reject or narrow claim |
| Fitment accuracy | Every size/specification is evidenced for target configuration | Remove unsupported claim or reject |
| Axle accuracy | Front/rear values are not mixed | Reject |
| Keyword eligibility | Every keyword is qualified and title-eligible | Remove or reject |
| Claims | No unsupported OEM, certification, material, weight, strength, or performance claim | Remove or reject |
| Competitor/trademark | No misleading affiliation, counterfeit implication, or unreviewed restricted term | Block/review |
| Readability | Natural English, understandable to buyers | Rewrite |
| Length | No more than 128 characters | Shorten |

A failed hard gate cannot be compensated by a high score.

## 5. Exactly 128 characters without padding

- Aim for exactly 128 characters when evidence-supported wording naturally allows it.
- Never add irrelevant keywords, repeated synonyms, fake specifications, competitor names, or unsupported claims solely to reach 128.
- If the best safe title is shorter, preserve the shorter title and record `exact_128=false` with reason `NO_RELEVANT_SUPPORTED_EXTENSION`.
- If title length is 129+, shorten it and recount.
- Store the exact count and counting method with each candidate.
- For English titles, prefer standard ASCII characters to avoid ambiguous platform counting. For non-ASCII content, count Unicode code points and note that platform-specific counters may differ.
- Verify in the Alibaba title field or current platform guidance when available; do not claim platform validation if it was not performed.

## 6. Keyword coverage optimization

Use a weighted coverage model after hard gates pass.

For title (t), define:
- (K_t): distinct qualified, title-eligible keyword concepts covered by the title;
- (w_k): priority weight for keyword (k), derived primarily from relevance and fitment/product applicability; supplied search metrics are secondary;
- (R_t): readability and coherence score;
- (D_t): duplication/redundancy penalty.

A candidate objective can be:
`Objective(t) = Σ(w_k for k in K_t) + readability_bonus - redundancy_penalty`

Do not optimize raw keyword count. One title covering many near-duplicate phrases is not necessarily better than a title covering several distinct, valuable concepts.

Use a weighted set-cover or constrained coverage-selection method across the candidate portfolio:
- prioritize uncovered high-value qualified concepts;
- avoid generating near-identical titles;
- preserve generation/market/fitment boundaries;
- ensure each title is independently readable;
- report terms not covered and why.

## 7. Candidate portfolio

Target at least 50 distinct valid titles per generation if the qualified evidence supports them. Suggested portfolio:
- 10 core product titles;
- 10 vehicle/generation titles;
- 10 specification long-tail titles;
- 10 construction/performance/finish titles;
- 10 manufacturer/commercial-intent titles.

This is a target, not a quota. If 50 valid titles cannot be created without repetition or unsupported claims, deliver the actual valid count and explain the limiting factor.

## 8. Competitor mapping

For every candidate that uses a competitor brand, product model, or comparative design language, require a mapping record:

| Field | Requirement |
|---|---|
| Generated title ID | Stable identifier |
| Competitor brand | Exact observed brand |
| Competitor product/model | Exact product name |
| Product URL | Verified exact product page URL |
| Source type | Official, retailer, distributor, owner/community |
| Vehicle/generation | Exact fitment claim |
| Specification | Front/rear values where published |
| Comparable attribute | Fitment, size, construction, finish, or design feature |
| Relationship | Evidence-backed comparison, not presumed equivalence |
| Usage decision | Allowed, restricted, rejected |
| Rationale | Trademark/clarity/evidence decision |

Rules:
- Never invent URLs or link to a homepage as if it were a product page.
- Never map a competitor merely because the same vehicle is mentioned.
- Do not imply the SYAC product is made by, endorsed by, affiliated with, or identical to a competitor.
- Competitor model/style wording is restricted by default and requires review before public use.
- If no reliable competitor product match exists, do not force a competitor term into the title.

## 9. Title quality score (after hard gates)

Use this as a ranking aid among titles that already passed all hard gates:

| Dimension | Weight |
|---|---:|
| Qualified core keyword coverage | 25% |
| Vehicle/generation accuracy | 20% |
| Product and specification match | 15% |
| Keyword relevance / supplied search value | 15% |
| Purchase/manufacturer intent | 10% |
| Readability and natural English | 10% |
| Competitor insight coverage (only if permitted) | 5% |

The score does not override hard gates. Keep the strategy aligned with maximum qualified coverage, while relevance, factual accuracy, and readability remain mandatory constraints.

## 10. Required title audit fields

For every title store:
- title_id, batch_id, target vehicle/generation/year/market/trim;
- title_text, title_type, product/SKU binding;
- character_count, counting_method, exact_128;
- included_keyword_ids and categories;
- uncovered keyword references or portfolio coverage effect;
- product fact references;
- fitment evidence references;
- competitor mapping references;
- each hard-gate result;
- relevance, coverage, readability, and total ranking scores;
- reviewer status, rejection reason, and revision history.

## 11. Example structures (not verified product claims)

These are structural examples only. Do not publish without verifying product and fitment facts.

- `BMW G80 M3 Custom Forged Alloy Wheels Lightweight Performance Rims`
- `BMW G80 M3 20 Inch Custom Forged Wheels for Verified Front and Rear Fitment`
- `Custom Monoblock Forged Wheels for BMW G80 M3 Performance Applications`
- `Custom Forged Wheel Manufacturer for BMW G80 M3 Fitment and Wholesale Supply`

Do not insert exact dimensions, offsets, PCD, or competitor model names in examples unless the target SKU and source evidence support them.

## 12. Final audit checklist

- [ ] All claims trace to product facts or fitment evidence.
- [ ] Target configuration is unambiguous.
- [ ] Front and rear specifications are correct.
- [ ] Every keyword is qualified and title-eligible.
- [ ] No excluded or blocked terms remain.
- [ ] No unsupported claims or competitor implications remain.
- [ ] Exact competitor product URL exists for each competitor mapping.
- [ ] English is readable and not keyword-stuffed.
- [ ] Character count is at most 128.
- [ ] Exact 128 was pursued without padding.
- [ ] Candidate is distinct from the rest of the portfolio.
- [ ] Shortfall, exclusions, and unresolved reviews are disclosed.

## 13. SYAC Alibaba title batch policy — 15 forged titles

For the current SYAC workflow, this section supersedes the generic 50-title portfolio target and any cast-title examples above:

- Produce exactly 15 distinct candidates per requested vehicle/generation batch, provided 15 can pass the hard gates. If fewer pass, provide only valid candidates and explicitly report the shortfall; never pad or invent.
- Generate forged-wheel titles only. Do not generate cast-wheel titles in this batch.
- Target a length as close to 128 characters as possible, with a strict maximum of 128. Prefer a high-quality 124–128 character range when the qualified keyword inventory supports it. Count spaces and punctuation. Record the count and counting method for every title.
- Use 'for' to connect the wheel product phrase to the vehicle make/model, e.g. 'Forged Wheels for BMW G80 M3'. Do not phrase the title as if BMW is the wheel manufacturer.
- Fix the title structure before inserting researched keyword phrases. Recommended structure: Custom [Forged Wheel Product Phrase] + [Verified Model-Code Style Reference] + for [Make Model Chassis] + [Verified Size / Finish / Construction / B2B Modifier]. Adapt order for natural English; never force every slot into every title.
- Competitor wheel model codes and OEM wheel model codes are priority keyword opportunities. When a model/code is used in a public title, pair it with 'Style' (e.g. BBS FI-R Style, 824M Style) and pass trademark/marketplace confusion review. The word Style does not automatically make use lawful or non-misleading. Do not imply genuine OEM supply, affiliation, authorization, or identical design. If uncertain, retain the code in research data but do not publish it in a candidate title.
- OEM specification research is not itself a title-keyword conclusion. OEM model codes may be considered as separate keyword entities, but OEM fitment dimensions must not be automatically copied into a title unless they describe the actual SYAC SKU.
- No title may claim fitment, dimensions, finish, forged construction, monoblock/multi-piece construction, or commercial capability unless supported by product facts and exact fitment evidence.
- Without imported Google/Alibaba tables, use publicly observed keyword seeds as research proxies only. Do not claim search-volume or Alibaba-frequency validation.

### Required title output table

| ID | Title | Characters | Structure slots used | Keyword concepts covered | Model-code Style term | Evidence / SKU dependency | Hard-gate status |
|---|---|---:|---|---|---|---|---|

Also provide a structure template separately from the 15 populated candidates so the user can later insert verified high-value platform keywords without redesigning the title architecture.

## 14. International B2B wheel-title specification slots

For wheel listings, consider this title architecture before adding finish or generic promotional language:

`[Forged Wheel Core] + for [Make Model Chassis] + [Size / Diameter] + [Width] + [PCD] + [ET / Offset] + [Model-Code Style] + [Finish / Construction / Manufacturer modifier]`

Priority guidance:
1. Core product term: Forged Wheels / Custom Forged Wheels.
2. Vehicle application: use `for` before make/model/chassis (e.g. `for BMW G80 M3`).
3. Size/diameter: use buyer-readable forms such as `19 Inch`, `20 Inch`, or `19/20 Inch Staggered` when the product supports them.
4. PCD: use exact bolt pattern such as `5x112 PCD` when verified.
5. ET/offset: use exact notation such as `ET20` or `ET25 Offset` when verified.
6. Width: include exact J width when useful and supported (e.g. `9.5J 10.5J`); distinguish front and rear if staggered.
7. Model-code Style reference: use only after trademark/consumer-confusion review; pair exact code with `Style`.
8. Finish, monoblock/multi-piece, manufacturer/custom/wholesale modifiers: include only when supported and when space remains.

The 15-title portfolio should deliberately distribute specification coverage across titles instead of forcing every dimension into every title. A candidate should include the most relevant available specs for its target buyer intent. Do not invent generic values such as 5x112 or ET20 just because they are common in a vehicle segment. For configurable offers, state ranges/options only when the listing truly supports them; never present a menu of incompatible options as one fixed SKU. Do not confuse the vehicle's OEM fitment specification with the SYAC product's actual offered specification.

A title may be near 128 characters, but the length target is subordinate to relevance, accuracy, and readability. A title with no verified SKU/configuration data can be a structural draft only and must be marked pending specification verification.


## 15. V1.4.0 — Numeric specification, competitor-first, portfolio coverage policy

This section supersedes conflicting title-order, placeholder, and competitor-coverage guidance above for SYAC title batches.

### 15.1 Title architecture: competitor model first

For competitor-style search intent, use this order:

`[Exact Competitor Model] Style + Custom Forged Wheels for [Make Model Chassis] + [numeric diameter] + [numeric width] + [PCD] + [ET] + [other qualified terms]`

Examples are structural only:
- `1000M Style Custom Forged Wheels for BMW M4 G82 20/21 Inch 9.5J 10.5J 5x112 ET20...`
- `VS-5RS Style Custom Forged Wheels for BMW M4 F82 19 Inch 9.5J 10.5J 5x120 ET22...`

For titles without a competitor style target, begin with the strongest high-intent product/vehicle phrase. Do not force a competitor code into every title.

### 15.2 Numeric parameters, not placeholders

- Prohibited as parameter substitutes: `Custom Size`, `Custom Width`, `Custom ET`, `Custom PCD`, and equivalent generic placeholders.
- Use concrete numeric values drawn from verified OEM/aftermarket/owner fitment evidence, recurring public examples, or supplied keyword exports.
- The parameter selection report must state the evidence class, source count, exact sources, vehicle/generation/market/trim, axle, and whether the value is a fixed fitment, an example, or a research proxy.
- Prefer combinations repeated in relevant evidence over isolated one-off values, but do not call them search-volume popular without keyword metrics.
- Preserve exact front/rear pairings. If a title compresses a staggered setup, use a clear format such as `19x9.5 20x10.5` and ensure the axle order is known.
- A numeric parameter in a title is a searchable reference configuration. It must not be presented as universally compatible with every trim or vehicle.

### 15.3 Full customization capability

SYAC may customize all wheel parameters on request, subject to engineering feasibility and final vehicle clearance review. This includes diameter, width, offset/ET, PCD, center bore, profile/concavity, construction details, and finish.

Therefore:
- Do not constrain SYAC's product capability to OEM or competitor fitment tables.
- Do not replace concrete numeric search terms with generic customization placeholders.
- Explain that other specifications are customizable in the product description or listing attributes; the title should use selected high-intent numeric examples.
- Never imply every possible combination is already manufactured, stocked, or universally vehicle-compatible.

### 15.4 Competitor model coverage is mandatory

Create a competitor coverage ledger before title drafting. Every relevant, title-eligible competitor model must be used in at least one title, with the model code + `Style` at the beginning of that title. Each mapping must contain an exact verified product URL.

The 15-title target remains preferred. If there are more title-eligible competitor models than can be represented naturally in 15 titles:
1. Group multiple model references in one title only if readable and not misleading; otherwise
2. Expand beyond 15 and explain that mandatory competitor coverage takes precedence over the preferred count.

Never silently omit an eligible competitor model. Report blocked, pending, and excluded models separately with reasons. OEM model codes must be tracked separately from competitor product models.

### 15.5 Portfolio-level keyword optimization

Optimize all titles as one portfolio:
1. Guarantee coverage of every eligible competitor model.
2. Cover the strongest high-intent core terms.
3. Maximize coverage of researched numeric specifications (diameter, width, PCD, ET, center bore) and exact compound combinations.
4. Cover vehicle/chassis/body/trim variants without cross-generation errors.
5. Distribute construction, finish, custom, manufacturer, supplier, and wholesale terms.
6. Use remaining characters for additional qualified terms, not repetition or filler.

Use weighted set cover or an equivalent transparent selection method. Report:
- title-level keyword coverage;
- portfolio-level unique keyword coverage;
- competitor-model coverage;
- specification-value coverage by dimension;
- repeated terms and why repetition is justified;
- high-priority uncovered terms and reasons.

### 15.6 Mandatory parameter evidence labels

Use one of:
- `PLATFORM_METRIC`: value/phrase directly present in imported Alibaba or Google keyword data; preserve which platform.
- `REPEATED_COMPETITOR_SPEC`: repeated in multiple relevant competitor product records.
- `OWNER_CASE`: one or more documented owner installations; case-level only.
- `OEM_REFERENCE`: original equipment specification, not automatically an aftermarket recommendation.
- `PUBLIC_MARKETPLACE_PROXY`: observed in public marketplace titles/suggestions; not a measured search metric.
- `CALCULATED`: derived with formula and input evidence.
- `UNVERIFIED`: not eligible for a factual title claim.

A numeric value may be used as a reference search term only if its evidence label and scope are retained. Do not mix values from unrelated chassis, axles, markets, or trims.
