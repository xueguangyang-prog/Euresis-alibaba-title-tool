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
