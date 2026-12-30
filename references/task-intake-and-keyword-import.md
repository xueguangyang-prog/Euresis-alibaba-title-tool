# Task Intake and Keyword Import

## 1. First-turn intake behavior

For every new vehicle-specific Alibaba wheel-title task:

1. Resolve the vehicle make, model, and chassis/generation from the current request and available conversation context.
2. If make/model/generation are missing, ask one concise question. Minimum useful input: BMW M4 G82, BMW M4 F82, or Porsche 911 992.
3. If a vehicle is already known, do not ask the user to repeat it. Confirm the resolved scope briefly.
4. Check whether relevant keyword files are already attached. If yes, inspect them automatically.
5. If no relevant file is attached, invite the user once to upload an optional keyword export. State that XLSX, XLS, CSV, and TXT are accepted and that research can continue without a file.
6. Do not wait for an optional file when the user has provided enough vehicle information to begin research. Proceed with public research proxies and clearly label their limitations.

### Recommended concise prompt

When vehicle is known but no keyword file is attached:

> 研究车型已确定为 **[Make Model Generation]**。如果有 Alibaba 国际站或 Google Keyword Planner 关键词导出表，可以直接上传（XLSX、XLS、CSV、TXT 均可；也支持一个 Excel 内分工作表）。没有文件也可以继续，我会使用公开可验证的关键词样本开展研究，但不会虚构平台搜索量。现在开始研究。

When vehicle is missing:

> 请先告诉我目标车型，例如 **BMW M4 G82** 或 **BMW M4 F82**。如果有 Alibaba 或 Google 关键词表，也可以同时上传；没有文件不影响开始研究。

Do not repeat the prompt on every turn. Once the user declines or says no file is available, proceed.

## 2. Supported file types and layouts

Accept XLSX, XLS, CSV, and TXT.

Supported layouts:
- separate Google and Alibaba exports;
- multiple export files for the same platform;
- one workbook with separate Google and Alibaba sheets;
- one mixed sheet, provided source platform can be identified per row or column;
- manually assembled keyword tables.

Do not require a fixed filename, sheet name, header spelling, column order, or export template.

## 3. File inspection and parsing

For each import:
- Record filename, file type, import timestamp, source platform if known, and import-batch ID.
- For workbooks, inspect all accessible sheets and identify likely header rows. Do not assume the first sheet or first row is the data.
- Record sheet name, original row number, original column names, row count, and parse status.
- For CSV/TXT, detect or test common encodings and delimiters. If parsing is uncertain, preserve the source and ask for clarification rather than silently corrupting text.
- Preserve raw text exactly, including case, punctuation, units, and spelling.
- Retain all original metric values and units. Do not convert, round, impute, or overwrite source values in the raw layer.
- If formulas are present, use cached/displayed values when available and retain the fact that the source cell was formula-derived. If no usable cached value exists, mark the metric unavailable; do not execute untrusted macros or scripts.
- Identify blank keyword rows, duplicate rows, malformed rows, repeated headers, unexpected data types, and invalid metric cells. Keep an import-error log with row number and reason.

## 4. Canonical field mapping

Map columns by meaning, not by position. Common aliases include:

| Canonical field | Google examples | Alibaba examples |
|---|---|---|
| keyword_raw | Keyword, Search term, Query | Keyword, Search term |
| search_volume | Avg. monthly searches, Search volume | Do not map unless explicitly provided as that metric |
| competition | Competition | Supplier competition, Competition |
| competition_index | Competition index | Do not infer |
| cpc | Top of page bid, CPC | Do not infer |
| search_frequency | Do not infer | Search frequency |
| search_trend | Do not infer | Search trend |
| country_market | Country, Location, Market | Country, Market |
| language | Language | Language |
| category | Keyword category | Category |
| source_date | Date, Period, Export date | Date, Period, Export date |

