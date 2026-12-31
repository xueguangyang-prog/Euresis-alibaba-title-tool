# Fitment Data Standard

## Required row schema
| Field | Requirement |
|---|---|
| Brand / model | Exact manufacturer and model |
| Chassis / generation | Exact chassis code; never infer from model name alone |
| Model years / trim | State year range and exact trim when known |
| Front wheel | Diameter × width, ET |
| Rear wheel | Diameter × width, ET; or explicitly Square |
| PCD | Exact bolt pattern; center-lock is a separate interface |
| CB | Exact center bore in mm |
| Tire | Front/rear tire size and source; omit if unsupported |
| Layout | Square or Staggered |
| Brake notes | Caliper/package clearance constraints |
| Source URL | Direct evidence URL, not a search-result label |
| Source type | OEM document, manufacturer catalog, specialist fitment guide, documented build, etc. |
| Last checked | ISO date (YYYY-MM-DD) |
| Status | OEM Reference / Market Reference / Engineering Verified / Pending Verification |

## Status definitions
- **OEM Reference:** OEM/factory documentation for the exact vehicle variant. It describes factory fitment, not necessarily an aftermarket recommendation.
- **Market Reference:** a documented aftermarket setup or specialist fitment listing. It is an observed market setup, not a universal guarantee.
- **Engineering Verified:** user's engineering team has approved the exact wheel/vehicle/brake/tire configuration with documented clearance checks.
- **Pending Verification:** incomplete source, variant ambiguity, conflicting data, missing source URL, or outstanding engineering review.

## Evidence hierarchy
1. OEM owner/technical documentation, official parts catalog or official wheel specification
2. Wheel/vehicle manufacturer technical documentation
3. Recognized third-party testing/registration documentation
4. Specialist fitment databases with exact chassis and configuration
5. Documented owner/build records with full wheel and vehicle details
6. Forum/social content (lead only; corroborate before use)

## Engineering review checklist
- Vehicle generation, year, trim and market
- Brake package and caliper envelope
- Hub interface, PCD and center bore
- Stud/bolt thread and seat type
- Wheel diameter, barrel profile and spoke clearance
- Width, offset and inner/outer clearance
- Suspension, ride height and steering lock
- Tire size, section width and rolling diameter
- Load requirement and intended use
- Hub-centric fit and fastener engagement
- Final drawing / sample / test approval record

## Publication rules
- A range is not a single approved specification. State the source's range accurately or select a specific configuration only after engineering review.
- Do not mix values from different trims, years or chassis.
- Do not infer CB from PCD.
- Do not copy one brand's PCD/CB to another.
- Distinguish OEM dimensions from aftermarket recommendations.
- Center-lock Porsche applications must be described by their correct center-lock interface, not as 5×130.
- Missing source URL means Pending Verification for customer-facing use.
- Never publish Pending Verification as “recommended fitment”.

## Current working evidence notes
The following are research leads carried forward from earlier research. Because the exact direct source URLs and full source records are not embedded in this repository snapshot, treat these notes as **Pending Verification** until the operator reopens the source, records the URL and checks exact vehicle scope.

### Audi leads
- RS5 B9 aftermarket guide lead: 20-inch square examples around 20×9.5–10J, ET14–27 with 275/30R20; 19-inch square example 19×9.5J ET23. These are not a universal recommendation.
- RS5 B8 lead: 19×10J ET31 example; verify exact variant and source.
- Common hub-interface leads: RS3 8V/8Y and TT RS 8S have been reported with 5×112 and 57.1 mm CB; RS4 B9, RS5 and RS6/RS7 C8 have been reported with 5×112 and 66.5 mm CB. Verify each chassis/market.
- RS e-tron GT has a different interface lead (5×130 / 71.6 mm) and must be separately checked.

### BMW M leads
- G80 M3 / G82 M4 lead: 5×112, approximately 66.6 mm CB; aftermarket staggered examples include 19×10 ET12–15 front and 20×10.5–11 ET12–15 rear. Verify exact wheel/tire/brake configuration.
- F80 M3 / F82-F83 M4 lead: 5×120, approximately 72.6 mm CB; aftermarket staggered example 19×9.5 ET19–22 front / 19×10.5 ET35–38 rear.
- G87 M2 lead: 5×112 / approximately 66.6 mm CB; examples around 19×10 ET14 front / 20×11 ET13 rear.
- F87 M2 lead: 5×120 / approximately 72.6 mm CB; examples around 19×9.5 ET23–25 front / 19×10.5 ET40–42 rear.
- F90 M5 lead: 5×112 / approximately 66.6 mm CB; example 20×10 ET22 front / 20×11 ET24 rear.
- Do not generalize PCD/CB across all BMW M generations.

### Mercedes-AMG leads
- C63/C63 S W205 OEM document lead: 19×8.5J ET38 front / 19×9.5J ET56 rear; 5×112. CB reported around 66.6 mm; verify source and exact brake/variant restrictions.
- AMG GT C190 documented aftermarket build leads include mixed 19/20-inch front and 20/21-inch rear configurations with materially different offsets. Do not collapse these into one generic setup.
- AMG GT C190 interface lead: 5×112 / approximately 66.6 mm CB; verify by model year and trim.

### Porsche leads
- 911 991 Carrera S lead: 20×9 ET42 front / 20×11 ET58 rear; 5×130 / 71.6 mm CB; confirm trim and fastener seat.
- 911 992 lead: 5×130 / 71.6 mm CB, but wheel size/ET ranges vary by trim and axle; verify exact variant.
- 718 Cayman 982 lead: factory 20×8.5 ET57–61 front / 20×10–11 ET45–50 rear, submodel dependent.
- Panamera 971 lead: factory 21×9.5 ET71 front / 21×11.5 ET69 rear; aftermarket examples differ.
- Porsche center-lock cars must not be represented as 5×130 five-lug applications.

## Required next research action
For each lead selected for publication, open the original source and record: direct URL, page/section, date accessed, exact vehicle scope, whether the setup is OEM or aftermarket, and any brake/tire conditions. Until then, retain Pending Verification.
