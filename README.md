# Euresis Alibaba Title Tool

A specialist Agent Skill for evidence-based Alibaba International wheel-title research and generation.

## Skill

The main entry point is [`SKILL.md`](./SKILL.md).

Supporting specifications:
- [Keyword quality and filtering](./references/keyword-quality-and-filtering.md)
- [Title generation and audit](./references/title-generation-and-audit.md)
- [Evidence collection and research tables](./references/evidence-and-research-tables.md)

## What it does

1. Establishes product facts and vehicle scope.
2. Builds a configuration-specific vehicle and wheel-fitment evidence tree.
3. Discovers competitors and records exact product-page URLs.
4. Imports Google and Alibaba keyword spreadsheets independently.
5. Cleans, deduplicates, scores, and excludes irrelevant or risky keywords.
6. Builds traceable keyword coverage matrices.
7. Generates and audits Alibaba title candidates under the 128-character limit.

## Important operating rules

- Google and Alibaba keyword metrics are manual-import only.
- Never invent search metrics, fitment data, competitor products, URLs, or performance results.
- Keep OEM, OEM Optional, Aftermarket, Owner Actual Fitment, and calculated fitment separate.
- Exactly 128 characters is the title objective when supported wording permits; never pad with irrelevant or false terms.
- Target 50 distinct valid candidates per generation only when evidence and qualified keywords support them.
- A live listing title must match a real SKU and its verified product/fitment facts.

## Initial acceptance fixture

BMW G80 M3: Base, Competition, Competition xDrive, and CS versions where confirmed by source; US and Canada; Pre-LCI and LCI. Verify every year/market/trim combination rather than assuming universal availability.

## Version

Skill specification: **1.2.0**