Rules:
- Keep platform-specific metrics in separate fields and source-specific records.
- Never map a generic column named Competition to a more specific index unless the export definition confirms it.
- Never treat Google search volume as Alibaba search frequency or vice versa.
- Keep currency and units with CPC and other monetary values.
- Preserve source-provided date ranges and geographic/language filters.
- Unknown columns remain in raw storage and are listed as unmapped columns.

## 5. Data model and provenance

Every imported raw row must retain at least:
- import_batch_id;
- source_platform (Google / Alibaba / User supplied / Unknown);
- source_filename;
- source_sheet;
- source_row_number;
- keyword_raw;
- original_columns_and_values;
- imported_at;
- parse_status and parse_errors.

The canonical analysis record may additionally include:
- keyword_normalized;
- canonical_keyword_id;
- language;
- market;
- search intent/category;
- vehicle/generation relation;
- relevance score and status;
- research_eligible and title_eligible;
- normalization rule and synonym relationship;
- reviewer decision and reason code.

A canonical term may link to multiple raw rows. Do not delete or collapse the raw rows during deduplication.

## 6. Validation and quality controls

Check:
- empty or whitespace-only keyword;
- duplicate header rows embedded in data;
- duplicated raw rows;
- invalid numeric metrics or mixed text/numeric cells;
- currency ambiguity for CPC;
- mixed country, market, or language scope;
- date range mismatch between exports;
- inconsistent size notation or unit;
- Google and Alibaba rows accidentally mixed;
- impossible or suspicious values that require review.

Validation must not silently rewrite values. Store the original value, parsed value (if valid), validation status, and reason.

If a file cannot be parsed, report the filename, sheet (if applicable), failure reason, and exact corrective action needed. Continue with other valid files where possible.

## 7. Keyword processing sequence

1. Preserve raw import.
2. Parse and map columns.
3. Validate data types and scope.
4. Normalize keyword variants in a separate analysis field.
5. Deduplicate canonical terms while retaining raw-row links.
6. Classify wheel relevance, search intent, vehicle/generation, fitment/specification, competitor/OEM code, and commercial intent.
7. Score relevance and assign status/reason code.
8. Separate research eligibility from title eligibility.
9. Build Google/Alibaba overlap and platform-specific metric reports.
10. Run portfolio-level title coverage and competitor-model coverage.

Never let high search metrics override irrelevance, wrong generation, unsupported fitment, or trademark/policy restrictions.

## 8. Missing-file fallback

If no platform export is supplied:
- continue research using public search suggestions, public marketplace listings, indexed product titles, competitor product pages, and other accessible sources;
- label each term as Publicly observed keyword seed or Research proxy;
- record URL, date, query/context, source type, and sample limitations;
- do not invent Google search volume, Alibaba search frequency, CPC, competition, demand, or popularity;
- do not present the count of public observations as search volume or platform demand;
- state clearly in the report that no platform keyword export was supplied.

## 9. Late-arriving files and iterative updates

If the user uploads files after initial research:
- attach them to the existing task and retain the original vehicle scope;
- do not discard or overwrite earlier research;
- rerun parsing, qualification, keyword scoring, and weighted portfolio coverage;
- revise title candidates only where the new data changes priority or eligibility;
- preserve prior title versions and provide a concise change log;
- do not restart the entire research task unless explicitly requested.

## 10. Required import report

Provide a concise import-validation summary:

| Metric | Required value |
|---|---|
| Files received | Count and filenames |
| Sheets/tables inspected | Count and names |
| Source platform | Google / Alibaba / mixed / unknown |
| Raw rows | Count |
| Valid keyword rows | Count |
| Blank/malformed rows | Count and reason |
| Duplicate raw rows | Count |
| Unique canonical terms | Count |
| Mapped metric columns | Field-to-column mapping |
| Unmapped columns | Names |
| Missing metrics | Count; no imputation |
| Market/language/date scope | As supplied or unknown |
| Parse warnings | Explicit list |

Do not claim a file was imported unless it was actually accessible and parsed. Do not claim all sheets were inspected if the file reader exposed only a subset.
