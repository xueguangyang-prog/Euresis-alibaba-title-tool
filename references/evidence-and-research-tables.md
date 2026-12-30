# Evidence Collection and Research Tables

## 1. Evidence hierarchy

Prefer sources in this order, while considering whether each source is specific to the exact vehicle configuration:

1. Vehicle manufacturer documentation and official technical data.
2. Wheel-Size API responses for the exact configuration, within actual API coverage.
3. Wheel manufacturer official product and fitment pages.
4. Reputable authorized retailers/distributors with explicit specifications.
5. Documented owner installation records with clear vehicle and wheel details.
6. Forums and community discussions (supporting evidence only; case-level).
7. Search snippets or aggregators (discovery leads only, not final proof).

A source may be authoritative for one fact but not another. For example, a wheel manufacturer's page can establish its product dimensions, but not necessarily OEM status for a vehicle.

## 2. Source record schema

| Field | Meaning |
|---|---|
| source_id | Stable source identifier |
| source_name | Publisher, API, or organization |
| source_type | OEM, API, manufacturer, retailer, owner, forum, etc. |
| source_url | Exact URL or API endpoint reference where safe |
| retrieved_at | Retrieval timestamp |
| published_at | Publication/update date if available |
| target_vehicle | Make/model/generation |
| target_configuration | Year/market/trim/modification |
| evidence_subject | Fitment, product, keyword, competitor, etc. |
| evidence_excerpt | Short factual excerpt or extracted structured field |
| extracted_fields | Structured values and units |
| confidence | High / medium / low with rationale |
| limitations | Missing context, access limits, or ambiguity |

Do not expose API secrets or credentials in reports, source URLs, screenshots, or logs.

## 3. Vehicle fitment research table

| Field | Rule |
|---|---|
| Make / Model / Generation | Preserve exact naming and chassis code |
| Model year | Store individual year or exact range with source |
| Market | US, Canada, or other explicit market |
| Trim / Modification | Preserve exact API/source designation |
| LCI state | Pre-LCI / LCI only when verified |
| Fitment class | OEM / OEM Optional / Aftermarket / Owner Actual / Calculated |
| Axle | Front or Rear |
| Diameter / Width | Store numeric values and original source notation |
| Offset | Preserve ET and unit convention |
| PCD / Bolt pattern | Store exact pattern |
| Center bore | Store exact value and unit |
| Tire size | Preserve front/rear independently |
| Other fields | Load rating, bolt size, torque, backspacing, etc. only when sourced or calculated with formula |
| Source | Source ID and exact URL/endpoint |
| Status | Verified / Conditional / Conflicting / Unverified |

Do not treat a fitment from one trim, market, or year as applicable to another without evidence.

## 4. Competitor discovery and comparison table

| Field | Required interpretation |
|---|---|
| Competitor brand | Exact brand spelling |
| Product/model | Exact marketed product name |
| Official product URL | Exact product page, if available |
| Retailer URL | Separate from official URL |
| Vehicle claim | Exact configuration stated by source |
| Front fitment | Exact dimensions |
| Rear fitment | Exact dimensions |
| Construction | Forged/cast and monoblock/multi-piece only if stated |
| Finish | Exact finish/color naming |
| Market | Where the fitment/product is offered |
| Evidence class | Official / retailer / owner / community |
| Retrieved date | Date checked |
| Confidence | Rationale-based, not a popularity claim |

Competitor popularity requires a defined sample, time window, and measurable evidence. Do not use search-result count as a popularity score. If owner installations are counted, deduplicate cases and state collection scope.

## 5. Keyword import schemas

### Google Keywords file

Required:
- `Keyword`

Optional fields, depending on the user's export:
- `Search Volume`
- `Competition`
- `Competition Index`
- `CPC`
- `Country`
- `Language`
- `Source`
- `Date`

### Alibaba Keywords file

Required:
- `Keyword`

Optional fields, depending on the user's export:
- `Search Frequency`
- `Supplier Competition`
- `Search Trend`
- `Category`
- `Country`
- `Source`
- `Date`

Allow column mapping. Missing optional values remain null. Do not invent or estimate missing metrics.

## 6. Keyword evidence tree

Every qualified keyword should be traceable through this tree:

```text
Canonical keyword
├── Raw keyword variants
├── Platform sources
│   ├── Google import batch / row / supplied metrics
│   └── Alibaba import batch / row / supplied metrics
├── Semantic classification
│   ├── Product category
│   ├── Search intent
│   └── Related concepts / synonyms
├── Vehicle association
│   ├── Make / model / generation
│   ├── Year / market / trim
│   └── Fitment relation (if applicable)
├── Product fact support
├── Competitor evidence (if applicable)
└── Decision
    ├── Score
    ├── Status
    ├── Research eligibility
    ├── Title eligibility
    └── Reason code / reviewer / timestamp
```

## 7. Required operational tables

Use tables in reports and execution summaries:

1. Scope and assumptions.
2. Vehicle configuration coverage.
3. Fitment by class and axle.
4. Source register and evidence quality.
5. Competitor products and exact URLs.
6. Keyword import validation.
7. Keyword qualification and exclusion reasons.
8. Keyword coverage by category and generation.
9. Title candidates and character counts.
10. Competitor-to-title mapping.
11. Uncovered keywords and reasons.
12. Data quality issues and unresolved questions.

## 8. Evidence language

