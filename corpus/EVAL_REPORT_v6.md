# EVAL REPORT v6 — Phase 1 corpus evaluation

Produced 2026-12-15 by `scripts/corpus-eval.ts`.

**This report presents evidence. It does not reach a verdict.** The six exit criteria in
`MASTER_PLAN.md` are the owner's to rule on, and section 5 below lays out what the numbers
show against each without declaring pass or fail.

## Run parameters

| | |
|---|---|
| Model | `claude-sonnet-5` (from `EXTRACTION_MODEL`; nothing in code selects a model) |
| Pricing | Batch API, 50% of list. Rates verified 2026-08-29 at platform.claude.com/docs/en/about-claude/pricing |
| Extraction batches | msgbatch_01J2w7cCroFbkjNhCgC4uKWy |
| Sweeper batches | msgbatch_01HuV2Xv3XeCag99s1ojDcLd |
| Random-sample seed | **20260829** — recorded so the samples below are reproducible and provably not hand-picked |
| Documents | 17 (13 readable, 4 unreadable, 0 failed) |
| Readable pages | 2,024 |
| **Total cost** | **$39.23** |

## 1. Summary table — every document

Duplicate rate is duplicates removed as a share of rows the model returned. Review-flag rate
is the share of final rows the pipeline itself marked as needing human attention.

| Document | Status | Pages | Rows | Dup rate | Dropped (invented) | Review flags | Trunc / lost chunks | Unresolved before → after | Cost |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `0020153254COHEN__Attachment-1-Statement-of` | ok | 13 | 43 | 7.1% | 3 (0) | 32.6% | 0 / **0** | 1 → **2** | $0.17 |
| `1240LT26Q0172__3-Combined-SpecsCBPEWI20260` | ok | 74 | 289 | 38.1% | 2 (2) | 91.7% | 6 / **6** | 16 → **2** | $1.19 |
| `15F06726R0000194__RFP-15F06726R0000194-Tie` | ok | 75 | 399 | 25.1% | 1 (0) | 55.9% | 3 / **3** | 53 → **0** | $1.78 |
| `1616-26__RFP1620000348` | ok | 104 | 359 | 21.7% | 3 (2) | 49.6% | 2 / **2** | 49 → **2** | $1.58 |
| `19C02026Q0027__Solicitation-19C02026Q0027` | ok | 81 | 345 | 21.3% | 11 (10) | 49.3% | 4 / **4** | 50 → **5** | $1.93 |
| `36C26026Q0939__SF-1449-36C26026Q0939-Stora` | **UNREADABLE** | 39 | — | — | — | — | — | — | $0.00 |
| `36C26126Q1034__36C26126Q1034-Brand-Name-VA` | ok | 73 | 202 | 36.0% | 2 (2) | 45.0% | 0 / **0** | 81 → **1** | $1.37 |
| `47QMCA26Q0098__RFQ47QMCA26Q0098-SF18` | **UNREADABLE** | 8 | — | — | — | — | — | — | $0.00 |
| `70CDCR26R00000026__Attachment-01-Turnkey-F` | ok | 152 | 1313 | 41.5% | 8 (4) | 68.3% | 13 / **13** | 188 → **8** | $5.61 |
| `75N98026Q00962__RFQ-75N98026Q00962` | ok | 39 | 159 | 17.5% | 4 (2) | 48.4% | 0 / **0** | 42 → **1** | $1.12 |
| `80JSC026MEDEVAC5Q__RFP-Solicitation-80JSC0` | ok | 23 | 121 | 20.2% | 5 (3) | 43.0% | 1 / **1** | 13 → **1** | $0.58 |
| `PANMCC26P0000048766__Combined-Synopsis` | **UNREADABLE** | 33 | — | — | — | — | — | — | $0.00 |
| `W15P7T-26-R-A006__Solicitation-Amendment-0` | ok | 342 | 978 | 29.3% | 22 (9) | 55.8% | 5 / **5** | 209 → **11** | $6.06 |
| `W31P4Q26RA002__W31P4Q-26-R-A002-Solicitati` | **UNREADABLE** | 144 | — | — | — | — | — | — | $0.00 |
| `W911SG27BA002__Solicitation-Amendment-W911` | ok | 157 | 774 | 36.6% | 16 (8) | 44.4% | 3 / **3** | 118 → **7** | $3.44 |
| `W912P726RA022__W912P726RA002-San-Rafael-So` | ok | 645 | 1560 | 19.4% | 40 (32) | 50.1% | 13 / **13** | 204 → **18** | $7.83 |
| `W912P825BA029__Solicitation-W912P825BA029-` | ok | 246 | 1339 | 43.2% | 17 (16) | 51.9% | 8 / **8** | 214 → **7** | $6.57 |

**Totals across readable documents:** 7,881 rows · 90 rows dropped as unlocatable · 79 rows the sweeper recovered that the first pass missed · unresolved 1238 → 65.

## 2. The unreadable documents

These are in the corpus on purpose. v1 does not OCR (DECISIONS.md D-004), so the correct
behaviour is to declare them unreadable and charge nothing — not to return a thin matrix.
They were **not skipped**: each was ingested, measured, and classified.

| Document | Pages | Low-text pages | Chars/page | What the user would be told |
|---|---:|---:|---:|---|
| `36C26026Q0939__SF-1449-36C26026Q0939-Sto` | 39 | 39 | 0 | This PDF appears to be scanned images rather than text: 39 of 39 pages carry almost no ext |
| `47QMCA26Q0098__RFQ47QMCA26Q0098-SF18` | 8 | 0 | 2387 | This PDF's text is garbled: 7 of the 8 pages with text come out as characters that are not |
| `PANMCC26P0000048766__Combined-Synopsis` | 33 | 33 | 0 | This PDF appears to be scanned images rather than text: 33 of 33 pages carry almost no ext |
| `W31P4Q26RA002__W31P4Q-26-R-A002-Solicita` | 144 | 143 | 21 | This PDF appears to be scanned images rather than text: 143 of 144 pages carry almost no e |

## 3. THE AUDIT PACKET

Everything needed for the hand audit in EXTRACTION_PROMPT_SPEC §7, without asking anyone.

**How to read a source page.** From the repo root:

```bash
node scripts/extract.ts <corpus-path> --page <N>
```

That prints the exact text the pipeline saw on that page — no model call, no cost.

**The two full-read pages are deliberately not chosen here.** Criterion 1 asks whether the
pipeline misses what a careful reader catches. If this report picked the pages, the sample
would be steerable and the check worthless. **Pick any two pages per document yourself.**

### 0020153254COHEN__Attachment-1-Statement-of-Work-RFI

Path: `corpus/0020153254COHEN__Attachment-1-Statement-of-Work-RFI.pdf`

**13 pages · 43 rows · unresolved 2 · cost $0.17**
Rows dropped because their quote could not be found in the document: **0**.

#### 10 rows drawn at random (seed 20260829)

Check: is the quote word-for-word in the document, is the page right, is the section right
or honestly blank, and does the plain-English line say what the quote says?

| # | Page | Section | Verb | Flag | Quote (verbatim, as extracted) |
|---:|---:|---|---|---|---|
| 1 | 4 | SOW 4 | shall | **review** | The Contractor shall complete the following tasks as required to comply with this SOW. |
| 2 | 5 | SOW 4.1 | must | **review** | • Compliance with MIL-STD-188-110D and MIL-STD-188-141D • Interoperability with the existing COTHEN High Frequency Cellular Network, including compatibility with Collins Aerospace software and protocols currently in use • All othe |
| 3 | 5 | SOW 4.2 | shall | high | The Contractor shall test and functionally certify all equipment prior to delivery to ensure compliance and specifications. |
| 4 | 5 | SOW 5 | declaration | high | The following details deliverables that are to be provided under this Task Order. |
| 5 | 9 | SOW 10.4 | must | **review** | Any such proposed changes must be brought to the immediate attention of the CO for action. |
| 6 | 9 | SOW 10.5 | conditional | high | If the Contractor is unable to comply with the requirement to use IPP for submitting invoices for payment, the Contractor must submit a waiver request in writing to the Contracting Officer. |
| 7 | 9 | SOW 10.5 | imperative | high | Please ensure the following are included in all invoices: • Purchase Order number • Description of services provided for a specified time period. • Unit price and total amount of each item. • Discount terms • Company name, telepho |
| 8 | 12 | SOW Addendum B | shall | high | Compliance with the HLS EA shall be derived from and aligned through the CBP EA. |
| 9 | 12 | SOW Addendum B | shall | high | All EA related component acquisitions shall be IPv6 compliant, as defined in the USGv6 Profile (NIST Special Publication 500-267) and the corresponding declarations of conformance, defined in the USGv6 Test Program. |
| 10 | 12 | SOW Addendum B | must | **review** | Federal employees and members of the public with disabilities must be afforded access to and use of information and data comparable to that of Federal employees and members of the public without disabilities. |

#### The 3 flagged pages with the largest shortfall

*No pages were flagged on this document.*

### 1240LT26Q0172__3-Combined-SpecsCBPEWI20260624

Path: `corpus/1240LT26Q0172__3-Combined-SpecsCBPEWI20260624.pdf`

**74 pages · 289 rows · unresolved 2 · cost $1.19**
Rows dropped because their quote could not be found in the document: **2**.

#### 10 rows drawn at random (seed 20260829)

Check: is the quote word-for-word in the document, is the page right, is the section right
or honestly blank, and does the plain-English line say what the quote says?

| # | Page | Section | Verb | Flag | Quote (verbatim, as extracted) |
|---:|---:|---|---|---|---|
| 1 | 9 | *(none)* | required | **review** | The Contractor is required to complete the SOI Form, provided by the Government, as part of their Proposal or Bid. |
| 2 | 9 | *(none)* | must | **review** | Payroll hourly rates and fringe benefits must be in accordance with the established Wage Determination for the project. |
| 3 | 21 | *(none)* | shall | **review** | Samples shall be physically identical to the material or product proposed for use. |
| 4 | 35 | *(none)* | imperative | **review** | Furnish all labor and materials necessary for the installation, connection, testing, and adjustment of all electrical equipment specified herein, shown, or notes on the drawings, specified or required in other portions of this spe |
| 5 | 39 | *(none)* | imperative | **review** | Provide copper conductors for building wiring. |
| 6 | 44 | *(none)* | imperative | **review** | Provide site diagram indicating location of test probes with associated distances and provide a plot of resistance vs. distance. |
| 7 | 54 | 260400 2.1.C | shall | high | The stripes shall have a thickness in range of 10-15 mils and be 3/16’ to 3/8” wide. |
| 8 | 59 | *(none)* | imperative | **review** | Provide the appropriate testing equipment for high-pot, continuity and insulation resistance testing, and for fault locating. |
| 9 | 63 | 329200.I | shall | high | Seed shall be installed by means of mechanical and/or hand broadcast methods to ensure even distribution of seeds throughout all designated seeded areas. |
| 10 | 67 | Appendix A | shall | high | Well shall be pump tested to determine its maximum pumping rate at a stabilized drawdown which does not exceed 1.5 times the design pumping rate (15 gpm) or the maximum amount the screen (if present) can safely pass. |