Use precise labels:
- **Verified:** directly supported by an authoritative/configuration-specific source.
- **Corroborated:** supported by multiple independent sources.
- **Conditional:** true only under explicit conditions.
- **Owner-reported:** individual installation report; not universal fitment.
- **Calculated:** derived using a stated formula and input values.
- **Inferred:** plausible interpretation, not direct source fact.
- **Unverified:** insufficient evidence.
- **Not found in reviewed sources:** research did not locate evidence; not proof of nonexistence.

Never turn "not found" into "does not exist."

## 9. Mandatory competitor and per-generation vehicle tables

### Competitor products and finishes

The competitor research deliverable must include one row per exact product/model and these fields:

| Brand | Exact model/code | Product URL | Vehicle/generation claim | Front fitment | Rear fitment | Construction | Observed color(s) | Exact finish/surface treatment | Evidence type | Observation sample/date | Confidence / caveat |
|---|---|---|---|---|---|---|---|---|---|---|---|

Use the exact manufacturer/product-page URL whenever available; retailer links must be separately identified. Record color and surface treatment as distinct fields (for example, Satin Black color vs Brushed / Clear Coat treatment) when the source distinguishes them. Do not invent finish names. Only call a color popular when a defined sample demonstrates repetition; otherwise use observed color(s) and disclose the sample size/scope. Search result counts are not popularity evidence.

### Vehicle research, one table per chassis/generation

Do not provide only a combined multi-generation summary. Create a separate table for each chassis/generation, with at least:

| Make | Model | Chassis / generation | Body style | Model years | Market | Trim / variant | OEM wheel model/code | Front OEM wheel specification | Rear OEM wheel specification | Fitment class | Source URL | Verification note |
|---|---|---|---|---|---|---|---|---|---|---|---|

Create separate rows for distinct OEM wheel models/codes and distinct front/rear combinations. Keep OEM Optional, aftermarket, owner-installed, and calculated fitment in separate tables or clearly separated sections. Do not merge body styles or generations (e.g. G80 Sedan and G81 Touring).

OEM wheel specifications are a factual vehicle research output. They must not be presented as the title keyword strategy or as a recommendation to place those dimensions in a SYAC listing title. OEM model codes can still be stored as independent keyword entities.


## 10. Numeric parameter pattern evidence for title selection

When selecting concrete numeric values for titles, maintain a separate parameter-pattern table. One row represents one exact configuration or parameter phrase.

| Field | Required content |
|---|---|
| parameter_pattern_id | Stable ID |
| target vehicle | Make/model/chassis/body |
| model year / market / trim | Exact scope where available |
| axle pairing | Front and rear kept separate |
| diameter | Exact numeric value |
| width | Exact J value |
| PCD | Exact bolt pattern |
| ET/offset | Exact value and sign convention |
| center bore | Exact value when sourced |
| fitment class | OEM / OEM Optional / Aftermarket / Owner Actual / Calculated |
| source count | Number of independent supporting records |
| source URLs | Exact URLs for every supporting record |
| evidence label | PLATFORM_METRIC / REPEATED_COMPETITOR_SPEC / OWNER_CASE / OEM_REFERENCE / PUBLIC_MARKETPLACE_PROXY / CALCULATED / UNVERIFIED |
| observed frequency | Count within the reviewed sample only |
| platform metric | Exact supplied metric and platform, otherwise null |
| title use | eligible / conditional / research-only / excluded |
| caveat | Compatibility, market, trim, axle, or sample limitation |

Do not describe an observed pattern as a popular search term unless actual keyword-platform metrics support that description. Use phrases such as `repeated in 4 of 9 reviewed competitor listings` when that is what the evidence establishes.

## 11. Competitor model coverage ledger

| Field | Required content |
|---|---|
| competitor_id | Stable ID |
| brand | Exact competitor brand |
| model_code | Exact marketed model |
| exact_product_url | Verified product URL |
| target vehicle/generation | Exact claim or research association |
| evidence class | Official / retailer / owner / community |
| title eligibility | eligible / conditional / pending / blocked |
| style phrase | Exact `[model] Style` form |
| title_id | At least one title ID if eligible |
| exclusion reason | Required when not represented |
| trademark/policy review | Decision and rationale |

Coverage must be calculated as eligible competitor models represented in at least one title divided by all eligible competitor models. Pending/blocked models are reported separately, never silently removed from the denominator without explanation.


## 12. V1.5.0 — Flexible keyword-file intake and import validation

The intake layer accepts XLSX, XLS, CSV, and TXT. It must support separate Google and Alibaba exports, multiple files per platform, and combined workbooks with separate or mixed sheets. Do not assume filenames, sheet names, header names, row order, or fixed column positions.

For each source file, preserve filename, file type, import batch, platform, sheet, original row number, raw keyword, all original columns/values, import date, parse status, and errors. Inspect accessible sheets and identify header rows; report any sheets or rows that could not be inspected.

Map fields semantically. Keep Google search volume/CPC/competition distinct from Alibaba search frequency/search trend/supplier competition. Never coerce generic Competition into Competition Index without evidence, mix platform metrics, or impute missing values. Keep currencies, units, market, language, and date ranges.

Perform validation for blank terms, repeated headers, duplicate rows, invalid metrics, mixed market/language scopes, encoding/delimiter problems, and malformed data. Preserve the raw value and log any parsed value and validation decision. Deduplicate only the canonical analysis layer; raw rows remain intact and traceable.

When no export is supplied, continue with public research proxies and state explicitly that no platform export was provided. When a file arrives later, merge it into the existing task and rerun qualification, coverage, and title audit without discarding prior evidence.