#### The 3 flagged pages with the largest shortfall

Check: is the tool's account of what it could not capture truthful on these pages?

| Page | Scan found | First pass captured | Shortfall | Swept? | What the sweeper said |
|---:|---:|---:|---:|---|---|
| 54 | 8 | 5 | 3 | yes | 0 exclusion(s): no exclusions stated — **still unresolved** |
| 15 | 5 | 3 | 2 | yes | 0 exclusion(s): no exclusions stated — resolved |
| 24 | 6 | 4 | 2 | yes | 2 exclusion(s): government-actor — resolved |

Read each with:

```bash
node scripts/extract.ts ../shallfinder-corpus/corpus/1240LT26Q0172__3-Combined-SpecsCBPEWI20260624.pdf --page 54
node scripts/extract.ts ../shallfinder-corpus/corpus/1240LT26Q0172__3-Combined-SpecsCBPEWI20260624.pdf --page 15
node scripts/extract.ts ../shallfinder-corpus/corpus/1240LT26Q0172__3-Combined-SpecsCBPEWI20260624.pdf --page 24
```

### 15F06726R0000194__RFP-15F06726R0000194-Tier-II-MCPV-Trailer

Path: `corpus/15F06726R0000194__RFP-15F06726R0000194-Tier-II-MCPV-Trailer.pdf`

**75 pages · 399 rows · unresolved 0 · cost $1.78**
Rows dropped because their quote could not be found in the document: **0**.

#### 10 rows drawn at random (seed 20260829)

Check: is the quote word-for-word in the document, is the page right, is the section right
or honestly blank, and does the plain-English line say what the quote says?

| # | Page | Section | Verb | Flag | Quote (verbatim, as extracted) |
|---:|---:|---|---|---|---|
| 1 | 3 | Section B | shall | high | The effort shall include preparation for and participation in the kickoff meeting; identification of Contractor points of contact and key personnel; review of contract administration, ordering procedures, communications protocols, |
| 2 | 17 | C.6 | shall | **review** | Each vehicle shall be separately inspected, tested, documented, trained, delivered, and accepted. |
| 3 | 20 | E.4 | shall | **review** | Design deliverables shall be submitted in accordance with the PWS and approved schedule. |
| 4 | 21 | E.5 | shall | **review** | The Contractor shall provide the advance notice required by FAR 52.209-3 and the approved schedule so the Government may review procedures and attend designated inspections, demonstrations, and tests. |
| 5 | 23 | F.2 | shall | high | The Contractor shall not be required to make any delivery or complete performance after September 29, 2033. |
| 6 | 24 | F.5 | shall | high | The initial order schedule shall preserve the following sequence unless the Contracting Officer authorizes a different sequence in writing: a. Requirements-validation workshop and submission of the requirements-validation report a |
| 7 | 27 | G.8 | shall | high | The Contractor shall submit monthly status reports and maintain the integrated schedule and program logs required by the PWS. |
| 8 | 32 | H.10 | shall | **review** | Before irreversible first-article fabrication, the Contractor shall submit and maintain a vehicle-specific Quality Control Plan implementing the certified Quality Management System for this requirement. |
| 9 | 41 | 52.209-3(g) | shall | **review** | Before first article approval, the costs thereof shall not be allocable to this contract for (1) progress payments, or (2) termination settlements if the contract is terminated for the convenience of the Government. |
| 10 | 61 | L.6 | declaration | **review** | Projects completed within six (6) years before the proposal due date, or ongoing projects with at least one year of performance, will normally be considered recent. |

#### The 3 flagged pages with the largest shortfall

Check: is the tool's account of what it could not capture truthful on these pages?

| Page | Scan found | First pass captured | Shortfall | Swept? | What the sweeper said |
|---:|---:|---:|---:|---|---|
| 32 | 18 | 14 | 4 | yes | 1 exclusion(s): government-actor — resolved |
| 24 | 12 | 9 | 3 | yes | 2 exclusion(s): government-actor — resolved |
| 30 | 8 | 5 | 3 | yes | 3 exclusion(s): government-actor, definitional — resolved |

Read each with:

```bash
node scripts/extract.ts ../shallfinder-corpus/corpus/15F06726R0000194__RFP-15F06726R0000194-Tier-II-MCPV-Trailer.pdf --page 32
node scripts/extract.ts ../shallfinder-corpus/corpus/15F06726R0000194__RFP-15F06726R0000194-Tier-II-MCPV-Trailer.pdf --page 24
node scripts/extract.ts ../shallfinder-corpus/corpus/15F06726R0000194__RFP-15F06726R0000194-Tier-II-MCPV-Trailer.pdf --page 30
```

### 1616-26__RFP1620000348

Path: `corpus/1616-26__RFP1620000348.pdf`

**104 pages · 359 rows · unresolved 2 · cost $1.58**
Rows dropped because their quote could not be found in the document: **2**.

#### 10 rows drawn at random (seed 20260829)

Check: is the quote word-for-word in the document, is the page right, is the section right
or honestly blank, and does the plain-English line say what the quote says?

| # | Page | Section | Verb | Flag | Quote (verbatim, as extracted) |
|---:|---:|---|---|---|---|
| 1 | 34 | *(none)* | shall | **review** | Such compliance enables offerors to stand on an equal footing and maintain the integrity of the bidding process,, Offers shall be filled out, executed, and submitted in accordance with the instructions in the proposal. |
| 2 | 39 | *(none)* | shall | **review** | A copy of this notice and photos shall also be sent to the UNICOR Project Manager. |
| 3 | 41 | SOW | shall | high | Proper measures shall be taken to ensure material is utilized to protect all floors, carpeted areas, and walls from damages and soil during the delivery and installation. |
| 4 | 42 | SOW - Pricing | shall | high | Pricing shall be based on a ten (10) workstations per day average. |
| 5 | 44 | SOW | conditional | **review** | All go-back quotes and/or additional work should be completed only after receipt of a purchase order/official authorization from an authorized UNICOR contractor. |
| 6 | 46 | SOW | required | high | The successful offeror(s) regional managers and go back coordinators are responsible for participating in weekly conference calls to discuss issues with existing and upcoming projects. |
| 7 | 47 | SOW - Transportation | declaration | **review** | Although use of SmartWay® Transport freight carriers will not be mandated in our contracts, the use of such carriers by a company will be considered favorably in cases where two or more respondent companies are equivalent in manda |
| 8 | 47 | SOW | shall | **review** | UNICOR shall from time to time and without advance notice perform onsite inspections of the installer facilities and/or actual installations. |
| 9 | 48 | SOW - Definitions | imperative | **review** | Chargeback form will be sent to vendor for verification and signed/returned or a request for more evidence may be submitted. |
| 10 | 77 | 52.240-91(c)(2) | shall | high | Also, the Contractor shall ensure any effort or expenditure associated with a FASC-prohibited unmanned aircraft system is consistent with a corresponding exemption, exception, or waiver determination expressly stated in the contra |

#### The 3 flagged pages with the largest shortfall

Check: is the tool's account of what it could not capture truthful on these pages?

| Page | Scan found | First pass captured | Shortfall | Swept? | What the sweeper said |
|---:|---:|---:|---:|---|---|
| 45 | 6 | 3 | 3 | yes | 2 exclusion(s): government-actor, permission — resolved |
| 56 | 7 | 4 | 3 | yes | 2 exclusion(s): permission, government-actor — resolved |
| 91 | 6 | 3 | 3 | yes | 1 exclusion(s): definitional — resolved |

Read each with:

```bash
node scripts/extract.ts ../shallfinder-corpus/corpus/1616-26__RFP1620000348.pdf --page 45
node scripts/extract.ts ../shallfinder-corpus/corpus/1616-26__RFP1620000348.pdf --page 56
node scripts/extract.ts ../shallfinder-corpus/corpus/1616-26__RFP1620000348.pdf --page 91
```

### 19C02026Q0027__Solicitation-19C02026Q0027

Path: `corpus/19C02026Q0027__Solicitation-19C02026Q0027.pdf`

**81 pages · 345 rows · unresolved 5 · cost $1.93**
Rows dropped because their quote could not be found in the document: **10**.

#### 10 rows drawn at random (seed 20260829)

Check: is the quote word-for-word in the document, is the page right, is the section right
or honestly blank, and does the plain-English line say what the quote says?

| # | Page | Section | Verb | Flag | Quote (verbatim, as extracted) |
|---:|---:|---|---|---|---|
| 1 | 10 | Section E - NOTICE OF DELAY | conditional | high | If the Contractor receives a notice of any change in the work, or if any other conditions arise which are likely to cause or are actually causing delays which the Contractor believes may result in late completion of the project, t |
| 2 | 12 | 652.242-70 (a) | shall | **review** | Such designation(s) shall specify the scope and limitations of the authority so delegated; |
| 3 | 12 | 652.242-70 (a) | shall | **review** | provided, that the designee shall not change the terms or conditions of the contract, unless the COR is a warranted Contracting Officer, and this authority is delegated in the designation. |
| 4 | 14 | G.2.0 | required | high | G.2.0 INSURANCE - The Contractor is required by FAR 52.228-5, "Insurance - Work on a Government Installation" to provide whatever insurance is legally necessary. |
| 5 | 18 | G.8.0 | conditional | high | Any circumstance for which the contract provides an equitable adjustment that causes a change within the meaning of paragraph (a) of the "Changes" clause shall be treated as a change under that clause; provided, that the Contracto |
| 6 | 33 | 652.236-70 (d) | shall | **review** | The contractor shall report this data in the manner prescribed by the contracting officer. |
| 7 | 33 | 652.236-70 (f)(2) | shall | **review** | Work shall not begin until the AHA for the work activity has been accepted by the COR and discussed with all engaged in the activity, including the Contractor, subcontractor(s), and Government on-site representatives. |
| 8 | 33 | 652.236-70 (f)(3) | shall | **review** | The AHA shall be reviewed and modified as necessary to address changing site conditions, operations, or change of competent/qualified person(s). |
| 9 | 47 | SOW 2.2 | imperative | high | Surface Preparation and Protective Coating: Perform a thorough initial cleaning and surface preparation of all fabricated steel elements to remove oils, mill scale, and residues to SSPC-SP 11 standards prior to the application of  |
| 10 | 69 | Attachment 3 §13.c | imperative | high | Establish work area barriers according to the job to be performed to protect also pedestrians, these barriers shall comply with OSHA standards and post’s hot work policy. |

#### The 3 flagged pages with the largest shortfall

Check: is the tool's account of what it could not capture truthful on these pages?

| Page | Scan found | First pass captured | Shortfall | Swept? | What the sweeper said |
|---:|---:|---:|---:|---|---|
| 68 | 9 | 3 | 6 | yes | 0 exclusion(s): no exclusions stated — resolved |
| 9 | 10 | 6 | 4 | yes | 1 exclusion(s): government-actor — resolved |
| 10 | 9 | 6 | 3 | yes | 6 exclusion(s): government-actor, permission — resolved |

Read each with:

```bash
node scripts/extract.ts ../shallfinder-corpus/corpus/19C02026Q0027__Solicitation-19C02026Q0027.pdf --page 68
node scripts/extract.ts ../shallfinder-corpus/corpus/19C02026Q0027__Solicitation-19C02026Q0027.pdf --page 9
node scripts/extract.ts ../shallfinder-corpus/corpus/19C02026Q0027__Solicitation-19C02026Q0027.pdf --page 10
```

### 36C26126Q1034__36C26126Q1034-Brand-Name-VAPIHCS-Flooring-Materials-

Path: `corpus/36C26126Q1034__36C26126Q1034-Brand-Name-VAPIHCS-Flooring-Materials-.pdf`

**73 pages · 202 rows · unresolved 1 · cost $1.37**
Rows dropped because their quote could not be found in the document: **2**.

#### 10 rows drawn at random (seed 20260829)

Check: is the quote word-for-word in the document, is the page right, is the section right
or honestly blank, and does the plain-English line say what the quote says?

| # | Page | Section | Verb | Flag | Quote (verbatim, as extracted) |
|---:|---:|---|---|---|---|
| 1 | 1 | *(none)* | imperative | high | Any question or concerns regarding this solicitation should be forwarded in writing via email to the Point of Contact listed at Victoria Torres, Contract Specialist, victoria.torres@va.gov by August 24, 2026 at 1500 PDT. |
| 2 | 8 | SOW 7.1 | declaration | **review** | Deliveries for any Hawaiian Island locations will take place between 8:00am-4:00pm HST (see 7.2). |
| 3 | 34 | 52.212-4(m) | shall | **review** | If it is determined that the Government improperly terminated this contract for default, such termination shall be deemed a termination for convenience. |
| 4 | 60 | E.1 | declaration | high | Failure to respond to all the evaluation factors or respond in sufficient detail for the Government to conduct a meaningful evaluation may result in your quote being eliminated from competition prior to evaluation. |
| 5 | 61 | E.1 | must | high | Quote format and content – The quote must have information identifying the quoter, the solicitation number, and the contents as outlined below. |
| 6 | 67 | 52.229-11(e)(2) | shall | high | (2) The Offeror shall submit with its offer the IRS Form W-14. If the IRS Form W-14 is not submitted with the offer, exemptions will not be applied to any resulting contract and the Government will withhold a full 2 percent of eac |
| 7 | 67 | 52.229-11(f) | conditional | **review** | If the Offeror selects "is" in paragraph (d)(1) and "partial or no exemption" in paragraph (d)(2) of this provision, the Offeror will be subject to withholding in accordance with the clause at FAR 52.229-12, Tax on Certain Foreign |
| 8 | 68 | 52.240-90(b)(2)(ii) | shall | high | (ii) The Offeror shall review the solicitation for any FASCSA orders that are not in SAM but are effective and apply to the solicitation and resultant contract (see FAR 40.204-1(c)(2)). |
| 9 | 71 | Section E | conditional | high | (3) If the disclosure provided does not contain any of the information required by paragraph (1), and the Offeror later discovers new information that is required by paragraph (1), then the Offeror shall submit a subsequent disclo |
| 10 | 71 | E.8 52.252-1 | imperative | high | The offeror is cautioned that the listed provisions may include blocks that must be completed by the offeror and submitted with its quotation or offer. |

#### The 3 flagged pages with the largest shortfall

Check: is the tool's account of what it could not capture truthful on these pages?

| Page | Scan found | First pass captured | Shortfall | Swept? | What the sweeper said |
|---:|---:|---:|---:|---|---|
| 6 | 33 | 13 | 20 | yes | 0 exclusion(s): no exclusions stated — resolved |
| 55 | 12 | 2 | 10 | yes | 1 exclusion(s): government-actor — resolved |
| 5 | 18 | 9 | 9 | yes | 0 exclusion(s): no exclusions stated — **still unresolved** |

Read each with:

```bash
node scripts/extract.ts ../shallfinder-corpus/corpus/36C26126Q1034__36C26126Q1034-Brand-Name-VAPIHCS-Flooring-Materials-.pdf --page 6
node scripts/extract.ts ../shallfinder-corpus/corpus/36C26126Q1034__36C26126Q1034-Brand-Name-VAPIHCS-Flooring-Materials-.pdf --page 55
node scripts/extract.ts ../shallfinder-corpus/corpus/36C26126Q1034__36C26126Q1034-Brand-Name-VAPIHCS-Flooring-Materials-.pdf --page 5
```

### 70CDCR26R00000026__Attachment-01-Turnkey-Facility-PWS-Non-IHSC-Requirem

Path: `corpus/70CDCR26R00000026__Attachment-01-Turnkey-Facility-PWS-Non-IHSC-Requirem.pdf`

**152 pages · 1313 rows · unresolved 8 · cost $5.61**
Rows dropped because their quote could not be found in the document: **4**.

#### 10 rows drawn at random (seed 20260829)

Check: is the quote word-for-word in the document, is the page right, is the section right
or honestly blank, and does the plain-English line say what the quote says?

| # | Page | Section | Verb | Flag | Quote (verbatim, as extracted) |
|---:|---:|---|---|---|---|
| 1 | 5 | PWS 4 | required | high | Unless explicitly stated otherwise, the contractor is responsible for all costs associated with and incurred as part of providing the services outlined in this contract. |
| 2 | 8 | PWS 8 | imperative | **review** | The Contractor should also review ICE Health Services Design Standards for all administrative and medical space requirements. |
| 3 | 9 | PWS 9.8 | shall | **review** | The Contractor shall be responsible for all maintenance, security, and janitorial costs associated with the ICE administrative space, to include painting the walls and replacing the carpeting every five years. |
| 4 | 9 | PWS 9.8 | declaration | **review** | The Contractor is responsible for coordinating clearance activities for their janitorial staff with the government and for costs associated with clearance. |
| 5 | 22 | PWS 21.4 | shall | high | The incident log shall be submitted to ICE/OPR upon detection of anomalies, quarterly, and at the end of the contract period. |
| 6 | 27 | PWS 33.1 | shall | **review** | Facilities at this level shall provide medical management for individuals with complex, chronic medical conditions that require frequent clinical interactions to maintain control or stability of the condition, including assistance |
| 7 | 52 | PWS 41.b | shall | **review** | Upon his/her request, while in detention, a detainee or his/her designated representative shall receive information from their medical records. |
| 8 | 78 | 52.224-3 (e) | shall | **review** | The Contractor shall not allow any employee access to a system of records, or permit any employee to create, collect, use, process, store, maintain, disseminate, disclose, dispose or otherwise handle personally identifiable inform |
| 9 | 127 | PWS 66.1 | shall | **review** | Loading, unloading, and cleaning of the firearms shall only take place in designated areas. |
| 10 | 134 | PWS 67.6 | declaration | **review** | If concerns cannot be mitigated, the Contractor will be removed from the ICE contract upon notification from OPR PSD. |

#### The 3 flagged pages with the largest shortfall

Check: is the tool's account of what it could not capture truthful on these pages?

| Page | Scan found | First pass captured | Shortfall | Swept? | What the sweeper said |
|---:|---:|---:|---:|---|---|
| 107 | 14 | 1 | 13 | yes | 4 exclusion(s): government-actor, permission — resolved |
| 109 | 15 | 7 | 8 | yes | 1 exclusion(s): permission — resolved |
| 106 | 8 | 1 | 7 | yes | 0 exclusion(s): no exclusions stated — resolved |

Read each with:

```bash
node scripts/extract.ts ../shallfinder-corpus/corpus/70CDCR26R00000026__Attachment-01-Turnkey-Facility-PWS-Non-IHSC-Requirem.pdf --page 107
node scripts/extract.ts ../shallfinder-corpus/corpus/70CDCR26R00000026__Attachment-01-Turnkey-Facility-PWS-Non-IHSC-Requirem.pdf --page 109
node scripts/extract.ts ../shallfinder-corpus/corpus/70CDCR26R00000026__Attachment-01-Turnkey-Facility-PWS-Non-IHSC-Requirem.pdf --page 106
```

### 75N98026Q00962__RFQ-75N98026Q00962

Path: `corpus/75N98026Q00962__RFQ-75N98026Q00962.pdf`

**39 pages · 159 rows · unresolved 1 · cost $1.12**
Rows dropped because their quote could not be found in the document: **2**.

#### 10 rows drawn at random (seed 20260829)

Check: is the quote word-for-word in the document, is the page right, is the section right
or honestly blank, and does the plain-English line say what the quote says?

| # | Page | Section | Verb | Flag | Quote (verbatim, as extracted) |
|---:|---:|---|---|---|---|
| 1 | 3 | Item xv | shall | high | The Contractor shall submit its quote electronically. |
| 2 | 3 | Item xv | must | high | All responses must reference solicitation number 75N98026Q00960. |
| 3 | 6 | SOW | shall | high | The original documentation shall be provided by the vendor to show they completed service on the instrument and should document technical progress with the POC. |
| 4 | 6 | SOW | imperative | **review** | Maintain its working conditions. |
| 5 | 12 | SOW - Travel | declaration | **review** | All travel time should be included within the provided service agreement quote. |
| 6 | 16 | 52.212-4 (i)(4) | shall | **review** | In connection with any discount offered for early payment, time shall be computed from the date of the invoice. |
| 7 | 25 | 52.212-4 Alt I (i)(3) | shall | **review** | The Government will not be obligated to pay the Contractor any amount in excess of the ceiling price in the Schedule, and the Contractor shall not be obligated to continue performance if to do so would exceed the ceiling price set |
| 8 | 27 | 52.212-4 Alt I (i)(6)(viii) | shall | high | The completion invoice, and supporting documentation, shall be submitted by the Contractor as promptly as practicable following completion of the work under this contract, but in no event later than 1 year (or such longer period a |
| 9 | 27 | 52.212-4 Alt I (i)(6)(vi) | shall | **review** | The interest charge shall be computed for the actual number of calendar days involved beginning on the due date and ending on (A) The date on which the designated office receives payment from the Contractor; |
| 10 | 34 | 52.212-5(c) | declaration | high | (c) The Contractor shall comply with the FAR clauses in this paragraph (c), applicable to commercial services, that the Contracting Officer has indicated as being incorporated in this contract by reference to implement provisions  |

#### The 3 flagged pages with the largest shortfall

Check: is the tool's account of what it could not capture truthful on these pages?

| Page | Scan found | First pass captured | Shortfall | Swept? | What the sweeper said |
|---:|---:|---:|---:|---|---|
| 37 | 7 | 1 | 6 | yes | 0 exclusion(s): no exclusions stated — resolved |
| 15 | 9 | 4 | 5 | yes | 0 exclusion(s): no exclusions stated — resolved |
| 5 | 8 | 5 | 3 | yes | 1 exclusion(s): government-actor — resolved |

Read each with:

```bash
node scripts/extract.ts ../shallfinder-corpus/corpus/75N98026Q00962__RFQ-75N98026Q00962.pdf --page 37
node scripts/extract.ts ../shallfinder-corpus/corpus/75N98026Q00962__RFQ-75N98026Q00962.pdf --page 15
node scripts/extract.ts ../shallfinder-corpus/corpus/75N98026Q00962__RFQ-75N98026Q00962.pdf --page 5
```

### 80JSC026MEDEVAC5Q__RFP-Solicitation-80JSC027R0003-MedEvac-Final

Path: `corpus/80JSC026MEDEVAC5Q__RFP-Solicitation-80JSC027R0003-MedEvac-Final.pdf`

**23 pages · 121 rows · unresolved 1 · cost $0.58**
Rows dropped because their quote could not be found in the document: **3**.

#### 10 rows drawn at random (seed 20260829)

Check: is the quote word-for-word in the document, is the page right, is the section right
or honestly blank, and does the plain-English line say what the quote says?

| # | Page | Section | Verb | Flag | Quote (verbatim, as extracted) |
|---:|---:|---|---|---|---|
| 1 | 1 | *(none)* | imperative | high | NOTE: OFFEROR TO COMPLETE BLOCKS 12, 17, 23, 24, AND 30. |
| 2 | 4 | Section B | declaration | **review** | Additional Regulation or Supplement Clauses Incorporated by Reference Number Title Effective Date NFS 1852.216-78 Firm-Fixed-Price Dec 2025 |
| 3 | 5 | SOW 1.1.5 | declaration | high | Requirements include the following: a. A structured means of safety risk management decision making. b. A means of demonstrating safety management capability before system failures occur. c. Increased confidence in risk controls t |
| 4 | 7 | SOW 2.2.2 | must | **review** | Any deviations must be reported to the JSC Chief Medical Officer and Contracting Officer Representative (COR), and approved by NASA prior to implementation, unless otherwise specified by the Contracting Officer. |
| 5 | 7 | SOW 2.2.5 | shall | **review** | If a medical event occurs, all costs for evacuation and additional medical travel services shall be the responsibility of the Contractor and no additional cost beyond the prepaid provided group membership as specified in Section B |
| 6 | 9 | SOW 3.1.3 | shall | **review** | The crew member and the associated NASA flight surgeon shall be transported to Houston, Texas. |
| 7 | 14 | H.1 | shall | **review** | The Contractor shall not publicly use such emblems/ devices without prior NASA review and approval in accordance with such regulations. |
| 8 | 18 | Section L | must | high | The Offerors’ proposal must contain the absolute best offer as the Government has the right to award without discussions. |
| 9 | 19 | Section L | imperative | high | Describe the air and ground transportation assets (type/design/age/capabilities/locations) your company uses to provide worldwide medical evacuations per the requirements of the Statement of Work (SOW). |
| 10 | 19 | Section L | shall | high | Offeror’s responses shall include action plans; decision points; operational timelines; specific resources, personnel, equipment, transport and other assets used at each stage; travel route from origin of incident to hospital of c |

#### The 3 flagged pages with the largest shortfall

Check: is the tool's account of what it could not capture truthful on these pages?

| Page | Scan found | First pass captured | Shortfall | Swept? | What the sweeper said |
|---:|---:|---:|---:|---|---|
| 5 | 12 | 10 | 2 | yes | 3 exclusion(s): government-actor — resolved |
| 6 | 9 | 7 | 2 | yes | 0 exclusion(s): no exclusions stated — resolved |
| 9 | 9 | 7 | 2 | yes | 5 exclusion(s): government-actor, permission — **still unresolved** |

Read each with:

```bash
node scripts/extract.ts ../shallfinder-corpus/corpus/80JSC026MEDEVAC5Q__RFP-Solicitation-80JSC027R0003-MedEvac-Final.pdf --page 5
node scripts/extract.ts ../shallfinder-corpus/corpus/80JSC026MEDEVAC5Q__RFP-Solicitation-80JSC027R0003-MedEvac-Final.pdf --page 6
node scripts/extract.ts ../shallfinder-corpus/corpus/80JSC026MEDEVAC5Q__RFP-Solicitation-80JSC027R0003-MedEvac-Final.pdf --page 9
```

### W15P7T-26-R-A006__Solicitation-Amendment-004-W15P7T26RA006

Path: `corpus/W15P7T-26-R-A006__Solicitation-Amendment-004-W15P7T26RA006.pdf`

**342 pages · 978 rows · unresolved 11 · cost $6.06**
Rows dropped because their quote could not be found in the document: **9**.

#### 10 rows drawn at random (seed 20260829)

Check: is the quote word-for-word in the document, is the page right, is the section right
or honestly blank, and does the plain-English line say what the quote says?

| # | Page | Section | Verb | Flag | Quote (verbatim, as extracted) |
|---:|---:|---|---|---|---|
| 1 | 4 | PWS 1.4.1 | shall | **review** | Work at a Government site shall not take place on Federal holidays or weekends (but may require off-hour work due to network loading or other disruptions that could occur) unless directed by the Contracting Officer (KO) on individ |
| 2 | 14 | PWS 4.4.1 | shall | high | All program requirements, contract actions and data interchange shall be conducted in a digital environment using electronic and web-based applications. |
| 3 | 16 | PWS 5.2 | required | **review** | Deliverables may be required to be delivered as either hardcopy or electronic media or both as specified in the individual task order. |
| 4 | 109 | 52.222-49 (b) | must | **review** | However, a wage determination must be requested and incorporated in the resultant contract retroactive to the date of contract award, and there shall be no adjustment in the contract price. |
| 5 | 151 | 252.208-7999(a) | imperative | **review** | Include in each order: (1) A copy of the authorization (unless a copy was previously furnished to the Federal Supply Schedule, Personal Property Rehabilitation Price Schedule, or Enterprise Software Agreement contractor). (2) The  |
| 6 | 284 | L.2.2.1 | shall | **review** | Certifications o CMMC Level 2 or higher Offerors shall provide documentation of your CMMC Final Level 2 (self) or higher CMMC Certification. |
| 7 | 285 | L.2.2.1 | shall | **review** | **Documentation shall include a screenshot of your Supplier Performance Risk System (SPRS) certificate. |
| 8 | 295 | *(none)* | declaration | high | DFARS Provisions Incorporated by Reference |
| 9 | 303 | 252.209-7012(d) | conditional | high | If the Offeror answered in the affirmative in paragraphs (c)(1) and (2) of this provision, then the Offeror shall submit its conflict-of-interest mitigation plan to the Contracting Officer for approval. |
| 10 | 306 | 252.215-7010(c)(1) | declaration | **review** | At a minimum, the Contracting Officer shall identify the specific prior DoD purchases of the same or similar products for which the Offeror is required to submit the actual cost of performance. |

#### The 3 flagged pages with the largest shortfall

Check: is the tool's account of what it could not capture truthful on these pages?

| Page | Scan found | First pass captured | Shortfall | Swept? | What the sweeper said |
|---:|---:|---:|---:|---|---|
| 292 | 14 | 2 | 12 | yes | 1 exclusion(s): government-actor — resolved |
| 58 | 8 | 4 | 4 | yes | 3 exclusion(s): government-actor, permission — resolved |
| 93 | 11 | 7 | 4 | yes | 1 exclusion(s): government-actor — resolved |

Read each with:

```bash
node scripts/extract.ts ../shallfinder-corpus/corpus/W15P7T-26-R-A006__Solicitation-Amendment-004-W15P7T26RA006.pdf --page 292
node scripts/extract.ts ../shallfinder-corpus/corpus/W15P7T-26-R-A006__Solicitation-Amendment-004-W15P7T26RA006.pdf --page 58
node scripts/extract.ts ../shallfinder-corpus/corpus/W15P7T-26-R-A006__Solicitation-Amendment-004-W15P7T26RA006.pdf --page 93
```

### W911SG27BA002__Solicitation-Amendment-W911SG27BA002-0001

Path: `corpus/W911SG27BA002__Solicitation-Amendment-W911SG27BA002-0001.pdf`

**157 pages · 774 rows · unresolved 7 · cost $3.44**
Rows dropped because their quote could not be found in the document: **8**.

#### 10 rows drawn at random (seed 20260829)

Check: is the quote word-for-word in the document, is the page right, is the section right
or honestly blank, and does the plain-English line say what the quote says?

| # | Page | Section | Verb | Flag | Quote (verbatim, as extracted) |
|---:|---:|---|---|---|---|
| 1 | 10 | 52.228-1(e) | declaration | **review** | (e) In the event the contract is terminated for default, the bidder is liable for any cost of acquiring the work that exceeds the amount of its bid, and the bid guarantee is available to offset the difference. |
| 2 | 41 | 52.219-1(c)(5) | conditional | high | (5) SDVOSB joint venture eligible under the SDVOSB Program. [Complete only if the offeror is certified as a SDVOSB concern]. The offeror represents as part of its offer that it is, is not a SDVOSB joint venture eligible under the  |
| 3 | 76 | 52.232-32 (f)(1) | shall | **review** | Title to the property described in this paragraph (f) shall vest in the Government. |
| 4 | 78 | 52.232-32(k)(1) | declaration | **review** | (1) No payment or vesting of title under this clause shall- (i) Excuse the Contractor from performance of obligations under this contract; or (ii) Constitute a waiver of any of the rights or remedies of the parties under the contr |
| 5 | 109 | SOW 1.28 | shall | high | The Contractor shall provide a PM with a minimum of five (5) years of experience supervising construction projects like those required by this contract. |
| 6 | 111 | SOW 1.31.2 | shall | high | The QCM shall always be physically present on the job site throughout the construction period during the hours of 0700 - 1600, Monday through Friday, except on Federal Government holidays. |
| 7 | 121 | SOW 4.14 | must | **review** | All hazardous materials required for this contract must be approved by the Army Field Support Battalion (AFSB-FB) via the Hazardous Materials Management Center (HAZMART). |
| 8 | 123 | SOW 4.19 | shall | **review** | The Contractor shall maintain a clean work area, free of construction debris. |
| 9 | 126 | SOW 4.35 | shall | **review** | For example, "Submittal 1_Organizational Chart_2024-10-15." Each submittal shown below shall be submitted individually. |
| 10 | 142 | SOW 4.78.4 | declaration | high | The Contractor shall provide all required equipment to meet the requirements under this contract to include but not limited to: |

#### The 3 flagged pages with the largest shortfall

Check: is the tool's account of what it could not capture truthful on these pages?

| Page | Scan found | First pass captured | Shortfall | Swept? | What the sweeper said |
|---:|---:|---:|---:|---|---|
| 16 | 15 | 3 | 12 | yes | 4 exclusion(s): government-actor, permission — resolved |
| 104 | 22 | 14 | 8 | yes | 1 exclusion(s): government-actor — resolved |
| 128 | 15 | 10 | 5 | yes | 4 exclusion(s): government-actor, permission — resolved |

Read each with:

```bash
node scripts/extract.ts ../shallfinder-corpus/corpus/W911SG27BA002__Solicitation-Amendment-W911SG27BA002-0001.pdf --page 16
node scripts/extract.ts ../shallfinder-corpus/corpus/W911SG27BA002__Solicitation-Amendment-W911SG27BA002-0001.pdf --page 104
node scripts/extract.ts ../shallfinder-corpus/corpus/W911SG27BA002__Solicitation-Amendment-W911SG27BA002-0001.pdf --page 128
```

### W912P726RA022__W912P726RA002-San-Rafael-Solicitation-Specs-FINAL-8-

Path: `corpus/W912P726RA022__W912P726RA002-San-Rafael-Solicitation-Specs-FINAL-8-.pdf`

**645 pages · 1560 rows · unresolved 18 · cost $7.83**
Rows dropped because their quote could not be found in the document: **32**.

#### 10 rows drawn at random (seed 20260829)

Check: is the quote word-for-word in the document, is the page right, is the section right
or honestly blank, and does the plain-English line say what the quote says?

| # | Page | Section | Verb | Flag | Quote (verbatim, as extracted) |
|---:|---:|---|---|---|---|
| 1 | 8 | 00 10 00 Note 4 | shall | high | 4. The Contractor shall furnish all plant, labor, material, equipment, etc., necessary to perform all work in strict accordance with the terms and conditions set forth in the contract to include all attachments thereto. |
| 2 | 80 | 52.248-3(i) | conditional | **review** | If a VECP is accepted, the Contractor hereby grants the Government unlimited rights in the VECP and supporting data, except that, with respect to data qualifying and submitted as limited rights technical data, the Government shall |
| 3 | 151 | 01 11 00 1.1.2.3 | shall | high | Equipment height, swing radius, and dredging depth shall be physically and operationally limited to prevent utility contact. |
| 4 | 164 | *(none)* | must | **review** | Activity Original Durations (OD) must be reasonable to perform the work item. |
| 5 | 187 | 01 33 00 1.11 | conditional | high | If changes are necessary to submittals, make such revisions and submission of the submittals in accordance with the procedures above. |
| 6 | 216 | 01 35 26 3.7.a | shall | **review** | a. Entry Procedures. The Contractor shall prohibit entry into a confined space by personnel for any purpose, including hot work, until the |
| 7 | 240 | 01 45 00.15 10 1.7.4 | imperative | high | Group electronic submittal documents into transmittal packages to send to the Government, except very large electronic files, samples, spare parts, mock ups, color boards, or where hard copies are specifically required. |
| 8 | 295 | 35 20 23.00 3.5.4.14 | conditional | **review** | If sensors must be offset from the centerline of the bin, the sensors should be offset to opposite sides of the vessel. |
| 9 | 469 | 1.3.4.2.3.c | conditional | **review** | Where applicable, projects must be conducted in accordance with an Alternatives Analyses or Integrated Alternatives Analysis approved by the SOLICITATION LTMS agencies, to demonstrate that they are meeting the LTMS in-Bay disposal |
| 10 | 599 | Terms and Conditions 1.b | must | **review** | Should this anticipated amount or extent of incidental take be exceeded, the Corps must reinitiate formal consultation as per 50 CFR § 402.16. |

#### The 3 flagged pages with the largest shortfall

Check: is the tool's account of what it could not capture truthful on these pages?

| Page | Scan found | First pass captured | Shortfall | Swept? | What the sweeper said |
|---:|---:|---:|---:|---|---|
| 364 | 9 | 0 | 9 | yes | 3 exclusion(s): government-actor — resolved |
| 371 | 15 | 7 | 8 | yes | 10 exclusion(s): government-actor — resolved |
| 374 | 11 | 3 | 8 | yes | 0 exclusion(s): no exclusions stated — resolved |

Read each with:

```bash
node scripts/extract.ts ../shallfinder-corpus/corpus/W912P726RA022__W912P726RA002-San-Rafael-Solicitation-Specs-FINAL-8-.pdf --page 364
node scripts/extract.ts ../shallfinder-corpus/corpus/W912P726RA022__W912P726RA002-San-Rafael-Solicitation-Specs-FINAL-8-.pdf --page 371
node scripts/extract.ts ../shallfinder-corpus/corpus/W912P726RA022__W912P726RA002-San-Rafael-Solicitation-Specs-FINAL-8-.pdf --page 374
```

### W912P825BA029__Solicitation-W912P825BA029-OM25035

Path: `corpus/W912P825BA029__Solicitation-W912P825BA029-OM25035.pdf`

**246 pages · 1339 rows · unresolved 7 · cost $6.57**
Rows dropped because their quote could not be found in the document: **16**.

#### 10 rows drawn at random (seed 20260829)

Check: is the quote word-for-word in the document, is the page right, is the section right
or honestly blank, and does the plain-English line say what the quote says?

| # | Page | Section | Verb | Flag | Quote (verbatim, as extracted) |
|---:|---:|---|---|---|---|
| 1 | 52 | 52.232-16 (a)(3)(ii) | shall | **review** | The contribution does not remain unpaid 30 days after the end of the applicable quarter or shorter payment period (any contribution remaining unpaid shall be excluded from the Contractor's total costs for progress payments until p |
| 2 | 54 | 52.232-16 (i)(1) | shall | **review** | No payment or vesting of title under this clause shall- |
| 3 | 96 | 01 35 26 1.3.1.1.2 | shall | **review** | The SSHO (level 1 and level 2) shall report to a senior project (or corporate) official. |
| 4 | 108 | 01 45 00.15 10, 1.2 | shall | high | The Contractor shall access RMS to record, maintain, input, track, and electronically share information with the Government throughout the contract period in the following areas: Administration Finances Quality Control Submittal M |
| 5 | 118 | 01 57 20.00 10 3.5 | shall | high | This course shall involve all Contractor personnel working on the contract. |
| 6 | 122 | 35 01 50.73 2.1.2.1 | shall | high | Acoustic returns shall be recorded on thermal chart paper by a fixed, high-resolution printing element (no stylus). |
| 7 | 143 | 35 20 23.23 2.1.4 | shall | **review** | The pipeline shall include two elbow pontoons (one each, right and left). |
| 8 | 186 | 35 20 23.23 15 1.2.2 | shall | **review** | Price and payment shall constitute full compensation for furnishing all equipment, labor, materials, supplies, supervision, removal of nest prevention measures, and all operations incidental thereto. |
| 9 | 190 | 35 20 23.23 15 3.1.3 | shall | high | For each disposal area used, a minimum of four after disposal cross-sections shall be taken normal to the beach at intervals not to exceed 500 feet and as needed to adequately cover the area of shoreline impacted by dredge materia |
| 10 | 200 | 35 20 23.23 16 3.1.1.1 | shall | high | At no time shall dredge effluent material be allowed to exceed one foot in height over existing vegetated wetlands. |

#### The 3 flagged pages with the largest shortfall

Check: is the tool's account of what it could not capture truthful on these pages?

| Page | Scan found | First pass captured | Shortfall | Swept? | What the sweeper said |
|---:|---:|---:|---:|---|---|
| 98 | 25 | 19 | 6 | yes | 1 exclusion(s): permission — resolved |
| 138 | 22 | 16 | 6 | yes | 3 exclusion(s): government-actor, definitional — resolved |
| 226 | 16 | 10 | 6 | yes | 1 exclusion(s): permission — resolved |

Read each with:

```bash
node scripts/extract.ts ../shallfinder-corpus/corpus/W912P825BA029__Solicitation-W912P825BA029-OM25035.pdf --page 98
node scripts/extract.ts ../shallfinder-corpus/corpus/W912P825BA029__Solicitation-W912P825BA029-OM25035.pdf --page 138
node scripts/extract.ts ../shallfinder-corpus/corpus/W912P825BA029__Solicitation-W912P825BA029-OM25035.pdf --page 226
```

## 4. The invention count, per document

A row is dropped when its quoted text cannot be located anywhere in the document. This is the
structural defence against a fabricated citation, and the count is what the defence caught.
A dropped row never reaches a user — but a rising count means the model is leaning on the net.

| Document | Rows kept | Dropped: not found | Dropped: bad shape | Dropped: page out of range |
|---|---:|---:|---:|---:|
| `0020153254COHEN__Attachment-1-Statement-of-W` | 43 | **0** | 0 | 0 |
| `1240LT26Q0172__3-Combined-SpecsCBPEWI2026062` | 289 | **2** | 0 | 0 |
| `15F06726R0000194__RFP-15F06726R0000194-Tier-` | 399 | **0** | 0 | 0 |
| `1616-26__RFP1620000348` | 359 | **2** | 0 | 0 |
| `19C02026Q0027__Solicitation-19C02026Q0027` | 345 | **10** | 0 | 0 |
| `36C26126Q1034__36C26126Q1034-Brand-Name-VAPI` | 202 | **2** | 0 | 0 |
| `70CDCR26R00000026__Attachment-01-Turnkey-Fac` | 1313 | **4** | 1 | 0 |
| `75N98026Q00962__RFQ-75N98026Q00962` | 159 | **2** | 0 | 0 |
| `80JSC026MEDEVAC5Q__RFP-Solicitation-80JSC027` | 121 | **3** | 0 | 0 |
| `W15P7T-26-R-A006__Solicitation-Amendment-004` | 978 | **9** | 0 | 0 |
| `W911SG27BA002__Solicitation-Amendment-W911SG` | 774 | **8** | 0 | 0 |
| `W912P726RA022__W912P726RA002-San-Rafael-Soli` | 1560 | **32** | 0 | 0 |
| `W912P825BA029__Solicitation-W912P825BA029-OM` | 1339 | **16** | 1 | 0 |

**Total dropped as unlocatable across the corpus: 90.**

## 5. The six exit criteria — what the numbers show

Ranked by how much of the decision rests on each. **No verdict is offered here.**

### 1. Catches everything (the recall check) — the criterion the project turns on

The owner reads two pages per readable document by hand and counts what the pipeline missed.
**This report deliberately does not choose those pages.**

What the machine can say about its own recall:

- The independent scan found **6933** binding-verb occurrences across readable documents.
- After the sweeper, **65** occurrences remain neither captured nor explained.
- The sweeper recovered **79** requirements the first pass had missed. The first pass alone is measurably not enough.
- The scan sees Class-A verbs only. Imperatives, conditionals, and declarations carry no magic
  word and are invisible to it, so this measures one kind of miss, not all kinds. The hand audit
  is the only check that covers the rest.

### 2. Nothing invented

- **90** rows were dropped corpus-wide because their quote could not be found.
- Every row that reached the matrix had its quote located in the source page text.
- The check itself was proven by planting a fake row and a paraphrase, both rejected; disabling
  the check turns those tests red. See the 2026-08-29 Task 3 report.

### 3. Coverage check honest

- Unresolved across readable documents: **1238 before the sweeper, 65 after.**
- Unresolved is reported exactly as computed. It is never suppressed, rounded, or estimated.
- **Known bias, stated plainly:** where the scan wrongly excludes a contractor obligation as a
  government one, the denominator shrinks and coverage looks *better* than it is. Where the scan
  double-counts a fill-in form line, the shortfall inflates and coverage looks *worse*. The first
  error flatters us and the sweeper cannot catch it, because it only visits pages already showing
  a shortfall. Section 3's flagged pages are where to check this by hand.

### 4. Citations right

- Page numbers were verified by an independent extractor on 16 pages across 5 documents
  (2026-08-28 report): 16 of 16, with an off-by-one probe against neighbouring pages.
- Section references are **not** machine-checkable — the pipeline is instructed never to invent
  one and to use null instead. The random samples in section 3 are where that gets checked.

### 5. Unreadable documents declared unreadable

- 4 of 17 documents were declared unreadable and returned no matrix.
- They appear in section 2 with their measured page counts and text density, not as skips.

### 6. Cost measured and recorded per document

- **$39.23** for the corpus at Batch API rates.
- Per-document figures are in the summary table and the per-document JSON.
- MASTER_PLAN sets no pass mark on cost: pricing is decided after the real number is known.

## 6. Where everything is

| What | Where |
|---|---|
| Per-document JSON, including every row | `corpus/eval/` |
| The corpus documents | `corpus/` |

## What changed from v3

v3 was the same extraction as v2 with mechanical corrections applied on top. This run
re-extracted every document with the corrected reading order, the corrected duplicate
rule, and the one documented prompt iteration. Everything below is measured.

### Read the row counts correctly: row count is no longer a measure of recall

The prompt now captures a list lead-in **together with its items as a single row**,
where before it produced a bare lead-in (or one row per item, inconsistently). Rows
therefore get fewer and longer at the same time, and a drop in row count can mean more
of the document is captured, not less.

Measured on the two-document metering pilot of 2026-09-07 (`corpus/eval-v4-pilot/`),
same documents, same Batch path, old prompt versus new:

| | v2/v3 | v4 |
|---|---:|---:|
| Rows, 0020153254COHEN / 80JSC026MEDEVAC5Q | 40 / 132 | 37 / 114 |
| Mean verbatim length, characters | 175 / 158 | 213 / 237 |
| Longest verbatim, 80JSC026MEDEVAC5Q | 583 | 1,956 |
| Rows that are a bare lead-in ending in a colon | 3 / 6 | 1 / 0 |
| Model output tokens, both documents | 118,531 | 155,977 |

**12% fewer rows carrying 29% more quoted text.** Judge recall by the reviewer-finding
table and the coverage figures, never by the row count alone.

### The output-ceiling patch, and why the raw run understated the result

60 of the 257 extraction chunks (59 truncated at the output ceiling, 1 unparseable)
produced NO rows on the first pass - a bigger hole than v2's 47, because capturing a
list lead-in together with its items makes responses longer and pushes more of them
into the ceiling. Those chunks were pre-split and resubmitted over four rounds. Before
the patch this run held 6,685 rows and 8.9% LESS quoted text than v3; after it, 8,118
rows and 7.9% MORE. The unpatched figures are not the result and are not reported as
such anywhere in this document.

Two chunks were never recovered, and both are REFUSALS, not truncations - the model
declined pages 102 and 103 of W912P825BA029. They are listed in `not_processed` with
that reason. A refusal and a truncation need different answers and never share a
counter here.

### Read the unresolved counts correctly: v3 and v4 are not on the same basis

Unresolved rose from 593 in v3 to 1,050 here. Most of that is definitional, not a
recall regression, and the honest comparison is the reviewer-finding table rather than
this number:

- **The sweeper is credited more strictly.** A page already swept is now credited only
  with what the sweeper explicitly EXPLAINED on it. Its captured rows are already in
  the recomputed comparison, so counting them again would flatter the number. This
  change alone raises the count and cannot lower it.
- **The scan sees more.** Two new Class D triggers, running headers stripped, and
  sentences rejoined across page breaks all expose binding phrases the v3 scan walked
  past - including the one both reviewers named on 0020153254COHEN pp.11-12.
- **The list rule shrinks the captured side of the comparison.** Coverage compares
  Class-A ROWS per page against scanned occurrences. Ten list items captured as one
  row count once, not ten, so the shortfall on that page rises by nine even though
  more of the page is in the matrix. This is the same trap as the row count.

### Rows per document, before and after

| Document | v3 rows | v4 rows | change | v3 unresolved | v4 unresolved |
|---|---:|---:|---:|---:|---:|
| `0020153254COHEN` | 40 | 43 | +3 | 0 | 2 |
| `1240LT26Q0172` | 621 | 289 | -332 | 3 | 2 |
| `15F06726R0000194` | 427 | 399 | -28 | 29 | 0 |
| `1616-26` | 385 | 359 | -26 | 20 | 2 |
| `19C02026Q0027` | 587 | 345 | -242 | 16 | 5 |
| `36C26126Q1034` | 255 | 202 | -53 | 24 | 1 |
| `70CDCR26R00000026` | 1674 | 1313 | -361 | 52 | 8 |
| `75N98026Q00962` | 159 | 159 | +0 | 29 | 1 |
| `80JSC026MEDEVAC5Q` | 132 | 121 | -11 | 5 | 1 |
| `W15P7T-26-R-A006` | 1008 | 978 | -30 | 122 | 11 |
| `W911SG27BA002` | 841 | 774 | -67 | 63 | 7 |
| `W912P726RA022` | 2149 | 1560 | -589 | 154 | 18 |
| `W912P825BA029` | 1351 | 1339 | -12 | 72 | 7 |
| **All readable** | **9648** | **7881** | **-1767** | **593** | **65** |

v3 covered 14 readable documents; v4 covers 13, because 47QMCA26Q0098 is now declared
unreadable with reason `garbled-text` rather than extracted as nonsense. Its v3 rows are
therefore absent from the v4 column by design.

### Unresolved, and what the change means

Unresolved counts binding-verb occurrences the pipeline could not account for after the
sweeper. Three things moved it in this run, in different directions:

- **Up:** two new Class D triggers (`requirements include`, `verification requirements
  include`) mean the scan now sees binding phrases it used to walk past.
- **Up:** running headers are stripped and page-break sentences rejoined, so phrases
  that were previously invisible to the scan ("no" on one page, "less than four" on the
  next) are now counted.
- **Down:** wage-determination footnotes inside a detected schedule are excluded as
  `schedule` — counted and reported under `excluded.schedule`, never silently dropped.

| Document | occurrences excluded as `schedule` |
|---|---:|
| `W912P726RA022` | 155 |

### Invention: rows dropped because the quote could not be found

| Document | v3 not-found | v4 not-found | v4 mangled (second reader) |
|---|---:|---:|---:|
| `0020153254COHEN` | 1 | 0 | 3 |
| `1240LT26Q0172` | 6 | 2 | 0 |
| `15F06726R0000194` | 10 | 0 | 1 |
| `1616-26` | 6 | 2 | 1 |
| `19C02026Q0027` | 12 | 10 | 1 |
| `36C26126Q1034` | 14 | 2 | 0 |
| `70CDCR26R00000026` | 19 | 4 | 3 |
| `75N98026Q00962` | 0 | 2 | 2 |
| `80JSC026MEDEVAC5Q` | 2 | 3 | 2 |
| `W15P7T-26-R-A006` | 42 | 9 | 13 |
| `W911SG27BA002` | 27 | 8 | 8 |
| `W912P726RA022` | 23 | 32 | 8 |
| `W912P825BA029` | 24 | 16 | 0 |

Every one of these rows was withheld from the matrix. `not-found` means the pipeline's
own reader could not locate the quote; `mangled` means an independent reader could not,
which catches a quote spliced across columns that looks correct to us.

### Rows removed as same-page contained fragments

A row whose text sits wholly inside a longer row on the same page is a fragment of it,
not a second requirement. The ten longest removed fragments are quoted per document so
the rule can be checked against real text rather than trusted.

**`0020153254COHEN`** — 1 fragment(s) removed.

- p.3: "Offerors proposing an “equal” product must: • Clearly identify the manufacturer, model, and specifications of the proposed system. • Provide documentation and evidence demonstrating that the proposed system meets or exceeds all salient characteristics and is fully compatible with the COTHEN HF Cellu…"

**`1240LT26Q0172`** — 2 fragment(s) removed.

- p.30: "but must be at least a metal sanitary cap that fits over the top of the casing forming a waterproof and vermin seal with threaded hole for electrical PVC conduit."
- p.30: "pipe shall be in accordance with ASTM A53 Grade B and have threaded and coupled fittings in accordance with ANSI B16.1."

**`15F06726R0000194`** — 6 fragment(s) removed.

- p.42: "The Contractor shall furnish to the Government, when and if ordered, the supplies or services specified in the Schedule up to and including the quantity designated in the Schedule as the "maximum.""
- p.49: "Proposals signed by an agent shall be accompanied by evidence of that agent's authority, unless that evidence has been previously furnished to the issuing office."
- p.23: "A Contractor-proposed lead time or schedule becomes binding only when accepted and incorporated into the contract or delivery order by the Contracting Officer."
- p.18: "shall identify the corresponding vehicle identification number, trailer serial number, delivery order number, and package sequence, as applicable."
- p.23: "Each delivery order shall identify, as applicable, the ordered supplies and services;"
- p.18: "shall be free of malicious code."

**`1616-26`** — 14 fragment(s) removed.

- p.79: "Unless an exception applies or the Government grants a waiver, contractors are prohibited from knowingly engaging in any significant transaction (i.e., over $15,000) with Iran’s Revolutionary Guard Corps or any of its officials, agents, or affiliates, the property and interests in property of which …"
- p.54: "(b) If the Government terminates this contract in whole or in part under the Default-Fixed-Price Supply and Service clause, the Contractor is liable for liquidated damages accruing until the Government reasonably obtains delivery or performance of similar supplies or services."
- p.94: "52.203-11 Certification and Disclosure Regarding Payments to Influence Certain Federal Transactions (Sep 2024) 52.204-16 Commercial and Government Entity Code Reporting. (Aug 2020) 52.204-17 Ownership or Control of Offeror. (Aug 2020)"
- p.45: "National Installation Manager – who shall meet with UNICOR management in Washington, DC unless otherwise directed elsewhere, at a minimum of quarterly. Will work with UNICOR management to resolve installation issues at a high level."
- p.79: "The Contractor is prohibited from conducting any restricted business operations in Sudan in accordance with Accountability and Divestment Act of 2007 (Pub."
- p.45: "National Installation Manager – who shall meet with UNICOR management in Washington, DC unless otherwise directed elsewhere, at a minimum of quarterly."
- p.85: "the Contractor is prohibited from performing these tasks at or removing Government-furnished information to any other facility"
- p.91: "the Contractor shall provide adequate support to DOJ to ensure DOJ can complete any required assessment, and"
- p.85: "the Contractor shall perform all tasks described in this document at authorized Government facilities"
- p.53: "written confirmation must be returned to the contracting officer within 24 hours of order receipt."

**`19C02026Q0027`** — 15 fragment(s) removed.

- p.68: "the contractor must strictly comply with local Resolution 4274/2021: a. All equipment to work at elevated surfaces must meet at least the ANSI Z359.1 standards or European counterparts. b. All contractor personnel using equipment for work at heights must follow the instructions and warnings associat…"
- p.9: "The time for submission of the schedules referenced in FAR 52.236-15, "Schedules for Construction Contracts", paragraph (a), is hereby modified to reflect the due date for submission as ten (10) calendar days after receipt of an executed contract"."
- p.30: "The Contractor shall report the following information within 72 hours for each covered article or each product or service produced or provided by a source, where the covered article or source is subject to a FASCSA order:"
- p.16: "After award, the Contractor has ten calendar days to submit to the Contracting Officer a list of workers and supervisors assigned to this project for the Government to conduct all necessary security checks."
- p.68: "Supported scaffolds with a height to base width ratio of more than four to one (4:1) shall be restrained from tipping by guying, tying, bracing, or equivalent means."
- p.68: "Ensure scaffold is equipped with standard guardrails and toe boards on all open sides nd ends of platforms four to ten feet in height."
- p.68: "The contractor is responsible for proving safe conditions when using, erecting and breaking down scaffolding."
- p.67: "The contractor shall submit certificates of training for each person who will conduct the task."
- p.10: "When the Government has accepted any time schedule; it shall be binding upon the Contractor."
- p.30: "The Contractor shall insert the substance of this clause, including this paragraph"

**`36C26126Q1034`** — 33 fragment(s) removed.

- p.53: "Unless the Government has issued an applicable waiver, contractors shall not provide or use as part of the performance of the contract any covered article, or any products or services produced or provided by a source, if the covered article or the source is prohibited by an applicable FASCSA order a…"
- p.53: "Unless an exception applies or the Government grants a waiver, contractors are prohibited from knowingly engaging in any significant transaction (i.e., over $15,000) with Iran’s Revolutionary Guard Corps or any of its officials, agents, or affiliates, the property and interests in property of which …"
- p.45: "If the Contractor does not have representations and certifications in SAM, or does not have a representation in SAM for the NAICS code applicable to this contract, the Contractor is required to complete the following rerepresentation and submit it to the contracting office, along with the contract n…"
- p.71: "If a disclosure is required to be submitted to a contracting office, the offeror shall submit the disclosure as follows: (i) If a Department of Defense contracting office, the offeror shall submit the disclosure to the website at https://dibnet.dod.mil. (ii) For all other contracting offices, the Of…"
- p.55: "(2) If the Contractor identifies a new FASCSA order(s) that could impact their supply chain, then the Contractor shall conduct a reasonable inquiry to identify whether a covered article or product or service produced or provided by a source subject to the FASCSA order(s) was provided to the Governme…"
- p.71: "If the disclosure provided does not contain any of the information required by paragraph (1), and the Offeror later discovers new information that is required by paragraph (1), then the Offeror shall submit a subsequent disclosure within 72 hours of discovering the new information."
- p.38: "The Contractor shall update the information in the Federal Awardee Performance and Integrity Information System (FAPIIS) on a semi-annual basis, throughout the life of the contract, by posting the required information in the System for Award Management via https://www.sam.gov."
- p.33: "Amounts shall be due at the earliest of the following dates: (A) The date fixed under this contract. (B) The date of the first written demand for payment, including any demand for payment resulting from a termination for cause."
- p.33: "The interest charge shall be computed for the actual number of calendar days involved beginning on the due date and ending on- (A) The date on which the designated office receives payment from the Contractor;"
- p.41: "The Contractor shall furnish to the Government, when and if ordered, the supplies or services specified in the Schedule up to and including the quantity designated in the Schedule as the "maximum.""

**`70CDCR26R00000026`** — 45 fragment(s) removed.

- p.40: "c. Provide the FMC with a point of contact who is assigned by the Contractor, primarily responsible for managing community MedPAR/referrals within the IHSC MPv2S and who primarily is responsible for the following: 1) Sends completed recruitment letters to the FMC for potential enrollment in the IHSC…"
- p.109: "c. The employee may not interact with any alien except in a relationship that supports the approved goals of the federal facility. Specifically, employees shall not receive nor accept any personal (tangible or intangible) gift, favor, or service, from any alien, any alien’s family, or associate no m…"
- p.43: "Services shall include, but are not limited to: • Deployment of trained and certified personnel capable of responding to fire emergencies, hazardous material incidents, and related emergencies. • Operation and maintenance of fire suppression equipment, including fire trucks, extinguishers, sprinkler…"
- p.39: "The Contractor shall ensure any staff who need access to the IHSC MPv2S to electronically enter MedPARs/referrals follow the process outlined in the IHSC MPv2s User Guide https://medpar.ice.gov and adhere to the following MPv2s requirements: 1) To be completed upon designation as a MPv2S end user an…"
- p.40: "12) Responds and assists community providers with complaints related to denied claims by gathering the following information to review with the FMC within three business days. i. Provider Name ii. Provider phone number iii. Provider email address iv. Point of contact first/last name v. TAX ID# or EI…"
- p.32: "The Clinical Director shall have a Doctor of Medicine or Doctor of Osteopathic Medicine from a university in the United States or from a foreign medical school that provides education and medical knowledge equivalent to accredited schools in the United States or any of its territories as established…"
- p.110: "d. Capability of understanding and applying written and verbal orders, rules, and regulations. All personnel shall be literate and be able to interpret printed rules and regulations, detailed written orders, training instructions and materials, and must be able to compose reports."
- p.110: "h. All qualified, armed employees working as transportation officers shall have a minimum of one year of experience as a law enforcement officer, military policeman, or as a security officer engaged in functions related to detaining civil or administrative aliens."
- p.137: "g. Labels or names used to identify data elements and groupings of data elements shall be approved by the Government. In addition, each label or name shall be associated with a government approved definition which describes the content of data held therein."
- p.88: "The vendor shall support a secure, dual factor method of remote authentication and authorization to identified Vendor Administrators that will allow vendor-designated personnel the ability to perform management duties on the system."

**`75N98026Q00962`** — 8 fragment(s) removed.

- p.37: "1. Vendor/Contractor: Name, Address, Point of Contact for the invoice (Name, title, telephone number, e-mail and mailing address of point of contact). 2. Remit-to address (Name and complete mailing address to send payment). 3. Remittance name must match exactly with name on original order/contract. …"
- p.15: "(B) If EFT banking information is not required to be on the invoice, in order for the invoice to be a proper invoice, the Contractor shall have submitted correct EFT banking information in accordance with the applicable solicitation provision, contract clause (e.g., 52.232-33, Payment by Electronic …"
- p.24: "the Government will reimburse the Contractor the actual cost of materials (less any rebates, refunds, or discounts received by the contractor that are identifiable to the contract) provided the Contractor (1) Has made payments for materials in accordance with the terms and conditions of the agreemen…"
- p.24: "To the extent able, the Contractor shall (1) Obtain materials at the most advantageous prices available with due regard to securing prompt delivery of satisfactory materials; and (2) Give credit to the Government for cash and trade discounts, rebates, scrap, commissions, and other amounts that are i…"
- p.5: "Technical performance requirements include system coverage on the subject equipment by Original Equipment Manufacturer (OEM) factory-trained, authorized technicians and providers of any required parts and"
- p.5: "software or proprietary diagnostic software and software enhancements must be OEM certified (new or like-new) and compatible with the subject equipment."
- p.15: "(A) The Contractor shall include EFT banking information on the invoice only if required elsewhere in this contract."
- p.29: "the Contractor shall be liable to the Government for any and all rights and remedies provided by law."

**`80JSC026MEDEVAC5Q`** — 1 fragment(s) removed.

- p.5: "The Contractor shall have a documented Safety Management System (SMS) in accordance with International Civil Aviation Organization (ICAO), Federal, and industry standards."

**`W15P7T-26-R-A006`** — 62 fragment(s) removed.

- p.305: "Such information shall include- (A) For items previously determined to be commercial, the contract number and military department, defense agency, or other DoD component that rendered such determination, and if available, a Government point of contact; (B) For items priced based on a catalog- (1) A …"
- p.303: "The Offeror's conflict-of-interest mitigation plan shall be auditable by a contract oversight entity and shall include- (i) An identification, unless otherwise prohibited by law or regulation, of any covered contracts of the Offeror or its subsidiaries or affiliates with a covered foreign entity. If…"
- p.303: "The Offeror's conflict-of-interest mitigation plan shall be auditable by a contract oversight entity and shall include- (i) An identification, unless otherwise prohibited by law or regulation, of any covered contracts of the Offeror or its subsidiaries or affiliates with a covered foreign entity. If…"
- p.262: "If the Offeror has represented in paragraph (d) of this provision that it "will provide covered defense telecommunications equipment or services," the Offeror shall provide the following information as part of the offer: (1) A description of all covered defense telecommunications equipment and servi…"
- p.310: "For subcontracts above the threshold for submission of certified cost or pricing data in FAR 15.403-4 to which the authority of the Section 890 pilot has not been flowed down, the Offeror shall require the subcontractor to provide certified cost or pricing data in accordance with the clause at 52.21…"
- p.160: "(2) Embedded items shall be reported by one of the following methods- (i) Use of the embedded items capability in WAWF; (ii) Direct data submission to the IUID Registry following the procedures and formats at http://dodprocurementtoolbox.com/site/uidregistry/; or (iii) Via WAWF as a deliverable atta…"
- p.262: "The Offeror shall review the list of excluded parties in the System for Award Management (SAM) at https://www.sam.gov for entities that are excluded when providing any equipment, system, or service to carry out covered missions that uses covered defense telecommunications equipment or services as a …"
- p.126: "The bonds shall be in the form of firm commitment, supported by corporate sureties whose names appear on the list contained in Treasury Department Circular 570, individual sureties, or by other acceptable security such as postal money order, certified check, cashier's check, irrevocable letter of cr…"
- p.36: "Any MAPS Prime Contractor interested in participating in task order request for proposals that possess contract line item numbers with the criteria identified in DFARS 242.7502(a) shall have an accounting system that the Defense Contract Audit Agency (DCAA), the Defense Contract Management Agency (D…"
- p.310: "(2) For subcontracts above the threshold for submission of certified cost or pricing data in FAR 15.403-4 to which the authority of the Section 890 pilot has not been flowed down, the Offeror shall require the subcontractor to provide certified cost or pricing data in accordance with the clause at 5…"

**`W911SG27BA002`** — 56 fragment(s) removed.

- p.138: "Failure by the Contractor to submit close-out deliverable package IAW these requirements shall result in withholding from progress payments ten (10) percent of the progress payment. a. As-built Drawings. b. Checklist for DD FORM 1354 c. Certification of Asbestos Free Construction. d. C&D Waste Manag…"
- p.46: "Unless the resulting contract price is $150,000 or less, the successful offeror shall furnish performance and payment bonds to the Contracting Officer as follows: (1) Performance bonds (Standard Form 25, except that no seal is required). The penal amount of performance bonds at the time of contract …"
- p.16: "Before award, to be determined responsive, a prospective contractor must furnish the following information with their bid: a. TAB A: Cover Sheet. Coversheet shall be on company letterhead and must contain your UEI number, CAGE code, Tax ID, and authorized representative(s) who can obligate your comp…"
- p.78: "If this contract is terminated under the Default clause, (1) the Contractor shall, on demand, repay to the Government the amount of unliquidated performance- based payments, and (2) title shall vest in the Contractor, on full liquidation of all performance- based payments, for all property for which…"
- p.10: "(b) The bidder shall furnish a bid guarantee in the form of a firm commitment, e.g., bid bond supported by good and sufficient surety or sureties acceptable to the Government, postal money order, certified check, cashier's check, irrevocable letter of credit, or, under Treasury Department regulation…"
- p.78: "The Contractor shall promptly furnish reports, certificates, financial statements, and other pertinent information requested by the Contracting Officer for the administration of this clause and to determine that an event or other criterion prompting a financing payment has been successfully accompli…"
- p.121: "the Contractor, its Subcontractors and the proponent will be responsible for cleaning and removing all debris, trash and contaminated soils, water or other impacted materials, and replacing the materials, equipment or other infrastructure at the proponents, contractors and its Subcontractors' costs."
- p.42: "If the bidder wishes to be considered for this priority, the bidder must identify, in the following space, the LSA in which the costs to be incurred on account of manufacturing or production (by the bidder or the first-tier subcontractors) amount to more than 50 percent of the contract price."
- p.49: "When the end item being acquired is a kit of supplies, at least 50 percent of the total cost of the components of the kit shall be manufactured, processed, or produced by small businesses in the United States or its outlying areas."
- p.17: "Bidder must be registered in the database IAW RFO FAR Part 52.204-7 in order to be awarded a contract and have the applicable NAICS code listed in RFO FAR Part 52.219-1(c), Small Business Program Representations, Representations."

**`W912P726RA022`** — 57 fragment(s) removed.

- p.78: "The VECP shall include the following: (1) A description of the difference between the existing contract requirement and that proposed, the comparative advantages and disadvantages of each, a justification when an item's function or characteristics are being altered, and the effect of the change on t…"
- p.397: "At least 30 days prior to contract award, the USACE shall submit to the Commission’s Executive Director for review and approval the following information and documentation: a. Bathymetric Survey A signed and most recent bathymetric pre-dredge survey depicting the location of all areas authorized to …"
- p.375: "USACE shall provide the Water Board or its authorized representative, in accordance with Water Code section 13267(c), with the following: a. Entry upon premises in which any required records are kept. b. Access to copy any records required to be kept under terms and conditions of this Order. c. Acce…"
- p.213: "All dredges and quarter boats not subject to USCG inspection and certification or not having a current American Bureau of Shipping (ABS) classification shall be inspected in the working mode annually by a marine surveyor accredited by the National Association of Marine Surveyors (NAMS) or the Societ…"
- p.228: "These individuals or specialized technical companies are employees of the prime or subcontractor; be responsible to the CQC System Manager; be physically present at the project site during work on the specialized personnel's areas of responsibility; have the necessary education or experience in acco…"
- p.153: "he shall furnish at his own expense and without cost to the Government, such guards as are necessary to give adequate warning to the public of any dangerous conditions to be encountered, and he shall furnish, erect, or maintain such lights, signs and other devices as are necessary to prevent acciden…"
- p.371: "b. Should testing and analysis of the z-layer from the Project show elevated levels of contaminants that may pose a threat to aquatic life, USACE shall coordinate with the DMMO on a suitable plan, with a timeline, on actions and/or measures it will implement to prevent exposure of the contaminated z…"
- p.74: "(2) All payments due to subcontractors and suppliers from previous payments received under the contract have been made, and timely payments will be made from the proceeds of the payment covered by this certification, in accordance with subcontract agreements and the requirements of Chapter 39 of Tit…"
- p.83: "(d) Omissions from the drawings or specifications or the misdescription of details of work that are manifestly necessary to carry out the intent of the drawings and specifications, or that are customarily performed, shall not relieve the Contractor from performing such omitted or misdescribed detail…"
- p.401: "(3) Opening water intake doors on the drag head shall be minimized. When necessary to alleviate clogging, the doors shall be opened incrementally, (i.e., the doors shall be opened in small increments and tested to see if the clog is removed) to ensure that doors are not fully opened unnecessarily."

**`W912P825BA029`** — 53 fragment(s) removed.

- p.42: "If the Contractor represented its status as any of the small business concerns identified at 19.000(a)(3) prior to award of this contract, the Contractor shall rerepresent its size and socioeconomic status according to paragraph (f) of this clause or, if applicable, paragraph (h) of this clause, for…"
- p.63: "If the Contracting Officer notifies the Canadian Commercial Corporation that additional data other than certified cost or pricing data are required in accordance with DFARS 225.870-4(c), the Canadian Commercial Corporation shall obtain and provide the following: (1) Profit rate or fee (as applicable…"
- p.144: "The Contractor shall be required to furnish, on the request of the Contracting Officer or any inspector: (1) The use of such boats, boatmen, laborers, and material forming a part of the ordinary and usual equipment and crew of the floating plant, as may be reasonably necessary in inspecting and supe…"
- p.42: "If the Contractor represented that it was any of the small business concerns identified in 19.000(a)(3) prior to award of this contract, the Contractor shall rerepresent its size and socioeconomic status according to paragraph (f) of this clause or, if applicable, paragraph (h) of this clause, upon …"
- p.144: "Substitution of the dredge may be allowed provided the Contractor furnishes written justification, the Contracting Officer agrees in writing to the substitution, and the following conditions are met: a. The substitute dredge meets all of the requirements of this contract and that the Contractor subm…"
- p.171: "If a dredge's submerged pump becomes inoperable and the Contractor elects to continue dredging, then the Contractor will be allowed to operate without the submerged pump provided the specifications have a bid lot for that size dredge without the submerged pump and provided the dredge meets the minim…"
- p.192: "At minimum, nest prevention measures shall include the following: Flagging/Streamers - Flagging and/or streamers at least two feet in length and which consist of reflective plastic/mylar type material shall be attached to the top of stakes at least three feet in height. The stakes shall be driven in…"
- p.49: "(b) The bidder shall furnish a bid guarantee in the form of a firm commitment, e.g., bid bond supported by good and sufficient surety or sureties acceptable to the Government, postal money order, certified check, cashier's check, irrevocable letter of credit, or, under Treasury Department regulation…"
- p.125: "The Contractor shall remove, at no additional cost to the Government, any material in the navigation channel outside the area designated to be dredged if the material falls within the channel and was not indicated on the before dredging survey (roll effect downstream of the cutterhead dredge)."
- p.19: "If the proposed dredge and attendant plant are currently performing work or obligated under a contract, the bidder must submit approved release documentation along with a statement that the dredge and attendant plant can commence dredging within the time required in the specifications."


### Running headers and footers stripped

A line recurring at the top or bottom of at least half the pages, digits wildcarded, is
document furniture. `#` stands for any run of digits.

**`0020153254COHEN`** — 63 lines, 1 page-break joins.

- `enterprise infrastructure and operations directorate (eiod)` — 13 lines
- `enterprise wireless communications branch (ewcb)` — 13 lines
- `cothen technology refresh` — 13 lines
- `office of information and technology (oit) #` — 12 lines
- `pr# #-#` — 12 lines

**`1240LT26Q0172`** — 137 lines, 6 page-break joins.

- `mark twain national forest` — 69 lines
- `council bluff primary electric and well improvements` — 68 lines

**`15F06726R0000194`** — 75 lines, 8 page-break joins.

- `#f#r# page # of #` — 75 lines

**`1616-26`** — 95 lines, 30 page-break joins.

- `order number: page # of` — 95 lines

**`19C02026Q0027`** — 42 lines, 8 page-break joins.

- `#` — 42 lines

**`36C26126Q1034`** — 144 lines, 11 page-break joins.

- `#c#q#` — 72 lines
- `page # of #` — 72 lines

**`75N98026Q00962`** — 25 lines, 3 page-break joins.

- `page # of #` — 25 lines

**`80JSC026MEDEVAC5Q`** — 44 lines, 2 page-break joins.

- `page # of #` — 22 lines
- `#jsc#r#` — 22 lines

**`W15P7T-26-R-A006`** — 682 lines, 77 page-break joins.

- `w#p#t#ra#` — 341 lines
- `page # of #` — 341 lines

**`W911SG27BA002`** — 310 lines, 36 page-break joins.

- `w#sg#ba#` — 155 lines
- `page # of #` — 155 lines

**`W912P726RA022`** — 1224 lines, 80 page-break joins.

- `w#p#ra#` — 637 lines
- `page # of #` — 587 lines

**`W912P825BA029`** — 159 lines, 58 page-break joins.

- `miss r, new orleans harbor and various bar channels cutterhead om#` — 159 lines

### The reviewer-finding table

The owner's outside reviewers audited five of these documents and quoted every
requirement they found missing - 69 sentences in all. Each was checked against this
evaluation by `scripts/reviewer-check.mjs`, which requires the quote to appear inside a
SINGLE row, on word boundaries, on the page the reviewer cited (one page of slack for a
sentence cut by a page break). None was omitted.

| Document | quoted misses | now captured | still missed |
|---|---:|---:|---:|
| `0020153254COHEN` | 14 | 12 | 2 |
| `1240LT26Q0172` | 17 | **17** | 0 |
| `1616-26` | 8 | 6 | 2 |
| `75N98026Q00962` | 6 | 5 | 1 |
| `80JSC026MEDEVAC5Q` | 24 | 17 | 7 |
| **All five** | **69** | **57** | **12** |

The full row-by-row table, with each quote and the capturing row's page, is at
`corpus/eval-v4/REVIEWER_FINDINGS_v4.txt`.

All twelve still missed are present in the extracted page text and absent from every
row, so they are recall misses rather than text the pipeline could not read. Five of
them (items c-g of the Medical Facility Support Plan on 80JSC026MEDEVAC5Q p.8) are one
list that was missed while the near-identical list beside it on the same page was
captured in full.

### Section-label formats used, per document

Read from each document's own headings before extraction, and enforced afterwards: an
unsupported `PWS`/`SOW` prefix is stripped and an unresolvable clause number is blanked.

| Document | prefixes the document supports | specification sections | UCF sections | clause headings |
|---|---|---|---:|---:|
| `0020153254COHEN` | SOW | — | 0 | 0 |
| `1240LT26Q0172` | **none** | 011000, 012700, 012800, 013100, 013250, 013300, … | 0 | 2 |
| `15F06726R0000194` | PWS | — | 12 | 74 |
| `1616-26` | SOW | — | 13 | 15 |
| `19C02026Q0027` | SOW | — | 12 | 75 |
| `36C26126Q1034` | SOW | — | 4 | 36 |
| `70CDCR26R00000026` | PWS | — | 0 | 1 |
| `75N98026Q00962` | SOW | — | 0 | 2 |
| `80JSC026MEDEVAC5Q` | SOW | — | 12 | 17 |
| `W15P7T-26-R-A006` | PWS, SOW | — | 12 | 274 |
| `W911SG27BA002` | SOW | — | 0 | 128 |
| `W912P726RA022` | **none** | — | 0 | 162 |
| `W912P825BA029` | **none** | — | 0 | 187 |

| The six exit criteria, verbatim | `MASTER_PLAN.md`, Phase 1 |
| The audit rubric | `EXTRACTION_PROMPT_SPEC.md` §7 |
| The verdict slot | `DECISIONS.md` D-010 — still empty |

